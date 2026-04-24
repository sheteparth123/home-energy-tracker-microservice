# ⚡ Home Energy Tracker
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-000?style=for-the-badge&logo=apachekafka)
![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)
![InfluxDB](https://img.shields.io/badge/InfluxDB-22ADF6?style=for-the-badge&logo=InfluxDB&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)

A production-grade **microservices reference implementation** for monitoring and analyzing household electricity usage. This system demonstrates high-volume data ingestion, asynchronous processing, and a modern observability stack using **Java 21** and **Spring Boot 4**.

---

## 📖 Overview

The **Home Energy Tracker** models a real-world IoT ecosystem. It collects power metrics (watts) and timestamps from smart plugs, processes them through a streaming pipeline, and provides actionable insights via a unified API Gateway.

### The Problem It Solves
Raw device events are high-volume and "noisy." This project demonstrates:
* **Reliable Ingestion:** Handling bursts of data without dropping packets.
* **Decoupled Processing:** Separating heavy time-series writes from metadata updates.
* **Specialized Storage:** Using **InfluxDB** for performance metrics and **MySQL** for durable domain data.

---

## 🏗️ Architecture & Tech Stack

The system leverages a "Gateway" pattern for centralized security and resilience.

### Core Technologies

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-000?style=for-the-badge&logo=apachekafka)
![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)
![InfluxDB](https://img.shields.io/badge/InfluxDB-22ADF6?style=for-the-badge&logo=InfluxDB&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)

* **Backend:** Java 21, Spring Boot 4 / 3.5 (Spring AI)
* **Communication:** REST (Synchronous) & Apache Kafka (Asynchronous)
* **Databases:** MySQL 8 & InfluxDB 2
* **Security:** Keycloak (OAuth2 / JWT)
* **Resilience:** Resilience4j (Circuit Breakers)
* **Observability:** Prometheus & Grafana

### Service Breakdown

| Service | Port | Responsibility | Key Tech |
| :--- | :--- | :--- | :--- |
| **api-gateway** | `9000` | Public entry, JWT validation, Circuit breaking | Spring Cloud Gateway |
| **user-service** | `8080` | User accounts and identity persistence | JPA, MySQL |
| **device-service** | `8081` | Device registry and metadata | JPA, MySQL |
| **ingestion-service**| `8082` | High-speed HTTP ingestion to streaming pipeline | Kafka Producer |
| **usage-service** | `8083` | Time-series storage and aggregation logic | InfluxDB, Kafka |
| **alert-service** | `8084` | Threshold monitoring and email notifications | Kafka, Mailpit |
| **insight-service** | `8085` | AI-backed usage explanations (LLM) | Spring AI, Ollama |

---

## 🚦 System Flow

1. **Ingestion:** Smart devices POST readings to the `ingestion-service`.
2. **Streaming:** Data is published to the `energy-usage` Kafka topic.
3. **Processing:** `usage-service` consumes events, writes to **InfluxDB**, and checks thresholds.
4. **Alerting:** If a spike is detected, an alert is sent to the `alert-service` for email delivery.
5. **Observation:** The **API Gateway** monitors health; if a service fails, the **Circuit Breaker** prevents a system-wide crash.

---

## 🚀 Getting Started

### Prerequisites
* **JDK 21+**
* **Docker & Docker Compose**
* **Maven** (or use included `./mvnw`)

### 1. Infrastructure Setup
Start the supporting ecosystem (Kafka, Databases, Keycloak, etc.):
```bash
docker compose up -d

### Build Services

Each microservice is its own Maven project. You can package them all from the root (if using a parent POM) or navigate to each directory.

**To build all services at once:**
```bash
./mvnw clean package -DskipTests
```

**To build an individual service:**
```bash
cd user-service && ./mvnw clean package -DskipTests && cd ..
```

---

### GitHub README (Markdown Format)

```markdown
# ⚡ Home Energy Tracker

A production-grade **microservices reference implementation** for monitoring and analyzing household electricity usage. This system demonstrates high-volume data ingestion, asynchronous processing, and a modern observability stack using **Java 21** and **Spring Boot 4**.

---

## 📖 Overview

The **Home Energy Tracker** models a real-world IoT ecosystem. It collects power metrics (watts) and timestamps from smart plugs, processes them through a streaming pipeline, and provides actionable insights via a unified API Gateway.

### The Problem It Solves
Raw device events are high-volume and "noisy." This project demonstrates:
* **Reliable Ingestion:** Handling bursts of data without dropping packets.
* **Decoupled Processing:** Separating heavy time-series writes from metadata updates.
* **Specialized Storage:** Using **InfluxDB** for performance metrics and **MySQL** for durable domain data.

---

## 🏗️ Architecture & Tech Stack

The system leverages a "Gateway" pattern for centralized security and resilience.

### Core Technologies
* **Backend:** Java 21, Spring Boot 4 / 3.5 (Spring AI)
* **Communication:** REST (Synchronous) & Apache Kafka (Asynchronous)
* **Databases:** MySQL 8 & InfluxDB 2
* **Security:** Keycloak (OAuth2 / JWT)
* **Resilience:** Resilience4j (Circuit Breakers)
* **Observability:** Prometheus & Grafana

### Service Breakdown

| Service | Port | Responsibility | Key Tech |
| :--- | :--- | :--- | :--- |
| **api-gateway** | `9000` | Public entry, JWT validation, Circuit breaking | Spring Cloud Gateway |
| **user-service** | `8080` | User accounts and identity persistence | JPA, MySQL |
| **device-service** | `8081` | Device registry and metadata | JPA, MySQL |
| **ingestion-service**| `8082` | High-speed HTTP ingestion to streaming pipeline | Kafka Producer |
| **usage-service** | `8083` | Time-series storage and aggregation logic | InfluxDB, Kafka |
| **alert-service** | `8084` | Threshold monitoring and email notifications | Kafka, Mailpit |
| **insight-service** | `8085` | AI-backed usage explanations (LLM) | Spring AI, Ollama |

---

## 🚦 System Flow

1. **Ingestion:** Smart devices POST readings to the `ingestion-service`.
2. **Streaming:** Data is published to the `energy-usage` Kafka topic.
3. **Processing:** `usage-service` consumes events, writes to **InfluxDB**, and checks thresholds.
4. **Alerting:** If a spike is detected, an alert is sent to the `alert-service` for email delivery.
5. **Observation:** The **API Gateway** monitors health; if a service fails, the **Circuit Breaker** prevents a system-wide crash.

---

## 🚀 Getting Started

### Prerequisites
* **JDK 21+**
* **Docker & Docker Compose**
* **Maven** (or use included `./mvnw`)

### 1. Infrastructure Setup
Start the supporting ecosystem (Kafka, Databases, Keycloak, etc.):
```bash
docker compose up -d
```

### 2. Build Services
Package the microservices into JAR files:
```bash
# Build all modules
./mvnw clean package -DskipTests
```

### 3. Quick Pipeline Test
Simulate a device reading:
```bash
curl -X POST http://localhost:8082/api/v1/ingestion \
  -H 'Content-Type: application/json' \
  -d '{"deviceId":"dev-01","timestamp":"2026-04-24T12:00:00Z","watts":1500}'
```

---

## 📊 Observability Dashboards

Monitoring tools are pre-configured to scrape Actuator endpoints:

* **Grafana:** `http://localhost:3000` (admin/admin)
* **Prometheus:** `http://localhost:9090`
* **Kafka UI:** `http://localhost:8070`
* **Mailpit:** `http://localhost:8025`

---
## 🛠️ Troubleshooting & Common Issues

Running a microservices stack locally can be resource-intensive. Here are the most common issues and how to fix them:

### 1. Connection Refused (Kafka/DB)
* **Issue:** Services fail to start with `ConnectionRefusedException` or `Broker may not be available`.
* **Fix:** Docker containers often take 10-20 seconds to be "Ready" even after they are "Started." Use `docker ps` to ensure all infrastructure is healthy before running the Spring Boot apps.

### 2. Port Conflicts
* **Issue:** `BindException: Address already in use`.
* **Fix:** This project uses several ports (9000, 8080-8085). Ensure you don't have other local databases (MySQL) or Spring apps running. Use `lsof -i :<port>` to find and kill the process.

### 3. InfluxDB Authentication
* **Issue:** `401 Unauthorized` when the `usage-service` tries to write data.
* **Fix:** Ensure the `INFLUXDB_TOKEN` in your `application.properties` matches the token generated in the InfluxDB UI (`http://localhost:8072`).

### 4. Keycloak JWT Validation Failure
* **Issue:** Gateway returns `401` or `403` even with a valid token.
* **Fix:** This usually happens if the Gateway cannot reach Keycloak's JWKS endpoint. Ensure `host.docker.internal` is mapped correctly if running the Gateway inside Docker, or use `localhost` if running on the host.

### 5. Memory Exhaustion
* **Issue:** Docker containers or IDE crashing.
* **Fix:** This stack requires at least **8GB of RAM** dedicated to Docker. You can limit JVM memory for each service by adding `-Xmx256m` to the VM options.

### 6. Missing Data in Grafana
* **Issue:** Dashboards show "No Data."
* **Fix:** Ensure the Prometheus scrape targets are UP at `http://localhost:9090/targets`. Prometheus must be able to reach your host IP to pull metrics from the microservices.

## 🛠️ Future Roadmap
- [ ] **Frontend:** Develop a React dashboard for real-time charts.
- [ ] **Kubernetes:** Add Helm charts for cloud-native deployment.
- [ ] **Security:** Implement fine-grained AuthZ scopes.

<img width="4158" height="8192" alt="Smart Device Usage Alert-2026-04-23-050632" src="https://github.com/user-attachments/assets/eb9e8c2c-58eb-41d5-b237-01a42201e844" />



