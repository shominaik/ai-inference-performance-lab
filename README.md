# AI Inference Performance Lab

### LLM Inference Benchmarking | Streaming Performance | Concurrency Analysis

A hands-on AI performance engineering project exploring how to benchmark Large Language Model (LLM) inference performance using **NVIDIA AIPerf**, **Ollama**, and **IBM Granite 4.0 Micro**.

This Proof of Concept (POC) focuses on understanding how AI models perform under different workload conditions, how quickly they generate responses, and how concurrency affects inference performance.

The project approaches AI performance testing from a QA and performance engineering perspective.

---

## 🎯 Project Overview

Traditional application performance testing often focuses on response time, throughput, concurrency, and error rates.

AI-powered applications introduce additional performance characteristics. In particular, streaming LLM responses require us to understand how quickly the first token arrives and how consistently subsequent tokens are generated.

The objective of this POC is to explore these AI-specific performance metrics through practical benchmarking.

### Key performance metrics

| Metric | Description |
|---|---|
| **TTFT** – Time to First Token | Time taken to receive the first generated token |
| **ITL** – Inter-Token Latency | Time between consecutive generated tokens |
| **Request Latency** | Total time taken to complete a request |
| **Output Token Throughput** | Number of generated tokens per second |
| **Request Throughput** | Number of completed requests per second |
| **Concurrency** | Number of requests executing simultaneously |
| **Error Rate** | Percentage of failed requests |

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| NVIDIA AIPerf 0.14.0 | AI inference workload generation and performance benchmarking |
| Ollama 0.40.21 | Local LLM serving and API endpoint |
| IBM Granite 4.0 Micro (350M) | Model under test |
| Python 3.13.17 | Benchmark environment |
| Windows 11 | Test workstation |
| Visual Studio Code | Development environment |

**Test environment:** Windows 11 laptop with 16 GB RAM.

**Model:** `granite4:350m`

**Endpoint:** Local Ollama API (`http://localhost:11434`)

**GPU telemetry:** Not collected in the initial experiments.

---

## 🏗️ High-Level Architecture

The benchmark uses NVIDIA AIPerf to generate workload requests and communicate with the locally hosted model through the Ollama API.

Ollama serves the Granite model and streams
