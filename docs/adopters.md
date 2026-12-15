<p align="center">
  <b>English</b> |
  <a href="i18n/ko/adopters.md">한국어</a> |
  <a href="i18n/ja/adopters.md">日本語</a> |
  <a href="i18n/zh/adopters.md">中文</a>
</p>

# Adopters of mongodb-operator

Organizations and projects using `keiailab/mongodb-operator` in production or evaluation. Self-registration is welcome — please add a row via Pull Request.

> Private users may report usage via GitHub Discussions or the private channel in [SECURITY.md](security.md).

## Production Users

Organizations running mongodb-operator with production-grade SLA.

| Organization | Components | Usage Pattern | Since Version | Current Version | Listed |
|---|---|---|---|---|---|
| [keiailab](https://github.com/keiailab) | MongoDBSharded (5 shards, 3 mongos, 3 config servers) | Production metadata storage, TLS + SCRAM-SHA-256, PDB, PriorityClass, ceph-rbd storage | v1.4.5 | v1.8.0 | 2026-05 |

## Evaluators

Users running the operator in POC, evaluation, or non-production environments.

| Organization / Project | Stage | Notes |
|---|---|---|
| _Self-registration welcome_ | — | Open a PR to add a row |

## How to add yourself

Open a Pull Request adding a row to one of the tables above:

```markdown
| **<Organization / Project>** ([profile](<URL>)) | <Components + Topology> | <Usage Pattern> | <Since Version> | <Current Version> | <YYYY-MM-DD> |
```

If you prefer private or anonymous listing, reach out through the security channel in [SECURITY.md](security.md) and a maintainer will add an *organization-anonymized* entry.

## CNCF Reference

This adopters list also serves as a public reference for projects tracking production adoption ("≥1 public adopter").
