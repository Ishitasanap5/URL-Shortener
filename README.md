[![CI](https://github.com/Ishitasanap5/URL-Shortener/actions/workflows/ci.yml/badge.svg)](https://github.com/Ishitasanap5/URL-Shortener/actions/workflows/ci.yml)

# Distributed URL Shortener

A URL shortening service built with **Java 21** and **Spring Boot**, designed for low-latency redirects using a layered read path (in-memory Bloom filter pre-check → Redis cache → PostgreSQL persistence) and Kafka-backed asynchronous click analytics.

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Language | Java 21 |
| Framework | Spring Boot (Maven / `./mvnw`) |
| Primary DB | PostgreSQL (`postgres:16-alpine`) |
| Cache | Redis (`redis:alpine`) |
| Messaging | Apache Kafka (`confluentinc/cp-kafka`) |
| ID Generation | Snowflake-inspired IDs + Base62 encoding |
| Containerization & CI | Docker, Docker Compose, GitHub Actions |

## Architecture & Flows

### High-Level System Design

```mermaid
graph TD
    Client -->|POST /shorten| API[Spring Boot API]
    Client -->|GET /{shortCode}| API

    API -->|Rate Limit| Redis[(Redis)]
    API -->|Shorten / Lookup| Service[UrlShortenerService]
    Service -->|Bloom check / hydrate| BF[BloomFilter - in-memory]
    Service -->|Cache hit/miss| Redis
    Service -->|Persistence & fallback| PG[(PostgreSQL)]
    Service -->|Async click event| Kafka[(Kafka)]
    Kafka -->|Consumer group| AnalyticsDB[(Click Analytics / DB)]
    API -->|GET /analytics/{shortCode}| Service
```

### Key Components
- **Snowflake-Inspired IDs + Base62:** Generates ordered, collision-resistant IDs and encodes them into compact short codes.
- **Bloom Filter Pre-Check:** Filters out non-existent short codes before hitting Redis or PostgreSQL; hydrated on startup.
- **Redis Cache + PostgreSQL Fallback:** Reduces database reads on hot redirects with TTL-based caching and per-IP rate limiting.
- **Kafka Click Analytics:** Publishes redirect events asynchronously so analytics persistence does not block `302` responses.

## API Reference

### `POST /shorten`
Creates (or returns existing) short link for a URL.
- **Responses:** `200 OK` (`shortUrl`, `shortCode`), `400 Bad Request`, `429 Too Many Requests`

### `GET /{shortCode}`
Resolves the short code and returns `302 Found` with `Location`, emitting an async click event.
- **Responses:** `302 Found`, `404 Not Found`

### `GET /analytics/{shortCode}`
Returns aggregated click counts, daily trends, and referrer breakdowns.

## Running Locally & Deployment

### Local (Docker Compose)
```bash
git clone [https://github.com/Ishitasanap5/URL-Shortener.git](https://github.com/Ishitasanap5/URL-Shortener.git)
cd URL-Shortener
cp .env.example .env
docker compose up --build
```

### Tests & CI
```bash
./mvnw -B test
docker build -t url-shortener:local .
```
CI runs `./mvnw -B test` and `docker build` automatically on pushes and pull requests to `main` via `.github/workflows/ci.yml`.

### Cloud Notes
Containerized and deployed on **AWS EC2** (`url-app`, `url-kafka`, `url-redis`, `url-postgres`), with inbound security groups restricted and secrets kept out of source control.

## Trade-Offs & Limitations (Interview Notes)
- **Bloom filter locality:** An in-memory bitset is fast per node, but multi-instance deployments need shared invalidation/hydration or a distributed filter to avoid stale misses.
- **Rate-limit boundaries:** Simple counter + TTL windows can allow edge bursts across window resets; sliding-window logs or Lua scripts tighten enforcement.
- **Clock skew:** Snowflake-style generators require NTP/clock-drift guards and monotonic sequence handling.
