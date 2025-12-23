# Wikimedia Streaming Pipeline with Apache Kafka

## 📌 Project Overview

This project demonstrates a **real-world Apache Kafka streaming pipeline** using live data from **Wikimedia**.
The goal is to showcase how Kafka Producers, Consumers, Kafka Connect, and Kafka Streams work together in a practical data streaming architecture.

Although this project is implemented using **Java**, it is designed to teach **Kafka concepts**, so even non-programmers can benefit by following the architectural explanations and lectures.

---

## 🧩 What This Project Does

1. **Streams live Wikimedia data** using a Kafka Producer
2. **Publishes events to Apache Kafka topics**
3. **Consumes data from Kafka**
4. **Indexes data into OpenSearch** (ElasticSearch-compatible)
5. **Scales to advanced Kafka components**:

   * Kafka Connect (Source & Sink)
   * Kafka Streams (stream processing & analytics)

---

## 🏗️ Architecture

```
Wikimedia SSE Stream
        ↓
Kafka Producer (Java)
        ↓
Apache Kafka Topic
        ↓
Kafka Consumer (Java)
        ↓
OpenSearch
```

### Advanced Architecture (Later Stages)

```
Wikimedia SSE Stream
        ↓
Kafka Connect (SSE Source Connector)
        ↓
Apache Kafka
        ↓
Kafka Streams (Statistics & Counters)
        ↓
Kafka Connect (ElasticSearch Sink)
        ↓
OpenSearch
```

---

## 🔧 Technologies Used

* **Apache Kafka**
* **Java**
* **Kafka Producer & Consumer APIs**
* **Kafka Connect**
* **Kafka Streams**
* **OpenSearch** (ElasticSearch fork)
* **Server-Sent Events (SSE)**

---

## 📡 Data Source

* **Wikimedia Event Stream**
* Live stream of changes happening on Wikimedia platforms
* Accessed using **SSE (Server-Sent Events)**

> The Wikimedia stream link is provided in the course lectures.

---

## 🧪 Implementation Stages

### 1️⃣ Kafka Producer

* Connects to Wikimedia SSE stream
* Reads live events
* Sends events into a Kafka topic

### 2️⃣ Kafka Consumer

* Reads events from Kafka
* Pushes data into OpenSearch for indexing and search

### 3️⃣ Kafka Connect (Advanced)

* **SSE Source Connector**: Replaces custom producer logic
* **ElasticSearch Sink Connector**: Sends Kafka data to OpenSearch

### 4️⃣ Kafka Streams (Advanced)

* Processes the event stream
* Implements counter applications
* Computes real-time statistics on Wikimedia events

---

## 🎯 Learning Outcomes

By completing or following this project, you will learn:

* How Kafka Producers and Consumers work in real-world systems
* How to stream external data into Kafka
* How to integrate Kafka with OpenSearch
* When to use Kafka Connect vs custom producers/consumers
* How Kafka Streams processes data in real time
* End-to-end streaming pipeline design

---

## 👨‍💻 Who Should Use This Project?

* **Kafka beginners** – Learn core Kafka concepts
* **Java developers** – Hands-on Kafka programming
* **Data engineers** – Real-world streaming architecture
* **Non-programmers** – Conceptual understanding of Kafka pipelines

> Even if you don’t implement the code, following the architecture and lectures will still give you strong Kafka knowledge.

---

## 🚀 Getting Started

1. Set up Apache Kafka locally or using Docker
2. Create required Kafka topics
3. Implement or run:

   * Kafka Producer
   * Kafka Consumer
4. Configure OpenSearch
5. (Optional) Explore Kafka Connect and Kafka Streams

---

## 📚 Notes

* OpenSearch is used as it is an **open-source fork of ElasticSearch**
* ElasticSearch Sink Connector works seamlessly with OpenSearch
* A full walkthrough of the implementation is provided in the course

---

## 🔥 Next Steps

* Extend the stream processing logic
* Add monitoring and metrics
* Deploy using Docker or Kubernetes
* Scale with multiple Kafka partitions

---

## 🎉 Final Words

This project is designed as a **teaser into advanced Kafka usage** and a stepping stone into building production-grade streaming systems.

Happy streaming! 🚀
