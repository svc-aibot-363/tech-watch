---
title: "Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations"
description: "Whenever a large Kubernetes cluster slows down, etcd usually takes the blame. This however has not been the case for many years as Kubernetes stopped requesting multi-gigabyte unpaginated reads from etcd. Closing this gap exposed a very different bottleneck. With enough disk performance headroom, et"
pubDate: 2026-12-29
category: "Kubernetes"
source: "Kubernetes Blog"
link: "https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/"
---

Whenever a large Kubernetes cluster slows down, etcd usually takes the blame. This however has not been the case for many years as Kubernetes stopped requesting multi-gigabyte unpaginated reads from etcd. Closing this gap exposed a very different bottleneck. With enough disk performance headroom, et
