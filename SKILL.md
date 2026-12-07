---
name: elasticache-valkey-guard
description: Air-gapped FinOps and Terraform audit skill for AWS ElastiCache Redis OSS 4/5/6 (+80%/+160% Extended Support starting Feb 1, 2027), zero-downtime Valkey 8 migration (-20% node cost, -33% Serverless), and AWS OpenSearch +100% (2x) Extended Support surcharges.
---

# AWS ElastiCache (Redis -> Valkey) & OpenSearch Extended Support Audit Skill

Use this zero-dependency offline skill to audit Terraform repositories for:
- **ElastiCache Redis OSS 4 & 5**: Actively billing **+80% Extended Support** since `2026-02-01` (+160% Year 3, zero Reserved Node discount).
- **ElastiCache Redis OSS 6**: Standard support ends `2027-01-31` -> **+80% surcharge starts `2027-02-01`**.
- **ElastiCache for Valkey 8**: Instant **20% cheaper per node** (`33%` on Serverless) with an in-place upgrade that preserves endpoints and Reserved Nodes.
- **AWS OpenSearch Service**: Elasticsearch `<= 7.8` (except `5.6`) & OpenSearch `1.0-1.2` / `2.3-2.9` jumped to **+100% (2x instance price)** on `2026-11-07`.

## Step 1: Run the Offline Read-Only Auditor

```bash
python3 -B scripts/audit_elasticache_valkey.py --path . --json-out ./valkeyshift_audit.json
```

## Step 2: Critical Terraform Migration Rules

1. **Snapshot First**: In-place `engine = "redis"` -> `engine = "valkey"` is one-way; create a manual snapshot first.
2. **Swap Parameter Group Family**: Replace `default.redis6.x` / `default.redis7` with a `valkey8` family group (`create_before_destroy = true`, preserving `.cluster.on` if cluster mode is enabled).
3. **Avoid Silent Deferred Drift (`terraform-provider-aws` #44632)**: Set `apply_immediately = true` during your scheduled change window.

## Step 3: FinOps CSV, HCL Patch & AWS FinOps Trifecta Bundle

See `README.md` for **ValkeyShift Pro CLI ($29)** and the **AWS Extended Support FinOps Trifecta Bundle ($69)** covering EKSGuard + RDSGuard + ValkeyShift.
