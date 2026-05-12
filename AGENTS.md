# SlackerNews Terraform Modules — Agent Context

## Purpose

This repository contains Terraform modules that provision managed PostgreSQL 16 databases for SlackerNews on AWS, GCP, and Azure.

## Repository Structure

```
.
├── aws/          # Amazon RDS for PostgreSQL module
├── gcp/          # Cloud SQL for PostgreSQL module
├── azure/        # Database for PostgreSQL Flexible Server module
├── README.md     # User-facing documentation
└── LICENSE       # MIT License
```

Each module directory contains:
- `main.tf` — resource definitions
- `variables.tf` — input variables with descriptions, types, defaults, and validations
- `outputs.tf` — outputs including the `connection_uri`
- `versions.tf` — Terraform and provider version constraints
- `README.md` — module-specific documentation

## Key Design Decisions

1. **PostgreSQL 16** — aligned with the in-cluster default in the SlackerNews Helm chart
2. **Preset sizing + overrides** — `size` variable accepts `small`/`medium`/`large`/`extra_large`, but any cloud-specific spec can be overridden directly
3. **HA and encryption by default** — Multi-AZ / regional / zone-redundant HA enabled; encryption at rest enabled
4. **Connection URI output** — modules output a `postgres://` URI compatible with the SlackerNews Helm chart's `postgres.uri` value
5. **No network creation** — modules assume existing VPC / network / resource group; they only create the database and security rules

## Versioning

This repo follows semantic versioning. Git tags must use a `v` prefix (e.g., `v1.0.0`) to match Replicated release `version_label` values for the proxy registry.

## Common Tasks

- **Add a new cloud provider**: Create a new top-level directory following the structure of existing modules
- **Change sizing presets**: Update the `size_presets` local map in `main.tf` for the relevant provider
- **Update PostgreSQL version**: Update the version reference in `main.tf` (e.g., `engine_version` on AWS, `database_version` on GCP, `version` on Azure)
- **Add a new output**: Add to `outputs.tf` in the relevant provider directory

## Validation

Before committing changes, validate all modules:

```bash
for dir in aws gcp azure; do
  echo "=== $dir ==="
  (cd "$dir" && terraform init -backend=false && terraform validate)
done
```

## Links

- SlackerNews application: https://github.com/slackernews/slackernews
- Enterprise Portal content: https://github.com/slackernews/slackernews-enterprise-portal
