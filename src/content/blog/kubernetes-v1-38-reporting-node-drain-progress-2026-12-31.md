---
title: "Kubernetes v1.38: Reporting Node Drain Progress"
description: "When a Kubernetes administrator runs kubectl drain on a Node, the operation is visible through the command's output. There are also signs that the Node is cordoned and that Pods are being evicted, but there is no clear signal showing when the command completes or whether a drain is in fact ongoing. "
pubDate: 2026-12-31
category: "Kubernetes"
source: "Kubernetes Blog"
link: "https://kubernetes.io/blog/2026/12/31/kubernetes-v1-38-kubectl-drain-node-conditions/"
---

When a Kubernetes administrator runs kubectl drain on a Node, the operation is visible through the command's output. There are also signs that the Node is cordoned and that Pods are being evicted, but there is no clear signal showing when the command completes or whether a drain is in fact ongoing. 
