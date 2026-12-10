# Awesome-Cloud-Database-Backup-Recovery

# Top Cloud Database Backup & Recovery Tools Ecosystem


<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub Forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Cloud Database Backup & Recovery

> 🌟 A curated directory of leading Cloud Database Backup & Disaster Recovery platforms, immutable air-gapped cyber-resilience vaults, and open-source WAL archiving, Point-in-Time Recovery (PITR), Kubernetes backup, and deduplicated snapshot repositories.

---

## 📌 Overview

As production workloads span managed cloud databases (RDS, Aurora, Cloud SQL, Cosmos DB, MongoDB Atlas), Kubernetes stateful sets, and self-hosted PostgreSQL/MySQL/Redis/ClickHouse clusters, protecting against accidental drops, schema corruption, and ransomware requires automated **Point-in-Time Recovery (PITR)** and **immutable off-site backups**. Modern **Cloud Database Backup & Recovery** combines continuous write-ahead log (WAL/oplog/binlog) streaming, S3 Object Lock air-gapped vaults, and sub-minute instant clone recovery.

This repository tracks the modern cloud database backup and recovery landscape across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Enterprise cloud backup & cyber-resilience platforms, DBaaS continuous backup suites, and immutable object storage vaults (e.g., AWS Backup, MongoDB Atlas Cloud Backup, Veeam, Rubrik, Cohesity, Commvault / Clumio, Druva, HYCU, Backblaze B2).
- 🛠️ **Open-Source GitHub Projects**: Database-native PITR & WAL archiving engines (`pgBackRest`, `WAL-G`, `Barman`, `Percona XtraBackup`, `Percona Backup for MongoDB`), Kubernetes disaster recovery operators (`Velero`, `Kasten/VolSync`, `CloudNativePG`), and deduplicated encrypted backup tools (`Restic`, `BorgBackup`, `Kopia`, `Duplicati`).

---

## 📑 Table of Contents

