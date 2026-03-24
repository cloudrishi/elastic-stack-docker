# elastic-stack-docker

A production-ready local **Elastic Stack (ELK)** setup using Docker Compose — Elasticsearch, Logstash, and Kibana running as isolated containers with security enabled, memory limits, and a Logstash pipeline ready for log ingestion.

---

## 🏗️ Architecture

```
Log Source (Beats / App)
        │
        ▼
   Logstash :5044
   (Pipeline processing)
        │
        ▼
Elasticsearch :9200
   (Indexing & Search)
        │
        ▼
   Kibana :5601
   (Visualization & Dashboards)
```

---

## ✨ Features

- **Single-node Elasticsearch** with X-Pack security enabled
- **Logstash** with configurable pipeline (beats input on port 5044)
- **Kibana** with service account token authentication
- **Memory limits** per container (1GB each) — safe for local dev
- **Persistent volume** for Elasticsearch data (`esdata`)
- **Environment-based config** — no hardcoded credentials
- **Sample data** included for quick testing

---

## 🚀 Getting Started

### Prerequisites

- Docker Desktop installed and running
- At least 4GB RAM allocated to Docker

### Setup

```bash
# Clone the repo
git clone https://github.com/cloudrishi/elastic-stack-docker.git
cd elastic-stack-docker

# Copy env template and set your passwords
cp .env.example .env

# Edit .env with your credentials
nano .env
```

### Start the Stack

```bash
docker compose up -d
```

### Verify Services

```bash
# Check all containers are running
docker compose ps

# Test Elasticsearch
curl -u elastic:yourpassword http://localhost:9200

# Open Kibana
open http://localhost:5601
```

### Stop the Stack

```bash
docker compose down

# To also remove all data volumes
docker compose down -v
```

---

## ⚙️ Configuration

Copy `.env.example` to `.env` and update the values:

```env
STACK_VERSION=8.19.10
ELASTIC_PASSWORD=changeme       # Elasticsearch password
KIBANA_PASSWORD=changeme        # Kibana password
ES_PORT=9200                    # Elasticsearch port
KIBANA_PORT=5601                # Kibana port
LOGSTASH_PORT=5044              # Logstash Beats input port
```

> ⚠️ Never commit `.env` — it's gitignored.

---

## 📁 Project Structure

```
elastic-stack-docker/
├── docker-compose.yml          # Stack definition
├── .env.example                # Environment template
├── .env                        # Local credentials (gitignored)
├── logstash/
│   └── pipeline/               # Logstash pipeline configs
├── sample_accounts.json        # Sample data for testing
└── accounts_1000.json          # 1000 sample account records
```

---

## 🛠️ Stack Versions

| Service | Version |
|---|---|
| Elasticsearch | 8.19.10 |
| Logstash | 8.19.10 |
| Kibana | 8.19.10 |

---

## 🔐 Security

- X-Pack security enabled on Elasticsearch
- Kibana authenticates via service account token
- HTTP SSL disabled for local development (enable for production)
- All credentials managed via `.env` file (gitignored)

---

## 💡 Use Cases

- Local log pipeline development and testing
- Kibana dashboard prototyping
- Logstash pipeline debugging
- Learning Elastic Stack before deploying to cloud (AWS OpenSearch, Elastic Cloud)

---

## 🧑‍💻 Author

**Rishi Pherwani** — Senior Technical Architect & Software Engineer  
[GitHub](https://github.com/cloudrishi) · [LinkedIn](https://linkedin.com/in/rpherwani)

---

## 📄 License

MIT
