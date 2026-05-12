# SlackerNews Terraform Modules

Terraform modules for provisioning managed PostgreSQL databases for [SlackerNews](https://slackernews.io).

## Overview

These modules provision managed PostgreSQL 16 instances on AWS RDS, GCP Cloud SQL, and Azure Database for PostgreSQL Flexible Server. They are optimized for SlackerNews deployments and output a `postgres://` connection URI that can be passed directly to the SlackerNews Helm chart.

## Features

- **PostgreSQL 16** — aligned with the in-cluster default version
- **High availability** — enabled by default (Multi-AZ on AWS, regional on GCP, zone-redundant on Azure)
- **Encryption at rest** — enabled by default on all providers
- **Preset sizing tiers** — `small`, `medium`, `large`, `extra_large` map to cloud-appropriate instance specs
- **Override capability** — experienced operators can override any cloud-specific spec directly
- **Connection URI output** — copy-paste ready for the SlackerNews Helm chart

## Modules

| Provider | Module Path | Service |
|----------|-------------|---------|
| AWS | `//aws` | Amazon RDS for PostgreSQL |
| GCP | `//gcp` | Cloud SQL for PostgreSQL |
| Azure | `//azure` | Database for PostgreSQL Flexible Server |

## Quick Start

### AWS

```hcl
module "slackernews_postgres" {
  source = "github.com/slackernews/slackernews-terraform//aws?ref=v1.0.0"

  name       = "slackernews-db"
  region     = "us-east-1"
  vpc_id     = "vpc-12345678"
  subnet_ids = ["subnet-12345678", "subnet-87654321"]
  size       = "medium"
}
```

### GCP

```hcl
module "slackernews_postgres" {
  source = "github.com/slackernews/slackernews-terraform//gcp?ref=v1.0.0"

  name       = "slackernews-db"
  project_id = "my-project"
  region     = "us-central1"
  size       = "medium"
}
```

### Azure

```hcl
module "slackernews_postgres" {
  source = "github.com/slackernews/slackernews-terraform//azure?ref=v1.0.0"

  name                = "slackernews-db"
  location            = "East US"
  resource_group_name = "my-rg"
  size                = "medium"
}
```

## Sizing Guide

| Tier | Recommended For |
|------|-----------------|
| **small** | Teams up to 50, light usage, evaluation |
| **medium** | Teams up to 500, moderate daily usage |
| **large** | Teams up to 2,000, heavy usage |
| **extra_large** | Enterprise deployments, very high concurrency |

## Connecting to SlackerNews

After running `terraform apply`, retrieve the connection URI:

```bash
terraform output -raw connection_uri
```

Use it when installing or upgrading SlackerNews:

```bash
helm install slackernews slackernews/slackernews \
  --set postgres.deploy_postgres=false \
  --set postgres.uri="$(terraform output -raw connection_uri)"
```

## Enterprise Portal (Replicated)

These modules are published through the [Replicated Enterprise Portal](https://www.replicated.com) proxy registry. Licensed customers can authenticate using their license ID:

```hcl
module "slackernews_postgres" {
  source  = "proxy.replicated.com/slackernews/slackernews-terraform/github"
  version = "1.0.0"
}
```

See the [SlackerNews documentation](https://docs.slackernews.io) for full setup instructions.

## Requirements

- Terraform >= 1.4.0
- Provider authentication configured for your cloud (AWS CLI, gcloud, or Azure CLI)
- Existing VPC / network / resource group (modules do not create these)

## License

MIT — see [LICENSE](LICENSE)
