# RepoTally

> **Temporary project README — architecture and scope notes**
>
> This document records the currently approved direction. It is not a claim that the platform is implemented or production-ready.

## Overview

RepoTally is an API-driven GitHub analytics platform that collects and analyzes activity and repository data from a deliberately selected set of **20 GitHub repositories**. The selection will include the developer's own repository or repositories alongside popular external repositories.

The goal is to turn GitHub's source data into reliable, queryable analytics using a straightforward data-engineering architecture.

## Established architecture

The following decisions have been approved:

- **Python** handles GitHub API ingestion, source-data validation, and normalization.
- **PostgreSQL** provides relational storage.
- **Incremental upserts** are used to keep stored data current without blindly reloading everything.
- **Analytical SQL views** provide aggregation and reporting-ready datasets.
- The project will **not use dbt**.
- The project will **not introduce a separate dimensional data warehouse**.

### High-level data flow

```text
20 configured GitHub repositories
              |
              v
       GitHub API ingestion
              |
              v
   Validation and normalization
              |
              v
 PostgreSQL (incremental upserts)
              |
              v
       Analytical SQL views
              |
              v
       Analytics / reporting
```

## Scope and ownership

- RepoTally owns the selection and configuration of the 20 repositories.
- RepoTally owns GitHub API ingestion and the resulting repository analytics.
- The repository count is a defined project scope, not a target for an automatic discovery crawler.
- The ETL Monitoring Platform may observe RepoTally pipeline executions, but it does not select repositories or perform RepoTally's ingestion.

## Current status

**Architecture direction approved; implementation and detailed schema/API design are pending.**

The exact repository list, data entities, API endpoint coverage, rate-limit strategy, refresh cadence, and analytical views should be documented as they are finalized during design. They should not be assumed from this temporary README.

## Design principles

1. Keep ingestion, validation, storage, and analytics responsibilities clear.
2. Make ingestion repeatable and safe to rerun.
3. Preserve source-data quality and traceability.
4. Prefer PostgreSQL and SQL capabilities already selected over unnecessary infrastructure.
5. Keep monitoring integration separate from the core ingestion responsibility.

## Non-goals

- Replacing GitHub.
- Building a general-purpose ETL orchestrator.
- Using dbt or a separate dimensional warehouse.
- Delegating repository selection or ingestion to the monitoring platform.

---

*This README is a temporary project brief and should be updated when detailed design decisions are approved.*
