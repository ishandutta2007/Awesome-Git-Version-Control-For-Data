# Awesome-Git-Version-Control-For-Data

# Awesome-Git-Version-Control-For-Data
> Top Git Version Control For Data (Opensource) 🌟 Star if you like it! 🌟

A curated list of commercial platforms that bring Git-style version control to data, notebooks, and analytics workflows, alongside the open-source tools that provide self-hosted alternatives. The primary focus is on **open-source** software for data versioning, dataset lineage, and reproducible data pipelines.

## Contents
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Open-Source Frameworks & Libraries](#open-source-frameworks--libraries)
- [Open-Source Self-Hosted Platforms](#open-source-self-hosted-platforms)
- [Contributing](#contributing)

---

## SaaS / Hosted Platforms

*Commercial platforms offering Git-based or Git-integrated version control for data assets, notebooks, and analytics code.*

- **Databricks Repos (Git folders)** – Visual Git client and API integrated into the Databricks workspace. Enables version control of notebooks and files using Git, supporting collaboration, CI/CD, and standard Git workflows directly within the data platform [citation:3][citation:13].
- **GitHub** – The ubiquitous Git hosting platform. Widely used as the version control backbone for data projects, including code, configuration, and (via extensions like DVC) pointers to large data assets.
- **GitLab** – DevOps platform with built-in Git repository management. Positions itself for Data Science/DataOps use cases, emphasizing version control of models, test cases, and datasets alongside code [citation:4].
- **Bitbucket** – Atlassian’s Git repository hosting service, commonly integrated into data engineering and analytics stacks for source control.
- **Azure DevOps** – Microsoft’s suite of DevOps tools including Azure Repos (Git). Used for versioning data pipeline code and analytics assets in enterprise environments.
- **dbt Cloud** – Managed dbt platform that connects to Git repositories (GitHub, GitLab, Azure DevOps) for version controlling transformation code (SQL/Python). Provides IDE, scheduling, and CI integration for analytics engineering [citation:5].
- **Hex** – Collaborative data workspace with native GitHub sync. Projects are exported as human-readable YAML files, versioned via Git, with in-app logic diff and pull request workflows for review before publishing [citation:6].
- **Deepnote** – Cloud notebook platform with Git sync. Connects projects to Git repositories, enables local editing and push-back, and uses a human-readable `.deepnote` format for reviewable notebook diffs [citation:7].
- **Dagster Cloud** – Data orchestrator with Branch Deployments. Every push to a Git branch creates a preview environment, enabling CI-style testing of data pipeline changes before production deployment [citation:8].
- **SQLMesh** – SQL/Python transformation framework with Git-like development environments. Tracks model versions via fingerprints, supports deployment plans showing affected models, and allows development environments to reuse unchanged physical tables [citation:9].

---

## Open-Source Frameworks & Libraries

*Open-source tools that provide Git-style versioning, lineage, and reproducibility for datasets and data pipelines.*

- **DVC (Data Version Control)** – The most widely adopted open-source tool for data and ML project versioning. Uses Git to version lightweight metafiles while storing large data assets in external storage (local, S3, GCS, Azure, etc.). Supports ML pipeline automation and experiment management [citation:2].  
  `https://github.com/iterative/dvc`

- **kamu** – A local-first data lakehouse and "Git for data" based on the Open Data Fabric protocol. Provides tamper-proof ledger semantics, cryptographic integrity, stable references, and full history preservation for structured data. Can run on a laptop or scale to a cluster [citation:10].  
  `https://github.com/kamu-data/kamu-cli`

- **dv-platform** – A "Git for Datasets" platform for AI datasets, labeled data, and large files. Provides `add`/`commit`/`push`/`pull`/`clone`/`checkout`/`log`/`tag`/`diff`/`rollback` commands. Content-addressed storage (sha256), immutable commits, and a self-hosted server with Web UI [citation:1].  
  `https://pypi.org/project/dv-platform/`

- **DSVX** – A Git-style CLI for versioning, comparing, and training on ML datasets. Supports `init`/`add`/`commit`/`list`/`show`/`compare`/`lineage`/`rollback`, with built-in preprocessing config and simple classifier training for dataset comparison [citation:11].  
  `https://pypi.org/project/dsvx/`

---

## Open-Source Self-Hosted Platforms

*Platforms designed for self-hosting that include data versioning capabilities as part of a broader data management or DataOps workflow.*

- **DVC + Git (self-hosted)** – DVC is designed to work with any Git server (self-hosted GitLab, Gitea, etc.) and any storage backend (MinIO, local filesystem, S3-compatible). This combination forms a fully self-hosted data version control stack with no vendor dependency [citation:2].

- **kamu-node** – The server component of kamu, enabling self-hosted data collaboration and sharing. Supports conventional (S3, GCS, Azure) and decentralized (IPFS) storage backends for ODF datasets [citation:10].

---

## Contributing

Contributions are welcome! If you know of an open-source data versioning tool, dataset lineage system, or self-hosted platform that should be included, please open a pull request.

**Guidelines:**
- Open-source tools are prioritized.
- Include a brief description and the repository or package link.
- Ensure the tool is actively maintained or has meaningful working code.
- Distinguish between code versioning (Git) and data versioning (specialized tools).

---

🌟 **Star this repo if you find it useful!** 🌟