- [💡 Core Cloud Database Backup & Recovery Concepts](#-core-cloud-database-backup--recovery-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud Database Backup & Recovery Concepts

| Concept / Mechanism | Full Form / Standard | Primary Focus |
|:---|:---|:---|
| **PITR & Continuous Log Archiving** | Point-in-Time Recovery (`WAL`, `binlog`, `oplog` Streaming) | ⏱️ Replaying transaction logs over base snapshots to restore a database to an exact second before corruption or accidental `DROP`. |
| **RPO / RTO & Instant Clone Recovery** | Recovery Point Objective & Recovery Time Objective | ⚡ Minimizing data loss (near-zero RPO) and downtime (sub-minute RTO) via incremental block backups and copy-on-write snapshot mounts. |
| **3-2-1-1-0 & Immutable Air-Gap Vaults** | S3 Object Lock (`WORM`) + Cross-Region/Cross-Account Isolation | 🛡️ Preventing ransomware or compromised root credentials from deleting or encrypting database backups via Write-Once-Read-Many locks. |

---

## 📊 Sector Overview & Market Dynamics

> The global Data Backup, Recovery, and Cyber Resilience market exceeds **$16.5 billion+** in 2026 and is projected to surpass **$34 billion by 2033** (**11%+ CAGR**), fueled by cloud-native database proliferation, DORA/SEC cyber-resilience mandates, and ransomware air-gapping. Hyperscale and enterprise platforms (**AWS Backup**, **Veeam**, **Rubrik**, **Cohesity**, **Commvault/Clumio**, **Druva**, **MongoDB Atlas**) dominate regulated multi-cloud estates, while open-source database backup engines (**pgBackRest**, **WAL-G**, **Velero**, **Restic**, **Percona XtraBackup**, **Kopia**) power high-throughput, vendor-neutral PITR pipelines.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Database Backup, Cyber Resilience, and Immutable Storage platforms. Platforms are **sorted by size (market cap/valuation/scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Supported Databases & Clouds | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[AWS Backup](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Centralized, policy-driven backup and cross-region/cross-account vaulting service native to Amazon Web Services. | RDS, Aurora, DynamoDB, DocumentDB, Neptune, Redshift, Timestream, EBS/EFS | **Usage-based** (Starts at **$0.05/GB-month** warm backup storage + restore & cross-region transfer fees) | **Permanent Free Tier**: Included within AWS Free Tier quotas for DynamoDB/EFS/EBS snapshots |
| **[MongoDB Atlas Cloud Backup](https://mongodb.com)** | **~$20B+ Public Market Cap** (NASDAQ: MDB) | 🍃 Fully managed continuous cloud backup with granular Point-in-Time Recovery (PITR) and queryable snapshots for MongoDB clusters. | MongoDB Atlas Dedicated & Flex clusters across AWS, Google Cloud, and Azure | **Usage-based** (Starts around **~$0.14–$0.20/GB-month** for continuous cloud backup snapshots + oplog) | **Permanent Free Tier**: Daily basic snapshots included on free M0/Flex tiers; PITR on M10+ clusters |
| **[Veeam Data Platform / Vault](https://veeam.com)** | **$15B+ Valuation** (Insight Partners backed; 550,000+ customers) | 🟢 Market-leading enterprise data resilience platform (**Veeam Backup** & **Kasten K10** for Kubernetes) with immutable cloud vaults. | AWS RDS, Azure SQL/Cosmos DB, PostgreSQL, MySQL, Oracle, SQL Server, MongoDB, K8s | **Per-workload / TB** (Veeam Data Cloud Vault from **~$14–$18/TB/mo**; workload bundles quoted) | **Permanent Free Tier**: **Veeam Community Edition** (up to 10 workloads) & **Kasten K10 Free** (up to 5 nodes) |
| **[Rubrik Security Cloud](https://rubrik.com)** | **~$9B–$12B+ Public Market Cap** (NYSE: RBRK) | 🛡️ Zero-Trust Data Security platform offering immutable air-gapped backups, sensitive data discovery, and rapid database recovery. | AWS RDS/DynamoDB, Azure SQL, Oracle, SQL Server, SAP HANA, PostgreSQL, MongoDB | Starts around **~$130/BETB/month** (Foundation Edition; Business ~$163/BETB/mo, Enterprise ~$228/BETB/mo) | **No permanent free tier**; tailored cyber-resilience assessment & enterprise sandbox demo (no public self-serve trial) |
| **[Cohesity](https://cohesity.com)** | **~$7B+ Valuation** (Combined with Veritas enterprise data protection) | 🔷 AI-powered enterprise data security and management platform uniting cloud database backup, cyber-vaulting, and instant mass restore. | AWS RDS/Aurora, Azure SQL, Oracle, SQL Server, SAP HANA, PostgreSQL, MongoDB, Cassandra | Starts at **$29,100/year** for 10 BETB (**~$242.50/BETB/month** on AWS Marketplace DPaaS) | **No permanent free tier**; **30-day free trial** of Cohesity DataProtect as a Service |
| **[Commvault Cloud & Clumio](https://commvault.com)** | **~$6B–$7B+ Public Market Cap** (NASDAQ: CVLT; acquired Clumio) | 🔴 Enterprise cyber-resilience suite combined with **Clumio**'s serverless, air-gapped cloud backup for AWS databases and S3 data lakes. | AWS RDS/DynamoDB/S3, Azure SQL/Cosmos DB, GCP Cloud SQL, Oracle, SAP HANA, PostgreSQL | Starts at **$58.50/TB/month** (File & Object) / **$90/TB/month** (Database Backup) | **No permanent free tier**; **30-day free trial** on Commvault Cloud & Clumio AWS Backup |
| **[Druva](https://druva.com)** | **$2B+ Valuation** ($475M+ raised, private unicorn) | ☁️ 100% SaaS cloud data protection platform featuring air-gapped immutability, automated ransomware recovery, and zero hardware footprint. | AWS RDS/DynamoDB/Redshift, Azure SQL, Oracle, SQL Server, PostgreSQL, MySQL, MongoDB | Starts around **~$170–$300+/TB/month** (credit-based per post-dedupe TB stored) | **No permanent free tier**; **30-day free trial** with full SaaS backup & cyber-recovery features |
| **[Backblaze B2 Cloud Storage](https://backblaze.com)** | **~$350M–$500M+ Public Market Cap** (NASDAQ: BLZE) | 🔥 High-throughput, S3-compatible immutable cloud object storage (Object Lock) powering open-source database backups at 1/5th AWS S3 cost. | Universal S3 API target for `pgBackRest`, `WAL-G`, `Restic`, `Velero`, `Kopia`, `Barman` | **$6/TB/month** ($0.006/GB/mo flat storage + free egress up to 3x monthly stored data) | **Permanent Free Tier**: **10 GB** of S3-compatible cloud storage free forever with zero time limit |
