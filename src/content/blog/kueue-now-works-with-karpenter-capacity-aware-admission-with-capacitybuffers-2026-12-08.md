---
title: "Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers"
description: "Many teams run batch and AI/ML workloads on clusters that grow and shrink with demand. Kueue decides when those workloads can start, and an autoscaler such as Karpenter adds the nodes they need. Until now, Kueue could admit a job before Karpenter had the nodes for it, because Kueue had no way to ask"
pubDate: 2026-12-08
category: "Kubernetes"
source: "Kubernetes Blog"
link: "https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/"
---

Many teams run batch and AI/ML workloads on clusters that grow and shrink with demand. Kueue decides when those workloads can start, and an autoscaler such as Karpenter adds the nodes they need. Until now, Kueue could admit a job before Karpenter had the nodes for it, because Kueue had no way to ask
