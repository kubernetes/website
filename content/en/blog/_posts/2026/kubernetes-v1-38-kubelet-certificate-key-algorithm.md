---
layout: blog
title: "Kubernetes v1.38: Move Your Kubelet Certificates Off P-256"
draft: true
slug: kubernetes-v1-38-kubelet-certificate-key-algorithm
author: >
  Harshal Patil (Red Hat)
---

Every node in a Kubernetes cluster has two certificates that its kubelet creates keys for. The
client certificate proves to the API server that the kubelet really is that node. The serving
certificate protects the kubelet's HTTPS endpoint, which the API server and monitoring tools
connect to for logs, `exec`, and metrics.

Until now, you couldn't choose how those keys were generated. Starting with Kubernetes v1.38, you
can. Two new fields in the kubelet configuration file, `clientCertificateKeyAlgorithm` and
`serverCertificateKeyAlgorithm`, let you pick ECDSA P-384, RSA, or the post-quantum ML-DSA
algorithms. The default is still ECDSA P-256.

This post explains why you should change that default yourself, today, and how to do it safely.

## Why P-256 isn't good enough anymore

On December 2, 2026 the US National Security Agency published an
[advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
asking organizations to speed up their move to post-quantum cryptography right away. When it
describes the cryptography that organizations should find and replace, it lists "elliptic curves
other than P-384 or P-521 for ECDH or ECDSA". P-256, the curve the kubelet uses by default, is
one of those.

The kubelet's keys are about identity. Anyone who can recover a kubelet's private key can
pretend to be that node when talking to the API server, or pretend to be that node's kubelet
when a client connects to it. The advisory doesn't say P-256 is broken today. It does ask you
not to wait for defaults to change before you move off it.

It's worth being clear about what these keys don't do. They don't decide whether someone can
read the kubelet's traffic. That depends on the TLS key exchange, which is negotiated
separately. As the earlier post on
[post-quantum cryptography in Kubernetes](/blog/2025/07/18/pqc-in-k8s/) explains, Kubernetes
components built with Go 1.24 or later already use the hybrid post-quantum key exchange
`X25519MLKEM768` by default. Changing the kubelet's key algorithm protects node identity. It
doesn't change encryption.

## Which algorithm to choose

The **ML-DSA** algorithms (`ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`) are post-quantum signatures,
and they're where this is heading. Use them if your cluster is ready. That takes more than the
kubelet setting.

- The API server only accepts certificate signing requests with ML-DSA keys if the
  `CertificateSigningRequestMLDSA` feature gate is turned on. In v1.38 that gate is beta and off
  by default.
- An ML-DSA serving certificate needs TLS 1.3, so you also have to set
  `tlsMinVersion: VersionTLS13` in the kubelet configuration.
- Everything that connects to the kubelet directly has to understand ML-DSA, which means Go
  1.27 or later, or OpenSSL 3.5 or later. In testing, metrics-server v0.9.1 couldn't scrape
  a node with an ML-DSA serving certificate, so `kubectl top` showed `<unknown>` for it.
- Kubelets older than v1.38 can't load ML-DSA keys at all, which makes rolling a node back
  harder.
- An ML-DSA certificate is only as strong as the CA that signs it. If your cluster CA uses RSA
  or ECDSA, as it does by default on kubeadm clusters, node identity still isn't post-quantum.

If your cluster isn't ready for ML-DSA yet, use **ECDSA P-384**. It isn't post-quantum, but the
advisory names the CNSA 1.0 algorithms, which include P-384, as an interim solution. It works
with the certificate signers built into Kubernetes, every Go and OpenSSL client that talks to
the kubelet today can verify it, and rolling a node back to a kubelet older than v1.38 still
works.

You don't have to use the same algorithm for both certificates. A good middle step is ML-DSA
for the client certificate, which only the API server and anything in front of it check, and
P-384 for the serving certificate, which every monitoring tool has to accept.

## How to switch

Set both fields in the kubelet configuration file on a node, and restart the kubelet.

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
rotateCertificates: true
clientCertificateKeyAlgorithm: ML-DSA-65
serverCertificateKeyAlgorithm: ML-DSA-65
tlsMinVersion: VersionTLS13
```

An ML-DSA serving certificate needs `tlsMinVersion: VersionTLS13`. If your cluster isn't ready
for ML-DSA, set both fields to `ECDSA-P384` instead, and leave `tlsMinVersion` as it is.

The kubelet doesn't throw away the certificates it already has. Each one switches to the new
algorithm the next time it's renewed. For the client certificate, that happens when 70% to 90%
of its lifetime has passed, which on a kubeadm cluster with one-year certificates can be months
away. The new [task page](/docs/tasks/tls/kubelet-certificate-key-algorithm/) shows how to
replace the serving certificate straight away, how to check which algorithm a certificate uses,
and how to roll the change out with kubeadm.

## Check before you switch

The API server and the certificate signers built into Kubernetes accept P-384, and ML-DSA once
the feature gate is on. The risk is in what sits around them. Before you change anything, look
for a certificate signer, a CSR approver, or a proxy in front of the API server that doesn't
accept the algorithm you picked.

These problems are easy to miss. If a signer rejects the new certificate request, the kubelet
keeps using its current certificate and keeps retrying, and the node stays `Ready`. Nothing
looks wrong until that certificate expires, which could be a year later. Then the node goes
`NotReady`, and getting it back means handing it new bootstrap credentials by hand.

So roll the change out to one node first, and watch its next certificate renewal. If something
rejects the new key while the current certificate is still valid, you can set the field back
and restart the kubelet, and it recovers on its own. The task page covers the
[recovery steps](/docs/tasks/tls/kubelet-certificate-key-algorithm/#recover-when-a-component-rejects-the-new-algorithm)
for every case, including the ones that need bootstrap credentials.

## What's next

The project is discussing the defaults, including P-384 in future patch releases and ML-DSA in
v1.39. You can follow that discussion in
[kubernetes/kubernetes#144751](https://github.com/kubernetes/kubernetes/issues/144751). You
don't need to wait for it. The fields are in v1.38 today, so you can move your nodes off P-256
now, whatever the default turns out to be.

Try the change in a staging environment before you roll it out to production.
