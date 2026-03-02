<div align="center">

# ARCADE

**Attribute-based Retrofit for Context-aware Authorization in Database Engines**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

</div>

---

ARCADE is a framework for retrofitting relational databases with **attribute-based access control (ABAC)** using external authorization engines. It integrates [AWS Cedar](https://www.cedarpolicy.com/) as a policy decision point (PDP) into MySQL and PostgreSQL with minimal core modifications, enabling fine-grained, context-aware authorization without replacing existing DAC/RBAC mechanisms.

## Repositories

| Repository | Description |
|:-----------|:------------|
| [**cedar-agent-enhanced**](https://github.com/archarcade/cedar-agent-enhanced) | Cedar policy decision point with REST APIs, admin dashboard, entity synchronization, and cache invalidation for database integration |
| [**postgres-cedar-auth**](https://github.com/archarcade/postgres-cedar-auth) | `pg_authorization` extension and patches for PostgreSQL 17 enabling Cedar-based ABAC |
| [**mysql-cedar-auth**](https://github.com/archarcade/mysql-cedar-auth) | Cedar authorization and DDL audit plugins with patches for MySQL 8.0.43 |
| [**experiments**](https://github.com/archarcade/experiments) | Evaluation framework: workload generators, benchmarking scripts, and data processing pipelines |

## Docker Images

Pre-built Docker images are available via GitHub Container Registry for quick deployment:

```bash
# Cedar Policy Decision Point
docker pull ghcr.io/archarcade/cedar-agent:latest

# PostgreSQL with Cedar Authorization Extension
docker pull ghcr.io/archarcade/postgres-cedar:latest

# MySQL with Cedar Authorization Plugin
docker pull ghcr.io/archarcade/mysql:latest
```

## Quick Start

Deploy the full stack with Docker Compose using the [experiments](https://github.com/archarcade/experiments) repository, or run individual components:

```bash
# 1. Start the Cedar policy agent
docker run -d -p 8180:8180 ghcr.io/archarcade/cedar-agent:latest

# 2. Start PostgreSQL with Cedar authorization
docker run -d -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres \
  ghcr.io/archarcade/postgres-cedar:latest \
  -c shared_preload_libraries=pg_authorization \
  -c pg_authorization.enabled=on \
  -c pg_authorization.cedar_agent_url=http://host.docker.internal:8180

# Or start MySQL with Cedar authorization
docker run -d -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  ghcr.io/archarcade/mysql:latest
```

Refer to each repository's documentation for detailed configuration and usage instructions.

## Architecture Overview

```
┌──────────────┐     ┌─────────────┐
│   Client     │     │ Cedar Agent │ ◄── Policies, Entities, Schema
│  Application │     │   (PDP)     │
└──────┬───────┘     └──────▲──────┘
       │                    │ REST API
       │ SQL            ┌───┴────┐
       ▼                │        │
┌──────────────┐   ┌────┴───┐ ┌──┴─────┐
│  MySQL 8.0   │   │ Auth   │ │ Entity │
│  PostgreSQL  │──►│ Plugin │ │  Sync  │
│  (Database)  │   │  /Ext  │ │ Plugin │
└──────────────┘   └────────┘ └────────┘
```

- **Post-denial authorization**: External Cedar policies extend native database permissions — they can only grant additional access, never revoke existing permissions.
- **Minimal modifications**: Uses MySQL plugin APIs and PostgreSQL hooks instead of invasive core changes.
- **Entity synchronization**: DDL changes automatically propagate to the Cedar agent; policy updates trigger cache invalidation in the databases.

## License

Each repository is individually licensed. See the LICENSE file in each repository for details.
