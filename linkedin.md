# LinkedIn Profile — Source of Truth

> Positioning is aligned with the résumé (`resume/resume.html`): **Data Platform Architect** —
> solution architecture, design standards and reviews, end-to-end delivery ownership, backend
> engineering roots, and large-scale cloud data platforms. Same verified facts and metrics back both.
> Web-application language is deliberately kept light. Keep in sync with `resume/resume.html`.



## Headline

```
Technical Lead & Data Platform Architect | Data Engineering · Large-Scale Cloud Data Platforms · Lakehouse · Security & Governance
```

(130 chars; LinkedIn limit 220.) Shorter fallback if needed: `Technical Lead & Data Platform Architect | Data Engineering`.

---

## About (2,253 chars; LinkedIn limit 2,600)

Technical Lead & Data Platform Architect
Sole data platform architect and final technical decision-maker for the company-wide platform.

I design and deliver the data platforms other teams build on. Over 16 years I have moved from backend engineering into large-scale cloud data platforms, and today I own the full arc: requirements to technical specifications, target architecture and design standards, and delivery through release and run, with security and compliance integrated from day one.

As technical lead, I am the final go/no-go decision-maker on data platform architecture, review code and architecture across the team, mentor two engineers (one has since been promoted), and sit on the hiring committee as a core member.

Three areas I drive:

▪ Solution Architecture & Delivery
I define target architectures, write the design documents behind them (HLD/LLD, architecture decision records, non-functional requirements), and lead design reviews. Delivery is owned end-to-end: CI/CD for every workload, release readiness and UAT coordination, runbooks, and data contracts and SLAs across teams.

▪ Data Engineering at Scale
I architected and operate a production Apache Iceberg lakehouse on GCP (BigQuery and Spark on Dataproc), fed by Scala/Spark pipelines ingesting approximately 100 GB/day of protobuf events, orchestrated on Cloud Composer (Airflow), with dbt Cloud as the modeling and semantic layer. Results: monthly spend cut by approximately 60% (from ¥1.2M to under ¥500K), stakeholder-facing data incidents reduced from 2–3 per month to fewer than one every two months, and pipeline maintenance down from 1–2 days a week to a few hours.

▪ Security, Governance & FinOps by Design
Column-level PII masking at ingest, GDPR right-to-erasure across Iceberg, IAM and secrets as Infrastructure-as-Code in Terraform, end-to-end lineage, and SOC 2 support. I extended the same governance to the AI layer with a custom MCP server, a governed data-access API for LLM applications.

I believe a modern platform must treat data as a product, and that the data platform architect's job is to make trade-offs explicit, write them down, and see them through to production. Open to conversations on solution architecture and data platform strategy.

---

## Experience

### Zeals Co., Ltd · Tokyo, Japan / Remote
*Career progression across three roles (Apr 2021 – Present); joined remotely, relocated to Tokyo in 2022.*

#### Staff Data Platform Engineer · Permanent · Nov 2023 – Present · Tokyo, Japan · On-site · 1,998 chars when pasted with blank lines (limit 2,000)

- Technical lead and sole data platform architect for the company-wide platform used by analytics, ML and BI teams. Final decision-maker on its architecture, with go/no-go sign-off on every production change.

- Review code and architecture across the data team and lead design reviews. Turn stakeholder requirements into specifications, design documents and standards.

- Mentor two engineers on code organization, code review and design; one has since been promoted.

- Core technical member of the hiring committee, a main interviewer for the team, and part of the final hiring decision.

- Led a cross-team effort with business and engineering to map where tenant data lives in the lakehouse, then built a tool that removes or masks a customer's data on request and verifies nothing is left. The same framework continuously scans for customer PII, for the team to label and act on.

- Led dbt Cloud adoption as the platform's modeling and metrics layer, with testing and docs standards; analytics engineers now own models. Cut data incidents from 2-3 a month to fewer than one every two months, and pipeline maintenance from 1-2 days a week to a few hours.

- Own delivery: CI/CD via GitHub Actions for all workloads, release readiness and UAT, runbooks. Defined data contracts, quality standards and SLAs across teams.

- Drove a platform-wide cost program (BigQuery optimization, Iceberg migration): spend down about 60% (¥1.2M to under ¥500K), query runtime down up to 90%.

- Defined the target architecture: a production Iceberg lakehouse on GCS, queried by BigQuery and Spark on Dataproc. Built the core pipeline framework: Scala/Spark ingestion of about 100 GB/day (peaks of 1 TB) on Cloud Composer (Airflow).

- Own security and compliance by design: PII masking at ingest; resources, IAM and secrets as code in Terraform; SOC 2 work with security engineers.

- Built a FinOps and observability app on GKE and a governed MCP server for AI-assisted BigQuery analytics, now being extended into cost governance.

#### Senior Data Platform Engineer · Permanent · Nov 2022 – Oct 2023 · Tokyo, Japan · On-site · 211 chars when pasted with blank lines (limit 2,000)

- Optimized BigQuery workloads using system tables and billing exports: partitioning, clustering, and gold-layer star-schema modeling (dim_/fact_ tables). Reduced query runtime by up to 90% and scan volume by 80%.

#### Senior Data & Infrastructure Engineer (Remote) · Full-time · Apr 2021 – Oct 2022 · Dhaka, Bangladesh · Remote

