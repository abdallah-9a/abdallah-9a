### Abdallah Rabie — Backend Software Engineer

```http
GET /api/v1/abdallah HTTP/1.1
200 OK · 1.2ms · X-Cache: HIT
```

```json
{
  "role": "Backend Software Engineer",
  "production": {
    "dawak": "80+ merged PRs across 2 production backends (monolith + pharmacy ops)",
    "shipped": [
      "credit wallet, ledger debits & RevenueCat webhook settlement",
      "row-level locking & PostgreSQL connection-exhaustion hardening",
      "Redis pub/sub + HMAC-signed HTTP bridge & anti-scraping rate limits"
    ]
  },
  "pypi": "pip install portmap-dev"
}
```

### Selected Work

| Project | Stack | Key Engineering Detail |
| --- | --- | --- |
| **Dawak** *(Production · Private)* | Django · DRF · Celery · Channels · Redis · PostgreSQL | Monolith & pharmacy-ops backends — credit ledger & RevenueCat webhooks, concurrency locking, anti-scraping rate limits, Redis/HTTP bridge |
| [**Portmap**](https://github.com/abdallah-9a/Portmap) | FastAPI · WebSockets · `psutil` | Published on PyPI (`portmap-dev`) — live port & Git project monitor |
| [**TweetFlow API**](https://github.com/abdallah-9a/tweetflow-api) | Django · DRF · PostgreSQL · Redis | Cut detail queries **152 → 3**; Redis cache-aside feed (**32× throughput**) |
| [**E-commerce API**](https://github.com/abdallah-9a/ecommerce-api) | Django · DRF · Redis · Celery · Stripe | `select_for_update()` locking, queries **24 → 4 (−83%)**, webhook state machine |
| [**Fast-Broadcast**](https://github.com/abdallah-9a/Fast-Broadcast) | FastAPI · WebSockets · Redis Pub/Sub | Multi-server room-based chat with real-time presence & event contract |
| [**SpeedRank-API**](https://github.com/abdallah-9a/SpeedRank-API) | DRF · Redis Sorted Sets · Locust | Sub-millisecond leaderboards load-tested at **500+ concurrent users** |

### Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" height="22" alt="Python"/>
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" height="22" alt="Django"/>
  <img src="https://img.shields.io/badge/DRF-A30000?style=flat-square&logo=django&logoColor=white" height="22" alt="DRF"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" height="22" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" height="22" alt="Celery"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" height="22" alt="SQLAlchemy"/>
</p>
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" height="22" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" height="22" alt="Redis"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" height="22" alt="Docker"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" height="22" alt="Linux"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" height="22" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" height="22" alt="Pytest"/>
</p>

### Connect

<p>
  <a href="https://abdallah-9a.github.io"><img src="https://img.shields.io/badge/Portfolio-2e6b45?style=flat-square&logo=googlechrome&logoColor=white" height="24" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/abdullah-rabie-000087220/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" height="24" alt="LinkedIn"/></a>
  <a href="mailto:abdallah.rabie.fayez@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" height="24" alt="Email"/></a>
</p>
