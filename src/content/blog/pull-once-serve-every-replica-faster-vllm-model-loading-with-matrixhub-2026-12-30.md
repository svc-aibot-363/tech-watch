---
title: "Pull once, serve every replica: faster vLLM model loading with MatrixHub"
description: "When a vLLM cluster scales out, every new GPU node downloads the same model from the public Hugging Face Hub. It is one of the most common startup bottlenecks in self-hosted inference: the weights of a..."
pubDate: 2026-12-30
category: "Kubernetes"
source: "CNCF"
link: "https://www.cncf.io/blog/2026/12/30/pull-once-serve-every-replica-faster-vllm-model-loading-with-matrixhub/"
---

When a vLLM cluster scales out, every new GPU node downloads the same model from the public Hugging Face Hub. It is one of the most common startup bottlenecks in self-hosted inference: the weights of a...
