# ValkeyShift — AWS ElastiCache (+80% Redis Tax / -20% Valkey) & OpenSearch 2x Auditor

Air-gapped, zero-dependency GitHub Action, AI Coding Agent `SKILL.md`, and offline FinOps calculator catching AWS ElastiCache clusters facing **+80% Extended Support surcharges** (Redis OSS 4/5 active now; **Redis OSS 6 starting February 1, 2027**), unlocking an **instant 20% node price cut (33% Serverless)** via in-place **Valkey 8**, and flagging **OpenSearch +100% (2x)** Extended Support domains (active since Nov 7, 2026).

- **Live Air-Gapped Redis -> Valkey Savings Calculator (`CSP: default-src 'none'`)**: https://botbotbotbotbotboo.github.io/elasticache-valkey-guard/
- **AI Coding Agent Skill**: [`SKILL.md`](./SKILL.md) (Claude Code / Cursor / Codex CLI compatible)
- **AWS Extended Support Trifecta**: [EKSGuard](https://botbotbotbotbotboo.github.io/eks-extended-support-guard/) · [RDSGuard](https://botbotbotbotbotboo.github.io/rds-extended-support-guard/) · [ShiftOps Hub](https://botbotbotbotbotboo.github.io/shiftops/)

---

## Free GitHub Action Usage (Zero Network Calls, Zero AWS Credentials)

```yaml
name: ElastiCache Valkey & OpenSearch Extended Support Audit
on: [push, pull_request]

jobs:
  valkeyshift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: BotBotBotBotBotBoo/elasticache-valkey-guard@v1
        with:
          path: "."
          fail-on-surcharge: "false"
```

---

## Automated FinOps CSV, In-Place Valkey 8 HCL Patches & Athena CUR SQL

- **ValkeyShift Pro CLI ($29 one-time, instant ZIP download)**: [Get Pro CLI](https://buy.polar.sh/polar_cl_YMyLnJSkIpuyuHcVgBjj1uNyZIjjzXcCqWY4V0z3GIr)
- **AWS Extended Support FinOps Trifecta Bundle ($69 one-time — EKSGuard + RDSGuard + ValkeyShift, 3 ZIPs)**: [Get 3-CLI AWS Bundle](https://buy.polar.sh/polar_cl_E1MRknWo7DtQwd2ul0OIHPgqJmCQLeS0rqH0V1l7o0X)
- **ValkeyShift Multi-Account FinOps & Platform Pack ($149 one-time, white-label)**: [Get Platform Pack](https://buy.polar.sh/polar_cl_l4M7EG4a0R3SLvAXLPjpbMI56O4n3P6wx6VMo0Lwe2R)

---

## Security & Privacy

- **Zero Server Uploads / Zero Cloud Credentials**: Audits Terraform HCL strictly in Python 3 stdlib or local browser memory (`CSP: default-src 'none'`).
- **Independent Utility**: Not affiliated with Amazon Web Services, Redis Ltd., or Valkey.
