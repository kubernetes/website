---
title: Choose the Key Algorithm for Kubelet Certificates
content_type: task
min-kubernetes-server-version: v1.38
weight: 90
---

<!-- overview -->

The {{< glossary_tooltip text="kubelet" term_id="kubelet" >}} generates its own private keys
for two certificates. It uses a client certificate to authenticate to the
{{< glossary_tooltip text="API server" term_id="kube-apiserver" >}}, and a serving
certificate for its HTTPS endpoint, which the API server and monitoring tools connect to.

Starting with Kubernetes v1.38, you can choose the key algorithm for both certificates with the
`clientCertificateKeyAlgorithm` and `serverCertificateKeyAlgorithm` fields of the
[kubelet configuration file](/docs/tasks/administer-cluster/kubelet-config-file/).
If you don't set them, the kubelet generates ECDSA P-256 keys.

This page explains why you should move off the P-256 default, which algorithm to pick, what to
check before you switch, and how to recover if something in your environment rejects the new
algorithm.

## {{% heading "prerequisites" %}}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

* You need shell access to the nodes, so that you can edit the kubelet configuration file and
  restart the kubelet.
* To change the client certificate's algorithm, the kubelet must have client certificate
  rotation turned on (`rotateCertificates: true`). In v1.38 the kubelet ignores
  `clientCertificateKeyAlgorithm` when rotation is off. Clusters created with kubeadm turn
  rotation on by default.

<!-- steps -->

## Why move off P-256

