---
title: "Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)"
description: "A seccomp profile restricts which system calls a container can make. Kubernetes v1.38 lets a Pod pull its seccomp profile from an OCI registry, the same way it pulls its container images. With the alpha SecurityProfileOCI feature gate enabled, you set the type of the seccompProfile to OCI and point "
pubDate: 2026-12-22
category: "Kubernetes"
source: "Kubernetes Blog"
link: "https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/"
---

A seccomp profile restricts which system calls a container can make. Kubernetes v1.38 lets a Pod pull its seccomp profile from an OCI registry, the same way it pulls its container images. With the alpha SecurityProfileOCI feature gate enabled, you set the type of the seccompProfile to OCI and point 
