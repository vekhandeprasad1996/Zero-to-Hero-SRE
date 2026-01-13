---

# 📊 Observability – Introduction

This repository is part of an **Observability learning series**.
In this first lecture, we focus on **understanding observability at a high level** before diving into OpenTelemetry and implementation details.

---

## 🎯 Objective

By the end of this lecture, you should understand:

* What **observability** means
* Why observability is critical for modern applications
* The **three pillars of observability**
* How metrics, logs, and traces work together
* What AWS services we will use in upcoming demos

---

## ❓ What is Observability?

**Observability** is the ability to understand **what is happening inside your application** by looking at its **outputs**.

In a real-world example like a **retail store application**, we don’t directly look inside the system.
Instead, we analyze what the system produces — its **outputs** — to understand its behavior.

---

## 📤 Application Outputs

The outputs of an application are:

* **Metrics**
* **Logs**
* **Traces**

These three outputs form the **three pillars of observability**.

---

## 🧱 The Three Pillars of Observability

### 1️⃣ Metrics

**Metrics are numbers over time.**

Think of metrics as **monitoring dashboard values**.

Examples:

* CPU usage
* Request rate
* Response time
* Error percentage

Metrics answer:

* **What happened**
* **When it happened**

📌 Example:

> API response time increased from 100ms to 10s at 3:00 PM

Metrics tell you **there is a problem**, but not **why**.

---

### 2️⃣ Logs

**Logs are time-stamped event records.**

They describe **what happened inside a specific component**.

Examples:

* `ERROR: Database connection timed out`
* `WARNING: Retrying connection (1/3)`

Logs answer:

* **What went wrong**
* **Where it went wrong (which service)**

📌 Limitation:
In a **microservices architecture**, logs from one service do not show the **full end-to-end picture**.

---

### 3️⃣ Traces

**Traces show the complete journey of a request through the system.**

A single user request may pass through:

* Ingress
* UI service
* Catalog service
* Cart service
* Checkout service
* Databases, caches, queues

Traces provide:

* End-to-end request flow
* Time spent in each step
* Exact point of failure

Traces answer:

* **Where the problem occurred**
* **Why it occurred**

---

## 🔗 Putting It All Together

| Pillar  | Purpose                                      |
| ------- | -------------------------------------------- |
| Metrics | Alert you that something is wrong            |
| Logs    | Give detailed error information              |
| Traces  | Show the full request journey and root cause |

👉 **Together, metrics, logs, and traces provide true observability.**

---

## ☁️ AWS Services Used in This Demo

In this project, we use the following AWS services:

### 🔍 Traces

* **AWS X-Ray** (CloudWatch Traces)

### 📈 Metrics

* **Amazon Managed Prometheus (AMP)**
* **Amazon Managed Grafana (AMG)**

### 🪵 Logs

* **Amazon CloudWatch Logs**

---

## 🔧 How Data Is Collected

To collect metrics, logs, and traces from applications, we use:

* **OpenTelemetry**
* **AWS Distro for OpenTelemetry (ADOT)**
* **OpenTelemetry Collectors**

These collectors:

* Collect telemetry data from applications
* Export it to AWS services (X-Ray, AMP, CloudWatch)

---

## 🧠 Key Takeaway

> **Observability is not about tools —
> it’s about understanding your system using metrics, logs, and traces.**

---

Happy learning! 🚀
