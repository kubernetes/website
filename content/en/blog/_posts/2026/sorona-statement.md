---
layout: blog
title: "Joint Statement on sorona.xyz and Vulnerability Disclosures"
date: 2026-12-15
slug: sorona-statement
author: >
  Kubernetes Steering Committee,
  Kubernetes Security Response Committee,
  Kubernetes SIG Security,
  etcd Product Security Committee
---

## What Happened

On December 10, we learned that a website called sorona.xyz was presenting itself as a channel for the disclosure of Kubernetes and etcd vulnerabilities and providing a bug bounty for those vulnerabilities. They were subsequently contacted and asked to delist both.

The only authorized avenues for reporting a vulnerability in Kubernetes are via email to the [Security Response Committee](https://kubernetes.io/docs/reference/issues-security/security/#report-a-vulnerability) or through [HackerOne](https://hackerone.com/kubernetes?type=team). The only authorized avenue for reporting a vulnerability in etcd is via the [Security Vulnerability Reporting form](https://github.com/etcd-io/etcd/security/advisories/new) on GitHub. The [Security Response Committee](https://kubernetes.io/docs/reference/issues-security/security/#report-a-vulnerability) is the only CVE Numbering Authority (CNA) for both projects.

## The Problem

The fundamental problem with Sorona’s program is lack of consent. To help someone, they have to want your help and participate with you in whatever you are doing. “Helping” someone without their consent is not helpful; it’s causing a problem.

Project maintainers were not contacted by sorona.xyz prior to inclusion in their program. Furthermore, their [terms](https://sorona.xyz/terms) include provisions that are not standard in the process of a security disclosure:

“For each Live Submission, you grant Sorona and its partners a worldwide, irrevocable, perpetual, non-exclusive, transferable, sublicensable, royalty-free license to use, reproduce, modify, create derivative works of, display, disclose, distribute, sublicense, and sell the Submission and any derivatives, for any purpose and without attribution or further compensation beyond any bounty actually paid. Submissions are not confidential to you, and we may share and sell them to third parties, including affected vendors, customers, and intelligence partners.”

By their own terms, it is entirely possible that a report made to sorona.xyz may be packaged up and sold to anyone, bad actors included. The reporter has no awareness of or control over the use of a disclosure after submission, nor the ability to publicly disclose themselves after a period of time. Vulnerabilities may never be reported back to the project, giving us no opportunity to resolve the issue and effectively leaving something exploitable in the wild. This is not what a responsible, coordinated disclosure looks like.

We are not the only project affected by this; many others within our ecosystem and beyond were listed and have issued public statements. As a result, sorona.xyz appears to have paused their program for an undefined period of time. We have not been in communication with them about this and do not know what their plans are; regardless of any potential changes to their program, the above documented disclosure channels will remain the only official ways to report vulnerabilities in Kubernetes or etcd.

## Unofficial Reports

If you reported a [Kubernetes](https://kubernetes.io/docs/reference/issues-security/security/) or [etcd](https://github.com/etcd-io/etcd/blob/main/security/README.md) vulnerability through sorona.xyz, please report that activity to the projects directly to ensure that it is actually addressed. We are not currently aware of any disclosures received from sorona.xyz.

Thank you,

Kubernetes Steering Committee

Kubernetes Security Response Committee

Kubernetes SIG Security

etcd Product Security Committee