- Developed the initial data platform on GCP (BigQuery + Cloud Storage), establishing the foundation for company-wide analytics and ML.
- Partnered with R&D and analytics teams to support ML model development and BI dashboarding on trusted, well-modeled data.
- Audited and remediated data storage systems with the security team, strengthening data protection and access controls.

### Pathao Ltd · Dhaka, Bangladesh
*Two roles (Jun 2018 – May 2021). Bullets are split by period to avoid duplicates; the résumé shows them as one entry.*

#### Senior Data Engineer, Level 2 · Permanent · Jan 2020 – May 2021 · Dhaka, Bangladesh

- Designed and operated batch and near-real-time telemetry pipelines (trip lifecycle, GPS location streams, driver/rider actions) for a logistics network handling 100K+ daily trips across courier delivery, ride-sharing, and food delivery, spanning multiple cities across Bangladesh and Nepal.
- Implemented data pipelines integrating transaction data from 20+ sources plus streaming data at high volume (approximately 50 GB/day) and velocity (peaks of 10K events/sec) on Spark, Dataflow, GCS, and Airflow.
- Created the metrics framework computing 100+ operational and financial KPIs (driver earnings, leaderboards, fleet and delivery operations) with under-5-minute end-to-end latency.
- Established the analytics ecosystem on Dataproc, Dataflow, BigQuery, and Data Studio for analytics and business stakeholders.

#### Senior Data Engineer · Permanent · Jun 2018 – Dec 2019 · Dhaka, Bangladesh

- Spearheaded the company's data lake on Google Cloud Storage and 10 TB BigQuery data warehouse, halving data retrieval times and enabling stakeholders to analyze key metrics.
- Delivered a scheduled reporting framework in BigQuery generating 10+ financial and operational reports for business stakeholders.
- Designed and implemented dimensional models for the rides, food, and courier verticals, consolidating metrics into a unified dashboard.
- Built an automated pipeline monitoring framework with real-time alerting and a monitoring dashboard, giving stakeholders transparent visibility into data health.

### Augmedix Bangladesh Ltd. · Dhaka, Bangladesh
**Senior Data Engineer** · Jun 2015 – Mar 2018

- Core contributor to the design and build of a SQL Server 2016 data warehouse on AWS (S3-backed storage) supporting company-wide business reporting.
- Developed AWS data pipelines (S3, Lambda) consolidating data from third-party APIs, Google Sheets, and MySQL (100+ attributes), and a reporting suite producing 20+ operational reports.
- Delivered backend services and APIs serving millions of warehouse records to internal web applications, owning quality across the API and data layers.

### Nascenia Ltd · Dhaka, Bangladesh
**Software Engineer** · Jun 2013 – May 2015

- Launched a B2B agricultural marketplace platform with Ruby on Rails and MySQL.
- Developed a social media analytics and post-scheduling web application with Rails and PostgreSQL.

### Right Brain Solution Ltd · Dhaka, Bangladesh
**Software Engineer** · Nov 2011 – May 2013

- Co-authored a high-traffic automotive web portal for the Toronto Star.
- Created APIs for social media mobile apps and a multilingual B2C ski-rental e-commerce platform.

### Earlier roles
- **Assistant Programmer**, Nanosoft (2011): PHP/MySQL appointment scheduling.
- **Software Developer**, Sitebloom (2010–2011): CodeIgniter school-management system.

---

## Skills section (LinkedIn "Skills" — top 5 pinned first)

Pinned: Technical Leadership · Solution Architecture · Data Architecture · Data Engineering · Apache Spark

Then: Apache Iceberg · dbt · Data Modeling · Apache Airflow · BigQuery · Terraform · CI/CD · Kubernetes · Data Governance · Data Security · FinOps · Python · Scala · SQL · Backend Development · API Design · AWS

---

## Notes

- **Attribution rule (updated 2026-12-21):** LinkedIn caps each role description at 2,000 characters. The Staff role carries all 11 résumé bullets, in résumé order, lightly shortened to fit (1,998 chars incl. blank lines): the 6 later bullets trimmed (delivery, cost, architecture/framework, security, FinOps/MCP merged wording, dbt) and the tenant-data bullet shortened. Senior Data Platform Engineer keeps only the BigQuery optimization bullet, which the résumé no longer lists separately. About is 1,991 chars (LinkedIn limit 2,600).
- **Honesty guardrails kept:** no "Leader"/people-management claims; "sole architect" = depth in a 6-person data org; MCP verb is "Designed"; AWS beyond S3/Lambda is personal projects; no Azure, Power Platform, or SAP; Japanese stays beginner.
- **Pathao on LinkedIn (2026-09-09):** two roles (Senior Data Engineer Jun 2018–Dec 2019; Level 2 Jan 2020–May 2021, start date inferred from the earlier role's end, confirm). Lake/warehouse + reporting framework live under the earlier role; telemetry, 20+ sources, metrics framework, analytics ecosystem under Level 2. Removed unmeasurable 70% / 90% / 99.9% figures from the earlier role per the verified-metrics rule.
- **Interview-probe readiness:** "up to 90%" query improvement (median vs. best-case); GDPR erasure mechanics on Iceberg snapshots; "runbooks" — be ready to show an operational procedure, not just a README; "semantic layer" — dbt metrics/semantic layer specifics.
