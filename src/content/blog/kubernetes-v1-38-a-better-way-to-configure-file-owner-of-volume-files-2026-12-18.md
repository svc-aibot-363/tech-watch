---
title: "Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files"
description: "With the recent release Kubernetes v1.38, file user ownership (UID) fields for configMap, secret, downwardAPI and projected volumes were promoted to beta. This feature is enabled by default via the AtomicWriteVolumeUserFields feature gate. The problemMany popular software requires strict file owners"
pubDate: 2026-12-18
category: "Kubernetes"
source: "Kubernetes Blog"
link: "https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/"
---

With the recent release Kubernetes v1.38, file user ownership (UID) fields for configMap, secret, downwardAPI and projected volumes were promoted to beta. This feature is enabled by default via the AtomicWriteVolumeUserFields feature gate. The problemMany popular software requires strict file owners
