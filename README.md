# Awesome-Cloud-Database-Backup-Recovery

# Top Cloud Database Backup & Recovery Tools Ecosystem


<div align="center">

<img src="assets/banner.svg" alt="Awesome Cloud Database Backup &amp; Recovery Banner" width="100%" />

<br/><br/>

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Database-Backup-Recovery?style=social)](https://github.com/ishandutta2007/Awesome-Cloud-Database-Backup-Recovery/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Database-Backup-Recovery?style=social)](https://github.com/ishandutta2007/Awesome-Cloud-Database-Backup-Recovery/network/members)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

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

> The global Data Backup, Recovery, and Cyber Resilience market exceeds **$16.5 billion+** in 2026 and is projected to surpass **$34 billion by 2033** (**11%+ CAGR**), fueled by cloud-native database proliferation, DORA/SEC cyber-resilience mandates, and ransomware air-gapping. The sector is **moderately concentrated** at the enterprise tier—where hyperscalers and cyber-resilience leaders (**AWS Backup**, **Veeam**, **Rubrik**, **Cohesity**, **Commvault/Clumio**, **Druva**, **MongoDB Atlas**) capture the majority of regulated multi-cloud spend—while remaining **fragmented** across specialized open-source database backup engines (**pgBackRest**, **WAL-G**, **Velero**, **Restic**, **Percona XtraBackup**, **Kopia**).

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


---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

| Project | GitHub_Stars | Primary Focus & Architecture | Supported Databases & Targets | License |
|:---|:---|:---|:---|:---|
| **[restic/restic](https://github.com/restic/restic)** | [![GitHub_Stars](https://img.shields.io/github/stars/restic/restic?style=social&color=white)](https://github.com/restic/restic/stargazers) | 🔐 Fast, secure, deduplicated, and encrypted backup program written in Go with content-addressable snapshots. | PostgreSQL/MySQL dumps, filesystems, S3, Backblaze B2, GCS, Azure Blob, SFTP | BSD-2-Clause |
| **[duplicati/duplicati](https://github.com/duplicati/duplicati)** | [![GitHub_Stars](https://img.shields.io/github/stars/duplicati/duplicati?style=social&color=white)](https://github.com/duplicati/duplicati/stargazers) | 📦 Encrypted, incremental backup client with a built-in web UI, scheduler, and AES-256/GPG encryption. | Database dumps, local files, S3, Backblaze B2, GCS, Azure, WebDAV | LGPL-2.1 |
| **[kopia/kopia](https://github.com/kopia/kopia)** | [![GitHub_Stars](https://img.shields.io/github/stars/kopia/kopia?style=social&color=white)](https://github.com/kopia/kopia/stargazers) | ⚡ Cross-platform CLI & GUI backup tool with fast content-addressable deduplication, compression, and end-to-end encryption. | Database snapshots, S3, Backblaze B2, GCS, Azure Blob, Rclone | Apache-2.0 |
| **[borgbackup/borg](https://github.com/borgbackup/borg)** | [![GitHub_Stars](https://img.shields.io/github/stars/borgbackup/borg?style=social&color=white)](https://github.com/borgbackup/borg/stargazers) | 🧊 Deduplicating archiver with authenticated encryption (AES/BLAKE2) and FUSE-mountable backup snapshots. | Database dumps, POSIX filesystems, SSH/SFTP remote repositories | BSD-3-Clause |
| **[vmware-tanzu/velero](https://github.com/vmware-tanzu/velero)** | [![GitHub_Stars](https://img.shields.io/github/stars/vmware-tanzu/velero?style=social&color=white)](https://github.com/vmware-tanzu/velero/stargazers) | ☸️ Standard Kubernetes backup, disaster recovery, and cluster migration tool for stateful workloads and PersistentVolumes. | Kubernetes StatefulSets, CSI Snapshots, AWS EBS/S3, GCP PD/GCS, Azure Disks | Apache-2.0 |
| **[cloudnative-pg/cloudnative-pg](https://github.com/cloudnative-pg/cloudnative-pg)** | [![GitHub_Stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers) | 🐘 Kubernetes operator for PostgreSQL with native continuous WAL archiving, PITR, and S3-compatible object store backups. | PostgreSQL on Kubernetes, AWS S3, GCS, Azure Blob, MinIO | Apache-2.0 |
| **[pgbackrest/pgbackrest](https://github.com/pgbackrest/pgbackrest)** | [![GitHub_Stars](https://img.shields.io/github/stars/pgbackrest/pgbackrest?style=social&color=white)](https://github.com/pgbackrest/pgbackrest/stargazers) | 🚀 Reliable, parallelized PostgreSQL backup and restore engine with page-level checksums, delta restore, and async WAL archiving. | PostgreSQL, S3, GCS, Azure Blob, SFTP, local/NFS | MIT |
| **[wal-g/wal-g](https://github.com/wal-g/wal-g)** | [![GitHub_Stars](https://img.shields.io/github/stars/wal-g/wal-g?style=social&color=white)](https://github.com/wal-g/wal-g/stargazers) | 🌊 High-throughput archival and restoration tool using LZ4/Zstd compression and parallel S3/GCS/Azure streaming. | PostgreSQL, MySQL, MariaDB, MongoDB, Redis, SQL Server, Greenplum | Apache-2.0 |
| **[EnterpriseDB/barman](https://github.com/EnterpriseDB/barman)** | [![GitHub_Stars](https://img.shields.io/github/stars/EnterpriseDB/barman?style=social&color=white)](https://github.com/EnterpriseDB/barman/stargazers) | 🍸 Backup and Recovery Manager for PostgreSQL supporting remote WAL streaming, PITR, and cloud object storage. | PostgreSQL, AWS S3, GCS, Azure Blob | GPL-3.0 |
| **[percona/percona-xtrabackup](https://github.com/percona/percona-xtrabackup)** | [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-xtrabackup?style=social&color=white)](https://github.com/percona/percona-xtrabackup/stargazers) | 🔥 Non-blocking, hot physical backup utility for MySQL, Percona Server, and MariaDB with incremental backup support. | MySQL, Percona Server, MariaDB, S3 (via xbcloud) | GPL-2.0 |
| **[backube/volsync](https://github.com/backube/volsync)** | [![GitHub_Stars](https://img.shields.io/github/stars/backube/volsync?style=social&color=white)](https://github.com/backube/volsync/stargazers) | 🔄 Asynchronous data replication and backup operator for Kubernetes PersistentVolumes using Restic, Kopia, or Rclone. | Kubernetes PVCs, S3, Backblaze B2, GCS, NFS | Apache-2.0 |
| **[percona/percona-backup-mongodb](https://github.com/percona/percona-backup-mongodb)** | [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-backup-mongodb?style=social&color=white)](https://github.com/percona/percona-backup-mongodb/stargazers) | 🍃 Distributed, cluster-consistent backup and Point-in-Time Recovery (PITR) tool for MongoDB replica sets and sharded clusters. | MongoDB, Percona Server for MongoDB, S3, Azure Blob, GCS | Apache-2.0 |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Database-Backup-Recovery&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Database-Backup-Recovery&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Database Backup & Recovery**! 🙏 If you find this curated directory helpful for architecting resilient cloud database backup and disaster recovery pipelines, please consider:

- ⭐ **Starring** the repository to help others discover it
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your infrastructure, SRE, and DevOps teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and maintenance

---

## 🤝 How to Contribute

Contributions are welcome! Please feel free to submit a Pull Request to add new SaaS backup platforms, open-source PITR/WAL tools, or updated pricing/star metrics.

---

## ⚖️ Disclaimer

Pricing, market valuations, and free tier limits are compiled from publicly available vendor documentation and cloud marketplace listings and are subject to change. Always verify current terms directly with the respective provider.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Cloud-Database-Backup-Recovery&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Cloud-Database-Backup-Recovery_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Cloud-Database-Backup-Recovery_growth.svg">
  </picture>
</a>
