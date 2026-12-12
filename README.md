![Awesome Security & Compliance Audit Trail](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Security-Compliance-Audit-Trail

## 🔐 Top Security & Compliance Audit Trail Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on Immutable Audit Logging, Cryptographic Tamper-Evident Ledgers, Kubernetes & Linux Audit Telemetry, Continuous Compliance Evidence & Log Forensics*  

**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Security & Compliance Audit Trails**. These systems capture, sign, retain, and query tamper-evident records of user logins, API mutations, privilege escalations, infrastructure changes, and data access—satisfying SOC 2, ISO 27001, HIPAA, PCI-DSS, GDPR, and forensic audit requirements.

**Examples** include Dynatrace Audit Trail, Vanta, Drata, Splunk, Datadog Audit Trail, Sumo Logic, Panther, CrowdStrike Falcon LogScale, Okta System Log, and AWS CloudTrail (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for cryptographic immutable audit databases, application-level audit trail SDKs, Linux/Kubernetes kernel & API audit collectors, continuous compliance evidence platforms, and high-retention log analytics engines — ideal for security engineers, compliance architects, DevSecOps teams, and backend developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global security log management and audit trail software market is estimated at **$3.9B–$4.8B** (growing ~10–11% CAGR toward $10B), while the adjacent compliance automation and CaaS sector commands **$7B–$12B** globally. The market is **hybrid**: **concentrated** at the enterprise SIEM/observability core (led by cloud hyperscalers, Splunk/Cisco, Datadog, and CrowdStrike) and **highly fragmented** at the compliance automation and audit-trail edges, where specialized GRC and evidence-collection platforms compete across diverse regulatory frameworks.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS CloudTrail](https://amazon.com)** | Foundational AWS governance and audit service logging every API call and management event across AWS accounts with SHA-256 log file integrity validation. | $0.10 per 100,000 data events; $2.00 per 100,000 additional management events | Free-forever: 90-day Event History & 1st copy of management events to S3; CloudTrail Lake 30-day trial (up to 5 GB) | ~$2.2T+ Market Cap ($184B+ AWS ARR) |
| **[CrowdStrike Falcon LogScale](https://crowdstrike.com)** | High-throughput, index-free log management platform engineered for sub-second forensic search across petabytes of security and compliance audit events. | ~$5.95 per GB (~$0.00595/MB PAYG); ~$2,000–$2,700 per GB/day/yr | 15-day free trial; free tier of 10 GB/day third-party log ingestion (7-day retention) for Falcon Insight XDR customers | ~$240B–$275B Market Cap ($5.75B TTM Revenue) |
| **[Datadog Audit Trail](https://datadoghq.com)** | Centralized governance capability recording user actions, API calls, dashboard edits, and security configuration changes across Datadog organizations. | $0.10 per ingested GB; $1.06–$2.50 per 1M indexed events | 14-day full platform free trial (free-forever tier covers 5 hosts / 1-day metrics, excludes Audit Trail) | ~$57B–$66B Market Cap ($4.28B TTM Revenue) |
| **[Okta System Log](https://okta.com)** | Comprehensive identity audit trail capturing every authentication event, MFA challenge, SSO assertion, policy update, and admin privilege change in real time. | $6 per user/month (Starter, billed annually; ~$1,500/yr minimum) | 30-day free trial (full SSO & Universal Directory testing, no permanent free tier) | ~$34B–$36B Market Cap ($2.8B–$2.9B Revenue) |
| **[Splunk Enterprise & Splunk Cloud](https://splunk.com)** | Industry-standard log management and audit analytics platform delivering immutable WORM-compliant log retention, cryptographic integrity checks, and forensic search. | ~$1,800–$2,500 per GB/day/yr (ingest list price) | 14-day Cloud free trial capped at 5 GB/day (no export); self-hosted Enterprise free tier capped at 500 MB/day | $28B Acquisition Valuation ($3.65B+ Revenue) |
| **[Dynatrace Audit Trail (Grail)](https://dynatrace.com)** | Built-in immutable audit logging powered by Dynatrace Grail tracking user logins, configuration changes, RBAC updates, and DQL queries for enterprise compliance. | $7/host/mo (Foundation); $29/host/mo (Infra); $0.20/GiB Grail log ingestion | 15-day full platform free trial (allotted hosts/environments, no permanent free tier) | ~$17B–$18.5B Market Cap ($2.18B TTM Revenue) |
| **[Vanta](https://vanta.com)** | Automated trust and compliance platform continuously collecting audit trails, access logs, and control evidence across cloud providers, IdPs, and Git repositories for SOC 2 and ISO 27001. | ~$7,500–$14,000/yr (Essentials tier, 1–20 employees, 1 framework) | Sales-guided demo / temporary sales-managed evaluation only (no self-serve free trial or free tier) | ~$4.15B Valuation ($400M+ ARR) |
| **[Drata](https://drata.com)** | Continuous compliance automation platform maintaining real-time audit trails of system changes, employee access reviews, and security control tests. | ~$7,500–$10,000/yr (Foundation tier, up to 50 employees, 1 framework) | Sales-guided demo only (no self-serve free trial or free tier) | $2B Valuation ($100M+ ARR) |
| **[Sumo Logic](https://sumologic.com)** | Cloud-native log analytics and compliance platform providing PCI-DSS/HIPAA/SOC 2 audit trail reporting, tamper-evident log archiving, and anomaly alerting. | ~$0.15 per credit (credit-based consumption) | 30-day full trial (up to 20 users); restricted free tier (~20 daily credits, 7-day retention, up to 3 users) | $1.7B Acquisition Valuation ($242M LTM Revenue) |
| **[Panther](https://panther.com)** | Cloud-scale security logging and Detection-as-Code platform storing structured CloudTrail, Okta, and SaaS audit logs in queryable data lakes. | $50,000/yr per 1 TB/month ingestion (~$50/GB/mo equivalent) | Sales-coordinated PoC / demo only (no self-serve free trial or free tier) | $1.4B Valuation (~$56.6M ARR) |



## 🛠️ Open-Source GitHub Projects

- **[MinIO (`minio/minio`)](https://github.com/minio/minio)** [![Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  S3-compatible object storage supporting SEC 17a-4(f) compliant immutable WORM (Object Lock) retention buckets for archived audit logs.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Ultra-fast columnar SQL database for forensic queries across billions of historical audit events and CloudTrail/VPC flow logs.

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Enterprise open-source Identity Provider featuring built-in admin/login event audit logs and identity histories (Okta System Log equivalent).

- **[SigNoz (`SigNoz/signoz`)](https://github.com/SigNoz/signoz)** [![Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source OpenTelemetry-native observability platform with high-performance log management and audit event querying backed by ClickHouse.

- **[Grafana Loki (`grafana/loki`)](https://github.com/grafana/loki)** [![Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, label-indexed open-source log aggregation system ideal for retaining immutable Kubernetes, application, and cloud audit trails in object storage.

- **[osquery (`osquery/osquery`)](https://github.com/osquery/osquery)** [![Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered operating system instrumentation agent enabling continuous querying and logging of user logins, sudo events, process trees, and configuration state.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com/openobserve/openobserve)** [![Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  High-performance, Rust-based open-source log and observability platform storing massive audit log volumes cost-effectively on S3-compatible object storage.

- **[Vector (`vectordotdev/vector`)](https://github.com/vectordotdev/vector)** [![Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  Ultra-fast open-source observability pipeline written in Rust for collecting, redacting PII, signing/formatting, and routing audit logs to dual archival and SIEM sinks.

- **[Teleport (`gravitational/teleport`)](https://github.com/gravitational/teleport)** [![Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source zero-trust infrastructure access platform featuring full SSH/Kubernetes/database session recording and structured JSON audit logs.

- **[VictoriaMetrics / VictoriaLogs (`VictoriaMetrics/VictoriaMetrics`)](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  High-efficiency open-source monitoring and log storage ecosystem capable of ingesting and querying high-cardinality audit and telemetry streams.

- **[Wazuh (`wazuh/wazuh`)](https://github.com/wazuh/wazuh)** [![Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM platform featuring File Integrity Monitoring (FIM), auditd log collection, and pre-built PCI-DSS, GDPR, HIPAA, and SOC 2 compliance dashboards.

- **[ZITADEL (`zitadel/zitadel`)](https://github.com/zitadel/zitadel)** [![Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Cloud-native, event-sourced open-source identity management platform with an immutable, built-in audit trail of every identity and permission change.

- **[Prowler (`prowler-cloud/prowler`)](https://github.com/prowler-cloud/prowler)** [![Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Leading open-source multi-cloud security posture scanner auditing AWS CloudTrail configurations, KMS encryption, and compliance controls across AWS, Azure, and GCP.

- **[Bytebase (`bytebase/bytebase`)](https://github.com/bytebase/bytebase)** [![Stars](https://img.shields.io/github/stars/bytebase/bytebase?style=social&color=white)](https://github.com/bytebase/bytebase/stargazers)  
  Open-source database DevSecOps platform maintaining complete, searchable audit trails of every schema migration, SQL query execution, and data export across teams.

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com/opensearch-project/OpenSearch)** [![Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Scalable open-source search and analytics suite with built-in security audit logging and long-term index snapshots.

- **[Auditbeat (`elastic/beats`)](https://github.com/elastic/beats)** [![Stars](https://img.shields.io/github/stars/elastic/beats?style=social&color=white)](https://github.com/elastic/beats/stargazers)  
  Lightweight open-source audit shipper from Elastic collecting Linux audit framework events, file integrity changes, and user/process execution logs directly from the kernel.

- **[Falco (`falcosecurity/falco`)](https://github.com/falcosecurity/falco)** [![Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF graduated runtime security and audit engine streaming real-time Kubernetes Audit Logs and Linux kernel syscall events for compliance and threat detection.

- **[immudb (`codenotary/immudb`)](https://github.com/codenotary/immudb)** [![Stars](https://img.shields.io/github/stars/codenotary/immudb?style=social&color=white)](https://github.com/codenotary/immudb/stargazers)  
  Lightweight, high-speed open-source immutable database built with cryptographic Merkle tree verification—purpose-built for tamper-proof compliance audit trails.

- **[Fluent Bit (`fluent/fluent-bit`)](https://github.com/fluent/fluent-bit)** [![Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  CNCF graduated log processor and forwarder collecting Kubernetes API audit logs, systemd journals, and cloud audit streams with minimal memory footprint.

- **[Graylog Open (`Graylog2/graylog2-server`)](https://github.com/Graylog2/graylog2-server)** [![Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Scalable open-source log management platform supporting structured audit log pipelines, role-based access control, retention policies, and compliance reporting.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** [![Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Open-source zero-ETL SQL engine allowing auditors to query live cloud audit configurations, IAM permissions, and compliance benchmarks using standard SQL.

- **[PaperTrail (`paper-trail-gem/paper_trail`)](https://github.com/paper-trail-gem/paper_trail)** [![Stars](https://img.shields.io/github/stars/paper-trail-gem/paper_trail?style=social&color=white)](https://github.com/paper-trail-gem/paper_trail/stargazers)  
  Popular open-source Rails ORM audit trail library recording before/after field diffs and actor metadata in databases.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com/intuitem/ciso-assistant-community)** [![Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Modern open-source GRC platform (Vanta/Drata alternative) centralizing compliance evidence, audit trails, risk assessments, and control mappings for SOC 2 and ISO 27001.

- **[Tracee (`aquasecurity/tracee`)](https://github.com/aquasecurity/tracee)** [![Stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers)  
  Open-source eBPF runtime security and forensics tool capturing deep Linux system events, container activity, and process execution trails with low overhead.

- **[Boundary (`hashicorp/boundary`)](https://github.com/hashicorp/boundary)** [![Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Identity-based privileged access management generating comprehensive session and authorization audit trails.

- **[Trillian (`google/trillian`)](https://github.com/google/trillian)** [![Stars](https://img.shields.io/github/stars/google/trillian?style=social&color=white)](https://github.com/google/trillian/stargazers)  
  Google's open-source transparent, highly scalable, and cryptographically verifiable append-only log backed by Merkle trees (powering Certificate Transparency and Sigstore).

- **[Django Auditlog (`jazzband/django-auditlog`)](https://github.com/jazzband/django-auditlog)** [![Stars](https://img.shields.io/github/stars/jazzband/django-auditlog?style=social&color=white)](https://github.com/jazzband/django-auditlog/stargazers)  
  Clean, extensible Django application-level audit trail library tracking model changes, actors, and timestamps automatically.

- **[Sigstore Rekor (`sigstore/rekor`)](https://github.com/sigstore/rekor)** [![Stars](https://img.shields.io/github/stars/sigstore/rekor?style=social&color=white)](https://github.com/sigstore/rekor/stargazers)  
  Open-source immutable, tamper-resistant transparency ledger storing cryptographic metadata and attestations for software supply chain and deployment audit trails.

- **[Linux Audit (`linux-audit/audit-userspace`)](https://github.com/linux-audit/audit-userspace)** [![Stars](https://img.shields.io/github/stars/linux-audit/audit-userspace?style=social&color=white)](https://github.com/linux-audit/audit-userspace/stargazers)  
  Core open-source Linux kernel auditing subsystem (`auditd` / `ausearch` / `aureport`) recording syscalls, file access, authentication events, and privilege escalations.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Security-Compliance-Audit-Trail&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Security-Compliance-Audit-Trail&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-Security-Compliance-Audit-Trail**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security, DevSecOps, and compliance teams

☕ **Buy me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)!
