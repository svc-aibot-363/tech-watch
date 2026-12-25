---
title: "When OpenTelemetry context survives a message broker, and when it doesn’t"
description: "A request comes in over HTTP, a service publishes a message to Kafka, and another service picks it up. Both services create spans and nothing logs an error. But the consumer&#8217;s spans are in a different..."
pubDate: 2026-12-25
category: "Kubernetes"
source: "CNCF"
link: "https://www.cncf.io/blog/2026/12/25/when-opentelemetry-context-survives-a-message-broker-and-when-it-doesnt/"
---

A request comes in over HTTP, a service publishes a message to Kafka, and another service picks it up. Both services create spans and nothing logs an error. But the consumer&#8217;s spans are in a different...