On December 2, 2026 the US National Security Agency published an
[advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
asking organizations to immediately speed up their move to post-quantum cryptography. In its
guidance on finding cryptography that needs replacing, it lists "elliptic curves other than
P-384 or P-521 for ECDH or ECDSA". P-256, the kubelet's default, is one of those curves.

A kubelet's keys prove the node's identity. Someone who can recover a kubelet's private key can
impersonate that node to the API server, or impersonate the node's kubelet endpoint to clients
that connect to it. The advisory doesn't say P-256 is broken today, but it does ask you to move
off it now, without waiting for the defaults to change.

The kubelet's keys don't decide whether its traffic can be read. That depends on the TLS key
exchange, which is negotiated separately. Moving the kubelet's keys off P-256 protects node
identity, and doesn't change encryption.

## Choose an algorithm

| Value | When to use it |
|---|---|
| `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87` | Post-quantum signatures, and the target for moving off P-256. Use these if your cluster meets the [ML-DSA requirements](#ml-dsa-requirements). |
| `ECDSA-P384` | Use this if your cluster doesn't meet the ML-DSA requirements yet. It isn't post-quantum, but the advisory names the CNSA 1.0 algorithms listed in its appendix, which include P-384, as an interim solution for systems that can't move to post-quantum algorithms yet. It works with the built-in signers, with Go and OpenSSL clients, and with kubelets older than v1.38 if you need to roll back. |
| `RSA-3072`, `RSA-4096` | Use these if something in your environment doesn't support ECDSA. RSA keys are larger and slower to generate than ECDSA keys. |
| `ECDSA-P256` (default), `RSA-2048` | Not recommended. Use `ECDSA-P256` only as a temporary opt-out while you replace a component that accepts nothing else. |

You can set the two fields to different values. For example, you can use ML-DSA for the client
certificate and keep `ECDSA-P384` for the serving certificate, because the serving certificate
has to work with every client that connects to the kubelet.

### ML-DSA requirements {#ml-dsa-requirements}

ML-DSA needs support from every component that handles the certificate.

* **API server.** The API server rejects certificate signing requests (CSRs) with ML-DSA keys
  unless the `CertificateSigningRequestMLDSA`
  [feature gate](/docs/reference/command-line-tools-reference/feature-gates/) is turned on. In
  v1.38 this gate is beta and off by default. Turning it on for kube-apiserver is enough; the
  built-in signers in kube-controller-manager issue ML-DSA certificates without it. If the API
  server rejects the CSR, the kubelet can't get a certificate: new nodes can't join, and
  existing nodes go `NotReady` when their current certificate expires.
* **Signer.** The signer that issues kubelet certificates must support ML-DSA. Check this if you
  use a signer outside Kubernetes, such as one backed by a hardware security module (HSM).
* **Certificate authority.** An ML-DSA key protects the kubelet's certificate only as well as
  the CA key that signs it. If the CA uses RSA or ECDSA, as the cluster CA does by default on
  kubeadm clusters, someone who recovers the CA key can still issue certificates for any node.
  For node identity to be post-quantum, the CA that signs kubelet certificates must also use a
  post-quantum algorithm.
* **TLS 1.3.** ML-DSA only works with TLS 1.3. If you set `serverCertificateKeyAlgorithm` to an
  ML-DSA value, you must also set `tlsMinVersion: VersionTLS13`. Otherwise the kubelet fails
  to start, with an error that says `ML-DSA requires VersionTLS13`.
* **Clients of the kubelet endpoint.** For an ML-DSA serving certificate, every client that
  connects to the kubelet must be able to verify ML-DSA signatures. Go programs need Go 1.27 or
  later, and OpenSSL-based programs (including `curl`) need OpenSSL 3.5 or later. Clients built
  with older versions fail the TLS handshake. This includes metrics-server v0.9.1 and earlier,
  so `kubectl top` stops working for that node. Requests that go through the API server, such
  as `kubectl logs`, `kubectl exec` and `kubectl port-forward`, keep working.
* **Rollback.** Kubelets older than v1.38 can't parse ML-DSA keys, and fail to start with
  `tls: failed to parse private key` if one is on disk. Before you start an older kubelet on a
  node, remove the ML-DSA certificates:

  * For an ML-DSA client certificate, remove `/var/lib/kubelet/pki/kubelet-client-*.pem` and
    [provide new bootstrap credentials](#provide-new-bootstrap-credentials).
  * For an ML-DSA serving certificate, remove `/var/lib/kubelet/pki/kubelet-server-*.pem`, or
    `kubelet.crt` and `kubelet.key` if the certificate is self-signed.

  The older kubelet then generates new keys with its own default algorithm.

## Check your environment before switching

For ML-DSA, first check the [ML-DSA requirements](#ml-dsa-requirements). Moving from P-256 to
P-384 is safe with the components that Kubernetes ships. Problems come from components that
don't accept the algorithm you pick, often because they accept only P-256. Check these before
you change anything:

* **Certificate signers.** The built-in signers in kube-controller-manager accept P-384. If you
  use another signer, confirm it accepts the algorithm you picked. If a signer rejects the new
  CSR, the kubelet keeps using its current certificate and keeps retrying. Nothing looks wrong
  until that certificate expires, which can be up to a year later. Then the node goes
  `NotReady`.
* **CSR approvers.** If you use a third-party approver for kubelet serving certificates, confirm
  it approves CSRs with the new key type.
* **Proxies and load balancers in front of the API server.** If a component between the kubelets
  and the API server terminates TLS and checks client certificates itself, it must accept the
  new key type. If it doesn't, the node loses contact with the API server as soon as it starts
  using the new certificate.
* **Clients of the kubelet endpoint.** Metrics collectors and monitoring agents must accept the
  new serving certificate. Go and current OpenSSL versions accept P-384.

## Configure the key algorithm

Roll the change out to one node first, check that it works, and then continue with the rest.

1. Edit the kubelet configuration file on the node. On kubeadm clusters this is
   `/var/lib/kubelet/config.yaml`.

   ```yaml
   apiVersion: kubelet.config.k8s.io/v1beta1
   kind: KubeletConfiguration
   rotateCertificates: true
   clientCertificateKeyAlgorithm: ML-DSA-65
   serverCertificateKeyAlgorithm: ML-DSA-65
   tlsMinVersion: VersionTLS13
   ```

   An ML-DSA serving certificate needs `tlsMinVersion: VersionTLS13`. If your cluster doesn't
   meet the ML-DSA requirements yet, set both fields to `ECDSA-P384` instead. You don't need to
   change `tlsMinVersion` for P-384.

1. Restart the kubelet.

   ```shell
   sudo systemctl restart kubelet
   ```

1. Check that the node stays `Ready`.

   ```shell
   kubectl get node <node-name>
   ```

On clusters created with kubeadm, the kubelet configuration comes from the `kubelet-config`
ConfigMap in the `kube-system` namespace. `kubeadm upgrade` rewrites
`/var/lib/kubelet/config.yaml` from that ConfigMap, so a change made only on the node is lost at
the next upgrade. To make the change last and apply to new nodes, update the ConfigMap and apply
it to each node, as described in
[Reconfiguring a kubeadm cluster](/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure/).
To set the algorithm on a node as it joins, pass a `KubeletConfiguration` patch to
`kubeadm join --patches`.

## Replace the existing certificates

Changing the configuration doesn't replace certificates that the kubelet already has. Each one
switches at a different time.

* **Client certificate.** The kubelet uses the new algorithm at its next renewal, which happens
  when 70% to 90% of the certificate's lifetime has passed. With kubeadm's default one-year
  certificates, that can be months away.
* **Serving certificate issued through a CSR** (`serverTLSBootstrap: true`). It also switches
  at its next renewal. To switch now, remove the current serving certificate and restart the
  kubelet. The kubelet requests a new serving certificate straight away, and you need to
  approve that CSR the same way you approve other kubelet serving CSRs.

  ```shell
  sudo rm /var/lib/kubelet/pki/kubelet-server-*.pem
  sudo systemctl restart kubelet
  ```

* **Self-signed serving certificate** (`serverTLSBootstrap: false`). The kubelet never replaces
  it by itself. To switch, remove `kubelet.crt` and `kubelet.key` and restart the kubelet.

  ```shell
  sudo rm /var/lib/kubelet/pki/kubelet.crt /var/lib/kubelet/pki/kubelet.key
  sudo systemctl restart kubelet
  ```

  The new certificate comes with a new self-signed certificate authority. Any client that was
  set up to trust the old certificate must be updated to trust the new one.

## Check which algorithm a certificate uses

On the node, inspect the certificate files.

```shell
sudo openssl x509 -in /var/lib/kubelet/pki/kubelet-client-current.pem -noout -text | grep -E "Public Key Algorithm|NIST CURVE"
sudo openssl x509 -in /var/lib/kubelet/pki/kubelet-server-current.pem -noout -text | grep -E "Public Key Algorithm|NIST CURVE"
```

For a P-384 key, the output includes `NIST CURVE: P-384`. For an ML-DSA key, OpenSSL 3.5 and
later prints the algorithm name, for example `Public Key Algorithm: ML-DSA-65`. Older OpenSSL
versions print only its object identifier: `2.16.840.1.101.3.4.3.17` for ML-DSA-44,
`2.16.840.1.101.3.4.3.18` for ML-DSA-65, and `2.16.840.1.101.3.4.3.19` for ML-DSA-87.

You can also check a pending or recent CSR from the cluster.

```shell
kubectl get csr <csr-name> -o jsonpath='{.spec.request}' | base64 -d | openssl req -noout -text | grep -E "Public Key Algorithm|NIST CURVE"
```

## Recover when a component rejects the new algorithm

What you do depends on which component rejects the new key type, and on whether the node's
client certificate has already expired.

### The CSR is rejected

If the API server, a signer or an approver rejects the CSR for the new key, the kubelet keeps
its current certificate and keeps retrying. While that certificate is still valid, set the field
back to an algorithm the component accepts, for example `ECDSA-P256`, and restart the kubelet.
The kubelet requests a certificate with that algorithm within a few minutes, with no other
steps. Plan to replace the component, and switch again once it's fixed.

If the certificate has already expired, follow the steps in
[Provide new bootstrap credentials](#provide-new-bootstrap-credentials).

### The issued certificate is rejected

If a proxy or load balancer between the kubelet and the API server rejects the new client
certificate, the node loses contact with the API server as soon as the kubelet starts using it.
Setting the field back doesn't help, because the kubelet sends its renewal request with the
rejected certificate. Follow the steps in
[Provide new bootstrap credentials](#provide-new-bootstrap-credentials) straight away, even
though the certificate hasn't expired.

### Provide new bootstrap credentials

The kubelet can't renew its client certificate with the current one, so it needs bootstrap
credentials to request a new one. kubeadm removes the kubelet's bootstrap credentials after a
node joins, so you need to provide new ones.

1. On a control plane node, create a bootstrap token.

   ```shell
   sudo kubeadm token create
   ```

1. On the affected node, write a bootstrap kubeconfig that uses the token. It needs the API
   server address, the cluster CA certificate, and the token. For `<server-address>`, use the
   `server` value from the kubelet's kubeconfig, which is `/etc/kubernetes/kubelet.conf` on
   kubeadm clusters.

   ```shell
   sudo kubectl config --kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf set-cluster bootstrap \
     --server=<server-address> \
     --certificate-authority=/etc/kubernetes/pki/ca.crt --embed-certs
   sudo kubectl config --kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf set-credentials kubelet-bootstrap \
     --token=<token>
   sudo kubectl config --kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf set-context bootstrap \
     --cluster=bootstrap --user=kubelet-bootstrap
   sudo kubectl config --kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf use-context bootstrap
   ```

1. Set the key algorithm to one the component accepts, and restart the kubelet.

   ```shell
   sudo systemctl restart kubelet
   ```

The kubelet uses the bootstrap token to request a new client certificate. On kubeadm clusters
this request is approved automatically.

{{< caution >}}
Recovery with bootstrap credentials has to be done on each affected node. Check your signers
and proxies before you switch, and roll out to one node first, so that you find problems while the current
certificates are still valid.
{{< /caution >}}

## {{% heading "whatsnext" %}}

* Read about [TLS bootstrapping for the kubelet](/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/).
* Learn how to [configure certificate rotation for the kubelet](/docs/tasks/tls/certificate-rotation/).
* See the [kubelet configuration reference](/docs/reference/config-api/kubelet-config.v1beta1/).
