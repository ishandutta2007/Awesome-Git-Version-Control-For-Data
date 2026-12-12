![Awesome Git Version Control For Data Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-bluvviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Git Version Control For Data

> **Top Git Version Control for Data, Dataset Lineage, DataOps & Reproducible ML Pipelines (Open-Source & SaaS)** 🌟 *Star this repo if you find it useful!* 🌟

A curated, SEO-friendly directory of **open-source data version control tools**, **Git-for-data frameworks**, **data lakehouse table formats**, **self-hosted DataOps platforms**, and **commercial SaaS solutions** that bring Git-style branching, commits, diffs, and reproducibility to datasets, notebooks, and analytics workflows.

## 📑 Contents
- [📊 Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#saas--hosted-platforms)
- [🛠️ Open-Source Frameworks & Libraries](#open-source-frameworks--libraries)
- [🏠 Open-Source Self-Hosted Platforms](#open-source-self-hosted-platforms)
- [🤝 Contributing](#contributing)
- [📈 Star History](#star-history)
- [☕ Support](#support)

---

## 📊 Sector Overview & Market Dynamics

The broader DataOps and MLOps ecosystem—which underpins data version control, lineage, and collaborative analytics—is estimated at **$6.4B–$7.6B** combined ($4.2B–$4.5B for DataOps and $2.2B–$3.1B for MLOps), with projections reaching **$17B–$18B** (DataOps) and **$40B–$89B** (MLOps) by the early 2030s. The sector is **highly fragmented** rather than winner-take-all: specialized open-source and best-of-breed startups thrive at the edge, while major cloud and lakehouse platforms (such as Microsoft/GitHub and Databricks) consolidate adjacent capabilities at the core.

## ☁️ SaaS / Hosted Platforms

*Commercial platforms offering Git-based or Git-integrated version control for data assets, notebooks, and analytics code.*

| Platform | Description | Pricing (Starting Paid Tier) | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **GitHub** | The ubiquitous Git hosting platform. Widely used as the version control backbone for data projects, including code, configuration, and (via extensions like DVC) pointers to large data assets. | $4/user/month (Team) | Free forever: unlimited public/private repos & collaborators, 2,000 Actions minutes/month, 500 MB Packages storage | Microsoft subsidiary (~$3T+ market cap); GitHub ARR: $2B+ (~$20B+ est. standalone value) |
| **Azure DevOps** | Microsoft’s suite of DevOps tools including Azure Repos (Git). Used for versioning data pipeline code and analytics assets in enterprise environments. | $6/user/month (Basic, after first 5 users) | Free forever: first 5 Basic users (+ unlimited Stakeholders), 1,800 Microsoft-hosted CI/CD minutes/month, 2 GiB Artifacts storage | Microsoft (~$3T+ market cap) |
| **Databricks Repos (Git folders)** | Visual Git client and API integrated into the Databricks workspace. Enables version control of notebooks and files using Git, supporting collaboration, CI/CD, and standard Git workflows directly within the data platform [citation:3][citation:13]. | Starts at ~$0.22–$0.30+/DBU-hour (Premium tier; plus cloud infrastructure) | 14-day free trial (~$400 promotional credits; user pays cloud infra); Free Edition (non-commercial, serverless only, 1 2X-Small SQL warehouse, max 5 concurrent job tasks) | $190B valuation (private); $7B+ revenue run-rate |
| **Bitbucket** | Atlassian’s Git repository hosting service, commonly integrated into data engineering and analytics stacks for source control. | ~$3.30–$3.65/user/month (Standard) | Free forever: up to 5 users/workspace, 1 GB repo storage, 50 Pipelines build minutes/month | Atlassian: ~$35B–$45B market cap; $6.57B revenue (FY2026) |
| **GitLab** | DevOps platform with built-in Git repository management. Positions itself for Data Science/DataOps use cases, emphasizing version control of models, test cases, and datasets alongside code [citation:4]. | $29/user/month (Premium, billed annually) | Free forever: max 5 users per private top-level group, 400 CI/CD compute minutes/month, 10 GiB storage/project | ~$8.9B–$9.0B market cap; ~$1.1B revenue (TTM) |
| **dbt Cloud** | Managed dbt platform that connects to Git repositories (GitHub, GitLab, Azure DevOps) for version controlling transformation code (SQL/Python). Provides IDE, scheduling, and CI integration for analytics engineering [citation:5]. | $100/user/month (Starter, up to 5 seats) | Free forever (Developer): 1 developer seat, 1 project, 3,000 successful model builds/month | $4.2B valuation (private); ~$100M+ ARR (est.) |
| **Hex** | Collaborative data workspace with native GitHub sync. Projects are exported as human-readable YAML files, versioned via Git, with in-app logic diff and pull request workflows for review before publishing [citation:6]. | $36/editor/month (Professional) | Free forever (Community): solo use, 5 published apps, 3 shared collections/components, 7-day version history, 5 AI credits/month | $1.2B valuation (private); ~$10M–$50M ARR (est.) |
| **Dagster Cloud** | Data orchestrator with Branch Deployments. Every push to a Git branch creates a preview environment, enabling CI-style testing of data pipeline changes before production deployment [citation:8]. | $10/month (Solo) + $0.04/credit & $0.01/min serverless compute | 30-day free trial on Dagster+; open-source Dagster core is free forever (self-hosted, Apache 2.0) | Elementl / Dagster Labs: ~$48M–$49M total funding (Series B, private) |
| **SQLMesh** | SQL/Python transformation framework with Git-like development environments. Tracks model versions via fingerprints, supports deployment plans showing affected models, and allows development environments to reuse unchanged physical tables [citation:9]. | Tobiko Cloud: Platform fee + consumption (custom enterprise quote; unlimited seats/projects) | No free cloud tier; open-source SQLMesh is free forever (self-hosted, Apache 2.0) | Tobiko Data: $21.8M total funding; acquired by Fivetran (Sept 2025, terms undisclosed) |
| **Deepnote** | Cloud notebook platform with Git sync. Connects projects to Git repositories, enables local editing and push-back, and uses a human-readable `.deepnote` format for reviewable notebook diffs [citation:7]. | $39/editor/month (Team, billed annually; $49 monthly) | Free forever: up to 3 editors (unlimited viewers), 5 projects, basic machines (2 vCPU, 5 GB RAM), 7-day history, ~10 AI completions/month | $23.8M total funding (Series A, private); ~$4.3M ARR (est.) |

---

## 🛠️ Open-Source Frameworks & Libraries

*Open-source tools that provide Git-style versioning, branching, lineage, and reproducibility for datasets, tables, and data pipelines (sorted by GitHub_Stars descending).*

- **Dolt** [![GitHub_Stars](https://img.shields.io/github/stars/dolthub/dolt?style=social&color=white)](https://github.com/dolthub/dolt/stargazers) – A SQL database (MySQL-compatible) that you can fork, clone, branch, merge, push, and pull just like a Git repository. Every cell in a table is versioned with Git-like commit history.  
  `https://github.com/dolthub/dolt`

- **DVC (Data Version Control)** [![GitHub_Stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers) – The most widely adopted open-source tool for data and ML project versioning. Uses Git to version lightweight metafiles while storing large data assets in external storage (local, S3, GCS, Azure, etc.). Supports ML pipeline automation and experiment management [citation:2].  
  `https://github.com/iterative/dvc`

- **Git LFS (Large File Storage)** [![GitHub_Stars](https://img.shields.io/github/stars/git-lfs/git-lfs?style=social&color=white)](https://github.com/git-lfs/git-lfs/stargazers) – An open-source Git extension that replaces large files (datasets, audio, video, model weights) with lightweight text pointers inside Git while storing the file contents on a remote server.  
  `https://github.com/git-lfs/git-lfs`

- **Apache Iceberg** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers) – High-performance open table format for huge analytic datasets that brings time-travel, snapshot isolation, schema evolution, and branching/tagging semantics to data lakes.  
  `https://github.com/apache/iceberg`

- **Delta Lake** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers) – Open-source storage framework that brings ACID transactions, scalable metadata handling, and time-travel versioning to data lakes and lakehouses.  
  `https://github.com/delta-io/delta`

- **Pachyderm** [![GitHub_Stars](https://img.shields.io/github/stars/pachyderm/pachyderm?style=social&color=white)](https://github.com/pachyderm/pachyderm/stargazers) – Data versioning and reproducible data pipeline platform built on Kubernetes, offering Git-like commits, branches, and provenance for petabyte-scale datasets.  
  `https://github.com/pachyderm/pachyderm`

- **lakeFS** [![GitHub_Stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers) – Open-source data version control for data lakes (S3, GCS, Azure Blob) providing zero-copy branching, atomic commits, merges, and rollbacks with a Git-like CLI and API.  
  `https://github.com/treeverse/lakeFS`

- **Project Nessie** [![GitHub_Stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white)](https://github.com/projectnessie/nessie/stargazers) – A transactional catalog for data lakes that enables Git-like branching, tagging, and multi-table atomic commits for Apache Iceberg tables.  
  `https://github.com/projectnessie/nessie`

- **Oxen** [![GitHub_Stars](https://img.shields.io/github/stars/Oxen-AI/Oxen?style=social&color=white)](https://github.com/Oxen-AI/Oxen/stargazers) – Fast, Rust-based open-source data version control tool built for large structured and unstructured ML datasets (images, video, audio, parquet, JSON).  
  `https://github.com/Oxen-AI/Oxen`

- **kamu** [![GitHub_Stars](https://img.shields.io/github/stars/kamu-data/kamu-cli?style=social&color=white)](https://github.com/kamu-data/kamu-cli/stargazers) – A local-first data lakehouse and "Git for data" based on the Open Data Fabric protocol. Provides tamper-proof ledger semantics, cryptographic integrity, stable references, and full history preservation for structured data. Can run on a laptop or scale to a cluster [citation:10].  
  `https://github.com/kamu-data/kamu-cli`

- **dv-platform** – A "Git for Datasets" platform for AI datasets, labeled data, and large files. Provides `add`/`commit`/`push`/`pull`/`clone`/`checkout`/`log`/`tag`/`diff`/`rollback` commands. Content-addressed storage (sha256), immutable commits, and a self-hosted server with Web UI [citation:1].  
  `https://pypi.org/project/dv-platform/`

- **DSVX** – A Git-style CLI for versioning, comparing, and training on ML datasets. Supports `init`/`add`/`commit`/`list`/`show`/`compare`/`lineage`/`rollback`, with built-in preprocessing config and simple classifier training for dataset comparison [citation:11].  
  `https://pypi.org/project/dsvx/`

---

## 🏠 Open-Source Self-Hosted Platforms

*Platforms designed for self-hosting that include data versioning capabilities as part of a broader data management or DataOps workflow.*

- **DVC + Git (self-hosted)** – DVC is designed to work with any Git server (self-hosted GitLab, Gitea, etc.) and any storage backend (MinIO, local filesystem, S3-compatible). This combination forms a fully self-hosted data version control stack with no vendor dependency [citation:2].

- **kamu-node** – The server component of kamu, enabling self-hosted data collaboration and sharing. Supports conventional (S3, GCS, Azure) and decentralized (IPFS) storage backends for ODF datasets [citation:10].

---

## 🤝 Contributing

Contributions are welcome! If you know of an open-source data versioning tool, dataset lineage system, or self-hosted platform that should be included, please open a pull request.

**Guidelines:**
- Open-source tools are prioritized.
- Include a brief description and the repository or package link.
- Ensure the tool is actively maintained or has meaningful working code.
- Distinguish between code versioning (Git) and data versioning (specialized tools).

---

## 📈 Star History
[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Git-Version-Control-For-Data&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Git-Version-Control-For-Data&type=date&legend=top-left)

---

## ☕ Support

Thank you for checking out **Awesome Git Version Control For Data**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your data engineering and MLOps community

You can also support my open-source work by buying me a coffee via my [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007) ☕💖

---

🌟 **Star this repo if you find it useful!** 🌟

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Git-Version-Control-For-Data&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Git-Version-Control-For-Data_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Git-Version-Control-For-Data_growth.svg">
  </picture>
</a>
