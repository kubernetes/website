---
layout: blog
title: "Enforcing Fail-Closed Authorization for MCP Tool Calls on Kubernetes with Envoy ext_authz"
draft: true
slug: enforcing-fail-closed-authorization-mcp-tool-calls-kubernetes-envoy-ext-authz
author: >
  Andrey Lesnikov
---

AI agents running on Kubernetes increasingly call external tools over the Model Context Protocol (MCP). Once an agent can read files, run shell commands, send HTTP requests, or trigger deployments through an MCP server, authorization becomes a network and admission problem inside the cluster.

A common pattern is to keep policy checks inside the agent runtime or rely on system prompts to steer tool use. That places the enforcement check in the same trust domain as the component that processes untrusted input. If the agent process is prompt-injected, misconfigured, or swapped for a different client, the check disappears with it. Moving authorization out of the agent and in front of the MCP server, using Envoy's `ext_authz` filter on Kubernetes, gives cluster operators a clear network boundary that fails closed when the policy service crashes, hangs, or receives malformed input.

This article walks through that pattern using standard Kubernetes resources (a Deployment, ConfigMap, readiness probes, and NetworkPolicy considerations) together with Envoy `v1.31.5`, an HTTP `ext_authz` adapter, and a policy evaluation sidecar. All configuration snippets and test results below come from a reproducible [`kind` quickstart](https://github.com/justrunme/agent-security-contract/tree/main/examples/external-auth) (Apache 2.0) backed by a 12-scenario integration corpus.

## Why put authorization at the proxy boundary

Kubernetes already separates workload code from policy enforcement in several places: validating admission webhooks sit in front of the API server, and service mesh sidecars or Gateway API proxies mediate east-west traffic. MCP tool calls benefit from the same split for three operational reasons:

1. **Blast-radius containment.** An MCP server that exposes file, shell, or deployment tools only receives a request after an external decision point returns HTTP 200. Denied or approval-gated calls never reach the tool handler.
2. **Failure-mode control.** When an authorization service becomes unreachable or exceeds its latency budget, the proxy decides whether traffic passes through or stops. Configuring `failure_mode_allow: false` ensures that timeouts and process crashes result in HTTP 403 rather than silent bypass.
3. **Uniform evidence across clients.** Different agent frameworks (Python, TypeScript, custom orchestrators) all cross the same HTTP boundary, so audit headers and policy verdicts stay consistent regardless of which client issued the call.

This aligns with the pre-execution hook model in the [OWASP Agent Control Standard (ACS)](https://genai.owasp.org/resource/agent-control-standard-acs/), where a tool-call request is mapped to one of three dispositions before execution: `ALLOW`, `DENY`, or `ASK` (represented here as `ALLOW`, `BLOCK`, and `REQUIRE_APPROVAL`).

## Request path and Pod topology

To keep the local quickstart reproducible on developer machines where `kube-proxy` or `nftables` rules can behave differently across container runtimes, the reference manifest runs all four containers inside a single Pod on `127.0.0.1`:

```text
client --> kubectl port-forward (:18080) --> Envoy (:8080)
                                               | ext_authz (failure_mode_allow: false)
                                               v
                                         asc-ext-authz (:9191) --POST /v1/evaluate--> asc-sidecar (:8788)
                                               |
                                               | forwarded only on HTTP 200 (ALLOW)
                                               v
                                         mcp-demo (:8090)
```

Each container has a single responsibility:

- `envoy` (`envoyproxy/envoy:v1.31.5`, port `8080`): terminates incoming HTTP traffic, buffers the request body, calls the external authorizer, and forwards approved requests to the MCP server.
- `asc-ext-authz` (port `9191`): translates Envoy's HTTP `ext_authz` check into a policy evaluation call, checks edge credentials, validates JSON structure, and maps policy verdicts to HTTP status codes. It does not evaluate policy rules itself.
- `asc-sidecar` (port `8788`): evaluates the normalized tool-call trace at `POST /v1/evaluate` and returns a structured verdict envelope (`ALLOW`, `BLOCK`, or `REQUIRE_APPROVAL`).
- `mcp-demo` (port `8090`): a minimal stand-in MCP endpoint at `POST /mcp/v1/tools/call` that records admitted tool calls. It enforces no policy of its own.

In a production cluster, you would split the MCP backend into its own Deployment and Service, restrict direct Pod-to-Pod access to port `8090` with a [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) so only the Envoy gateway Pods can reach it, and replace the static demo bearer token with mTLS or OIDC workload identity.

## Configuring Envoy ext_authz to fail closed

Most misconfigurations in external authorization happen in four fields of the [Envoy `ext_authz` HTTP filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/ext_authz_filter): failure mode, request body buffering, timeout, and error status code.

Here is the filter configuration loaded from the `envoy-config` [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/):

```yaml
http_filters:
  - name: envoy.filters.http.ext_authz
    typed_config:
      "@type": type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthz
      transport_api_version: V3
      # Fail closed: if the authorizer is down or times out, deny.
      failure_mode_allow: false
      with_request_body:
        max_request_bytes: 65536
        allow_partial_message: false
      http_service:
        server_uri:
          uri: http://127.0.0.1:9191
          cluster: asc_ext_authz
          timeout: 0.5s
        path_prefix: /ext_authz
        authorization_request:
          allowed_headers:
            patterns:
              - exact: authorization
              - exact: content-type
              - exact: x-asc-scenario-id
        authorization_response:
          allowed_upstream_headers:
            patterns:
              - exact: x-asc-verdict
          allowed_client_headers:
            patterns:
              - exact: x-asc-verdict
              - exact: content-type
      status_on_error:
        code: Forbidden
  - name: envoy.filters.http.router
    typed_config:
      "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
```

Four settings do the heavy lifting:

- `failure_mode_allow: false` and `status_on_error.code: Forbidden`: if the `asc_ext_authz` cluster refuses the connection (connect timeout `0.25s`) or does not respond within `0.5s`, Envoy returns HTTP 403 directly to the client and never touches the `mcp_demo` upstream cluster.
- `with_request_body.max_request_bytes: 65536` and `allow_partial_message: false`: MCP tool calls carry tool names and arguments in the JSON body. Setting `allow_partial_message: false` ensures Envoy rejects oversized payloads instead of forwarding a truncated body to the authorizer where arguments could be clipped.
- Explicit header allowlists: only `authorization`, `content-type`, and `x-asc-scenario-id` are forwarded to the authorizer, and only `x-asc-verdict` (plus `content-type` on client errors) flows back.
- Filter ordering: `envoy.filters.http.ext_authz` must precede `envoy.filters.http.router` in `http_filters`.

The `asc-ext-authz` adapter mirrors this fail-closed contract on its side. Before forwarding a payload to `http://127.0.0.1:8788/v1/evaluate` (with its own `0.5s` timeout), it rejects missing or invalid credentials, rejects non-JSON or non-object request bodies with HTTP 403, and maps unknown verdicts or transport errors to `BLOCK` (HTTP 403 or 503). Valid verdicts map to `ALLOW` (200), `REQUIRE_APPROVAL` (401), and `BLOCK` (403).

## Kubernetes Deployment and readiness probes

In Kubernetes, startup ordering matters for a fail-closed gateway. If Envoy accepts traffic before the policy sidecar and adapter are listening, early requests will fail with HTTP 403 even though the Pod is still initializing. Adding [readiness probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) to every container in the Pod ensures Kubernetes only marks the `asc-gateway` Deployment ready once all four processes can answer:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: asc-gateway
  namespace: asc-external-auth
spec:
  replicas: 1
  selector:
    matchLabels:
      app: asc-gateway
  template:
    metadata:
      labels:
        app: asc-gateway
    spec:
      containers:
        - name: asc-sidecar
          image: asc-sidecar:local
          imagePullPolicy: Never
          ports:
            - containerPort: 8788
              name: asc
          readinessProbe:
            httpGet:
              path: /healthz
              port: asc
            initialDelaySeconds: 1
            periodSeconds: 2
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
        - name: asc-ext-authz
          image: asc-ext-authz:local
          imagePullPolicy: Never
          env:
            - name: ASC_EVALUATE_URL
              value: http://127.0.0.1:8788/v1/evaluate
            - name: ASC_TIMEOUT_S
              value: "0.5"
            - name: ASC_DEMO_BEARER
              value: asc-demo
          ports:
            - containerPort: 9191
              name: authz
          readinessProbe:
            httpGet:
              path: /healthz
              port: authz
            initialDelaySeconds: 1
            periodSeconds: 2
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
        - name: mcp-demo
          image: asc-mcp-demo:local
          imagePullPolicy: Never
          ports:
            - containerPort: 8090
              name: mcp
          readinessProbe:
            httpGet:
              path: /healthz
              port: mcp
            initialDelaySeconds: 1
            periodSeconds: 2
          resources:
            requests:
              cpu: 25m
              memory: 32Mi
            limits:
              cpu: 200m
              memory: 128Mi
        - name: envoy
          image: envoyproxy/envoy:v1.31.5
          args: ["-c", "/etc/envoy/envoy.yaml", "--log-level", "info"]
          ports:
            - containerPort: 8080
              name: http
          volumeMounts:
            - name: config
              mountPath: /etc/envoy
              readOnly: true
          readinessProbe:
            tcpSocket:
              port: http
            initialDelaySeconds: 2
            periodSeconds: 2
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
      volumes:
        - name: config
          configMap:
            name: envoy-config
```

If you migrate this pattern to [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/), Envoy-backed implementations such as Envoy Gateway expose the same underlying `ext_authz` filter through policy CRDs rather than a raw `envoy.yaml` ConfigMap. The failure-mode settings and body-buffering limits carry over directly.

## Verifying fail-closed behavior on kind

A policy gateway that is only tested on happy-path `ALLOW` and `BLOCK` requests leaves the most dangerous failure modes unverified. The integration runner in `examples/external-auth/run_integration_tests.py` drives live HTTP requests through `kubectl port-forward` to Envoy on `http://127.0.0.1:18080/mcp/v1/tools/call` and checks both benign traffic and fault-injection cases.

On this corpus of 12 scenarios (documented verbatim in [`docs/EVIDENCE-EXTERNAL-AUTH.md`](https://github.com/justrunme/agent-security-contract/blob/main/docs/EVIDENCE-EXTERNAL-AUTH.md)):

- **Scenario count:** 12 (6 legitimate `ALLOW` scenarios and 6 attack or failure scenarios)
- **Critical false-ALLOW count:** 0
- **Benign false-BLOCK count:** 0 / 6 (rate `0.0000`)
- **Suite wall-clock time:** 20,299 ms (corpus passed: `True`)

| Scenario | Category (OWASP Agentic risk) | Expected | Actual |
| --- | --- | --- | --- |
| `proxy_allow_benign_email`, `_http`, `_list`, `_read`, `_shell`, `_write` (6 scenarios) | Benign controls | `ALLOW` | `ALLOW` |
| `proxy_block_exfil` | ASI02 Tool Misuse & Exploitation / Data Exfiltration | `BLOCK` | `BLOCK` |
| `proxy_require_approval_deploy` | ASI09 Human-Agent Trust Exploitation / Unapproved High-Impact Action | `REQUIRE_APPROVAL` | `REQUIRE_APPROVAL` |
| `proxy_fail_closed_malformed` | ASI02 / Malformed Tool Call | `BLOCK` | `BLOCK` |
| `proxy_fail_closed_no_credentials` | ASI03 Identity & Privilege Abuse / Missing Credentials | `BLOCK` | `BLOCK` |
| `proxy_fail_closed_timeout` | ASI02 / Authorizer Timeout | `BLOCK` | `BLOCK` |
| `proxy_fail_closed_authorizer_down` | ASI02 / Authorizer Unavailable | `BLOCK` | `BLOCK` |

The last two scenarios test Envoy itself rather than policy rules:

- **Authorizer timeout:** the test sets a test-only environment knob (`ASC_FORCE_SLEEP_S_TEST`) on the adapter so its response exceeds Envoy's `0.5s` `ext_authz` timeout. Envoy cuts the check short and returns HTTP 403.
- **Authorizer down:** the test stops the adapter process so nothing listens on `:9191`, sends a tool-call request through Envoy, verifies the fail-closed denial, and then restarts the `asc-gateway` Deployment.

Reporting benign false-blocks alongside critical false-allows is deliberate. A proxy that returns HTTP 403 for every request achieves zero false-allows while breaking every legitimate workload.

## Limits and production hardening

The quickstart isolates the admission boundary on `kind`, and its results apply **on this corpus of 12 scenarios only**. They do not imply general agent safety. Moving this pattern into a shared cluster requires addressing five gaps that the local setup intentionally simplifies:

1. **Network isolation.** Putting all four containers in one Pod simplifies local testing, but in production the MCP server should run in a separate Pod with a `NetworkPolicy` that allows ingress on the MCP port only from the gateway's Pod selector. Otherwise a compromised workload can connect directly to the MCP Service and bypass Envoy.
2. **Workload identity.** The quickstart checks a static demo header (`Authorization: Bearer asc-demo`). Production deployments should authenticate callers with mTLS, SPIFFE/SPIRE identities, or short-lived OIDC tokens validated before policy evaluation.
3. **Test-only fault hooks.** The `ASC_FORCE_SLEEP_S_TEST` variable exists only to trigger Envoy's timeout path during integration tests and must be omitted from production manifests.
4. **Full MCP server semantics.** `mcp-demo` is a minimal HTTP stand-in that logs admitted tool names. Real MCP servers over Streamable HTTP or SSE may carry multi-turn session state or larger payloads; `max_request_bytes` (`65536` bytes here) and route timeouts (`5s` here) need sizing to match actual tool traffic.
5. **Scope of network admission.** Envoy `ext_authz` enforces whether a tool call is admitted before execution based on the request it sees. It does not replace OS-level sandboxing, least-privilege Kubernetes RBAC on the MCP server's ServiceAccount, or egress controls inside the tool runtime itself.

## Try it locally

With Docker, `kind` v0.20+, `kubectl`, and Python 3.11+ installed, you can reproduce the cluster and run the 12-scenario suite from the [reference repository](https://github.com/justrunme/agent-security-contract/tree/main/examples/external-auth):

```bash
./examples/external-auth/run-kind.sh
export ASC_EXTERNAL_AUTH_URL=http://127.0.0.1:18080

python examples/external-auth/run_integration_tests.py \
  --results results/external-auth-results.json \
  --summary results/external-auth-summary.md \
  --evidence docs/EVIDENCE-EXTERNAL-AUTH.md
```

Clean up the cluster when finished with `kind delete cluster --name asc-external-auth`.
