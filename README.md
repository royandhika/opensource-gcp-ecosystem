# 🚀 Low Budget GCP Ecosystem
### *Architecting Cloud-Native Environment on Local Infrastructure*

[![Docker](https://img.shields.io/badge/Docker-Enabled-blue?logo=docker&logoColor=white)](https://www.docker.com/) 
[![Infrastructure](https://img.shields.io/badge/Architecture-Cloud--Native-orange)](#)
[![Data-Engineering](https://img.shields.io/badge/Stack-Data%20Engineering-green)](#)

## 🎯 Project Overview
This project is a **Local-as-a-Cloud** infrastructure simulation designed to replicate the **Google Cloud Platform (GCP)** ecosystem. By leveraging Docker containerization, I have architected an environment that mimics GCP managed services using high-performance open-source alternatives.

It serves as a technical demonstration of building scalable, efficient, and cloud-agnostic data architectures.

---

## 🏗️ Architecture Blueprint

The entire ecosystem runs on **Docker**, ensuring service isolation and simulating Machine-to-Machine (M2M) communication identical to a production cloud environment.



### 🔨 Tech Stack Mapping

| GCP Managed Service | Local Open Source Equivalent | Role & Responsibility |
| :--- | :--- | :--- |
| **Cloud Storage (GCS)** | `MinIO` | **Object Storage:** Landing zone for Raw Data (Parquet/CSV) |
| **BigQuery** | `ClickHouse` | **Data Warehouse:** Federated Querying & OLAP Analytics |
| **Pub/Sub** | `Redpanda` | **Event Streaming:** High-throughput Message Broker (Kafka API) |
| **Bigtable** | `ScyllaDB` | **NoSQL DB:** Ultra-low latency wide-column storage |
| **Cloud SQL** | `PostgreSQL` | **RDBMS:** Relational Source Data & Metadata Management |
| **Dataflow / CDC** | `Kafka Connect` | **Data Pipeline:** Seamless CDC & Data Ingestion |

---

## 🚀 Key Implementations

### 1. Automated Data Ingestion & Enrichment
Python-based pipelines extract data from external APIs (e.g., PokeAPI), perform data cleaning, and execute enrichment logic before persisting the data into Object Storage.

### 2. High-Performance Columnar Storage (Parquet)
Data is persisted using **Apache Parquet**. This columnar format ensures storage efficiency and high-speed data access patterns compared to traditional row-based formats like CSV.

### 3. Federated Querying (Lakehouse Pattern)
Integration of **ClickHouse** with **MinIO** via the S3 Table Engine. This enables direct SQL querying against Parquet files in Object Storage, implementing a **Zero-ETL** approach where the compute (ClickHouse) is decoupled from the storage (MinIO).

```sql
-- Example: Querying today's data directly from MinIO
SELECT * FROM s3(
    'http://minio:9000/landing-zone/pokemon_2024-05-20.parquet',
    'minioadmin', 'minioadmin', 'Parquet'
);
```

# 🚀 Low Budget GCP Ecosystem
### *Architecting Cloud-Native Environment on Local Infrastructure*

<!-- [![Docker](https://img.shields.io/badge/Docker-Enabled-blue?logo=docker&logoColor=white)](https://www.docker.com/) 
[![Infrastructure](https://img.shields.io/badge/Architecture-Cloud--Native-orange)](#)
[![Data-Engineering](https://img.shields.io/badge/Stack-Data%20Engineering-green)](#) -->

## 🎯 Project Overview
Proyek ini adalah simulasi infrastruktur **Local-as-a-Cloud** yang mereplikasi ekosistem **Google Cloud Platform (GCP)**. Dengan memanfaatkan teknologi kontainerisasi, saya membangun *environment* yang mensimulasikan interaksi layanan *managed* GCP menggunakan alternatif *open-source* terbaik.

Ini merupakan pembuktian teknis dalam merancang arsitektur data yang skalabel, efisien, dan *cloud-agnostic*.

---

## 🏗️ Architecture Blueprint

Seluruh layanan berjalan di atas **Docker**, memastikan isolasi antar *service* dan mensimulasikan komunikasi antar-layanan (M2M) seperti di lingkungan Cloud asli.



### 🔨 Tech Stack Mapping

| GCP Managed Service | Local Open Source Equivalent | Role & Responsibility |
| :--- | :--- | :--- |
| **Cloud Storage (GCS)** | `MinIO` | **Object Storage:** Landing zone for Raw Data (Parquet/CSV) |
| **BigQuery** | `ClickHouse` | **Data Warehouse:** Federated Querying & OLAP Analytics |
| **Pub/Sub** | `Redpanda` | **Event Streaming:** High-throughput Message Broker (Kafka API) |
| **Bigtable** | `ScyllaDB` | **NoSQL DB:** Ultra-low latency wide-column storage |
| **Cloud SQL** | `PostgreSQL` | **RDBMS:** Relational Source Data & Metadata Management |
| **Dataflow / CDC** | `Kafka Connect` | **Data Pipeline:** Seamless CDC & Data Ingestion |

---

## 🚀 Key Implementations

### 1. Automated Data Ingestion & Enrichment
Script Python yang melakukan ekstraksi data dari API eksternal (PokeAPI), melakukan pembersihan data (*data cleaning*), dan melakukan pengayaan data (*enrichment*) secara otomatis sebelum disimpan ke dalam *Object Storage*.

### 2. High-Performance Storage (Parquet)
Data disimpan dalam format **Apache Parquet**. Format *columnar* ini memastikan efisiensi ruang penyimpanan dan kecepatan akses data yang tinggi dibandingkan CSV tradisional.

### 3. Federated Querying (Lakehouse Pattern)
Mengintegrasikan **ClickHouse** dengan **MinIO** menggunakan S3 Table Engine. Hal ini memungkinkan kueri SQL langsung ke file Parquet di *Object Storage* tanpa perlu memindahkan data ke dalam database (Zero-ETL approach).

---

## 🛠️ Getting Started

### Prerequisites
* Docker & Docker Compose
* Python 3.x (untuk data ingestion script)

### Quick Start
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/username/low-budget-gcp.git](https://github.com/username/low-budget-gcp.git)

## 📦 Showcase 1: Containerized Federated Query (Local BigQuery)

A core feature of this architecture is **ClickHouse's** ability to perform **Federated Queries** directly against Parquet files stored in **MinIO**. This replicates BigQuery's *External Table* functionality within a fully **containerized environment**.

### Architectural Advantages:
1. **Dockerized Decoupling:** Every component runs as a Docker container, ensuring portability and isolated scaling of Storage vs. Compute.
2. **Zero-ETL Exploration:** Enables data exploration without the need to physically ingest or "load" data into the database.
3. **Parquet Optimization:** Supports strict schema enforcement and high compression, optimized for OLAP workloads.

### SQL Implementation Example:
To query Pokemon data landed in MinIO by the Python ingestion script:

```sql
SELECT 
    name, 
    height, 
    weight, 
    types 
FROM s3(
    'http://gcp-cloudstorage:9000/pokemon/pokemon.parquet', 
    '${MINIO_ROOT_USER}', 
    '${MINIO_ROOT_PASSWORD}', 
    'Parquet'
)
WHERE height > 10
ORDER BY weight DESC;
```

---

## 📈 Business Scenario: Real-time Data Landing

This project simulates a **Data Landing & Ingestion pipeline** from external sources to a Data Lake, mimicking real-world enterprise workflows:

1. **Extraction:** A Python script (`fetch_pokeapi.py`) extracts data from an external REST API (PokeAPI).
2. **Transformation:** Data is converted into **Apache Parquet** format for storage optimization and query performance.
3. **Landing:** The Parquet file is uploaded to **MinIO** (acting as Local GCS) into the `pokemon` bucket.
4. **Analysis:** Data Analysts/Scientists can immediately query the data from **ClickHouse** (acting as Local BigQuery) using the `s3()` function without moving the data into internal database storage.

---

## 🚀 Getting Started

### 1. Spin Up Infrastructure
Thanks to **Docker Compose**, the entire cloud ecosystem can be launched with a single command:
```bash
docker-compose up -d
```

### 2. Run the Ingestion Pipeline
Ensure Python dependencies are installed (`pandas`, `minio`, `pyarrow`, `requests`):
```bash
python cloudstorage/fetch_pokeapi.py
```

### 3. Analyze in ClickHouse
Connect to ClickHouse (default port `8123`) using a client like DBeaver or `clickhouse-client`, and run the federated query to see the landed data from MinIO.

---

## 📂 Project Structure
- `cloudstorage/`: Python scripts for data extraction and MinIO interaction.
- `pubsub/`: Kafka Connect configurations for data streaming sinks/sources.
- `airflow/`: (Optional) Orchestrator for pipeline scheduling.
- `docker-compose.yaml`: The backbone of the project, orchestrating the entire local GCP infrastructure.

---
*This project was built to demonstrate proficiency in designing scalable, cost-effective, and fully containerized data architectures following industry best practices.*
