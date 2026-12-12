# Awesome-Secret-Credential-Scanning

# Top Secret & Credential Scanning Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Git History Secret Detection, Pre-Commit Hooks, CI/CD Credential Scanning, Active Token Verification, Entropy & Regex Rulesets & Container/Cloud Leak Discovery*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Secret & Credential Scanning**. These tools detect hardcoded API keys, cloud IAM credentials, private SSH/TLS keys, database connection strings, and OAuth tokens across Git commit histories, pull requests, CI/CD pipelines, container images, chat logs, and object storage buckets before attackers can exploit them.

**Examples** include Datadog Secret Scanning, GitGuardian, TruffleHog Enterprise, Gitleaks, Nightfall AI, Snyk Code/Secrets, Semgrep Secrets, Spectral (Check Point), Doppler Secret Scanning, and Cycode (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for high-speed Git secret scanners, active credential verifiers, entropy-based pre-commit hooks, multi-surface (Docker/S3/Slack/Jira) leak scanners, and curated secret regex rule databases — ideal for AppSec engineers, DevSecOps teams, open-source maintainers, and software developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Secret Scanning](https://datadoghq.com)**  
  Cloud-native application security solution scanning source code repositories, CI/CD pipelines, and live logs for exposed credentials with automated validity checks.

- **[GitGuardian](https://gitguardian.com)**  
  Enterprise secrets detection and remediation platform monitoring public GitHub, private Git repositories, Slack, Jira, and containers with 400+ detectors and automated honeytokens.

- **[Truffle Security (TruffleHog Enterprise)](https://trufflesecurity.com)**  
  Enterprise credential discovery and active verification platform scanning Git, Slack, Confluence, Jira, S3, and Docker registries to pinpoint live leaked secrets.

- **[GitHub Secret Protection (GitHub Advanced Security)](https://github.com)**  
  Native GitHub secret scanning and push protection blocking commits containing known partner tokens before they ever reach remote repositories.

- **[Nightfall AI](https://nightfall.ai)**  
  Cloud-native Data Loss Prevention (DLP) and secret scanning platform using machine learning to detect exposed API keys, credentials, and PII across SaaS apps and GenAI tools.

- **[Snyk (Snyk Code & Secrets)](https://snyk.io)**  
  Developer-first security platform detecting hardcoded credentials, tokens, and private keys directly inside IDEs, pull requests, and CI/CD builds.

- **[Semgrep Secrets](https://semgrep.dev)**  
  Static analysis and secret scanning engine combining semantic code reachability, entropy checks, and live HTTP token validation to minimize false positives.

- **[Spectral (by Check Point)](https://checkpoint.com)**  
  Developer-first code security and secret scanning engine protecting source code, IaC, build logs, and binaries from hardcoded credentials and misconfigurations.

- **[Doppler (SecretOps & Leak Prevention)](https://doppler.com)**  
  Cloud secrets management platform offering automated secret scanning, rotation, and centralized environment variable injection to eliminate `.env` file leaks.

- **[Cycode](https://cycode.com)**  
  Complete Application Security Posture Management (ASPM) platform featuring continuous secrets detection across SDLC tools, repositories, CI/CD logs, and containers.

## Open-Source GitHub Projects

- **[TruffleHog (`trufflesecurity/trufflehog`)](https://github.com)**  
  Industry-leading open-source secret scanner capable of discovering, classifying, and actively verifying 800+ credential types across Git, S3, GCS, Docker images, and filesystems.

- **[Gitleaks (`gitleaks/gitleaks`)](https://github.com)**  
  Fast, lightweight open-source SAST tool written in Go for detecting hardcoded secrets, API keys, and tokens across Git histories, commits, and pre-commit hooks.

- **[detect-secrets (`Yelp/detect-secrets`)](https://github.com)**  
  Yelp's enterprise-focused open-source secret scanning client designed to prevent new secrets from entering codebases via baseline allowlisting and multi-plugin entropy heuristics.

- **[Kingfisher (`mongodb/kingfisher`)](https://github.com)**  
  High-speed open-source secret scanning and active validation tool built by MongoDB in Rust using Hyperscan/Vectorscan for blazings-fast regex matching across repositories.

- **[Nosey Parker (`praetorian-inc/noseyparker`)](https://github.com)**  
  Command-line secret scanner written in Rust by Praetorian engineered for high-throughput discovery of secrets and sensitive data across massive Git histories and filesystems.

- **[Whispers (`Skyscanner/whispers`)](https://github.com)**  
  Open-source static code analysis tool from Skyscanner designed to identify hardcoded secrets and dangerous functions inside structured configuration files (YAML, JSON, XML, Dockerfile).

- **[Talisman (`thoughtworks/talisman`)](https://github.com)**  
  Thoughtworks' open-source pre-commit and pre-push Git hook tool validating outgoing changesets to ensure secrets, private keys, and sensitive files never leave developer workstations.

- **[git-secrets (`awslabs/git-secrets`)](https://github.com)**  
  Official AWS Labs Git hook utility preventing developers from committing AWS access keys, secret keys, and custom forbidden patterns into Git repositories.

- **[Trivy (`aquasecurity/trivy`)](https://github.com)**  
  Comprehensive open-source security scanner featuring built-in secret detection across container image layers, Kubernetes manifests, filesystems, and Git repositories.

- **[Semgrep OSS (`semgrep/semgrep`)](https://github.com)**  
  Fast, open-source static analysis engine supporting community and custom YAML secret detection rules across 30+ programming languages and configuration formats.

- **[Horusec (`ZupIT/horusec`)](https://github.com)**  
  Open-source security orchestration CLI integrating multiple static analyzers and secret leak detectors into unified CI/CD pipelines.

- **[Tartufo (`godaddy/tartufo`)](https://github.com)**  
  GoDaddy's open-source Git repository scanner searching commit histories, branches, and pre-commit diffs for high-entropy strings and regex-matched credentials.

- **[GitHound (`tillson/git-hound`)](https://github.com)**  
  Open-source reconnaissance and secret hunting tool utilizing GitHub search APIs, regex rules, and scoring heuristics to uncover exposed API keys across public repositories.

- **[S3Scanner (`sa7mon/S3Scanner`) & Cloud_enum (`initstring/cloud_enum`)](https://github.com)**  
  Open-source cloud storage auditing tools used by security teams to discover misconfigured public S3/GCS/Azure buckets and exposed sensitive credential files.

- **[Secrets Patterns DB (`mazen160/secrets-patterns-db`)](https://github.com)**  
  Comprehensive open-source repository curating over 1,600+ regular expression patterns for identifying API keys, tokens, and secrets across cloud and SaaS providers.

- **[pre-commit (`pre-commit/pre-commit`)](https://github.com)**  
  Industry-standard open-source multi-language Git hook framework widely used to enforce Gitleaks, TruffleHog, and detect-secrets automatically before every commit.

- **[DefectDojo (`DefectDojo/django-DefectDojo`)](https://github.com)**  
  Leading open-source vulnerability and secret triage management platform deduplicating findings from Gitleaks, TruffleHog, and Trivy into centralized remediation workflows.

- **[Infisical (`Infisical/infisical`)](https://github.com)**  
  Open-source SecretOps platform combining centralized secret injection with built-in continuous Git secret scanning and leak alerts.

- **[Shhgit (`eth0izzle/shhgit`)](https://github.com)**  
  Open-source real-time secret monitoring tool that watches public code streams and local directories for newly committed credentials and private keys.

- **[Canarytokens (`thinkst/canarytokens`)](https://github.com)**  
  Open-source honeytoken generator by Thinkst enabling defenders to plant fake AWS keys, database credentials, and URLs in codebases to trigger instant breach alerts if accessed.

### Additional Strong Open-Source Options

- **[BFG Repo-Cleaner (`rtyley/bfg-repo-cleaner`)](https://github.com)** for fast, JVM-based scrubbing of leaked passwords, private keys, and credentials from Git commit histories (alongside `git-filter-repo`).
- **[git-filter-repo (`newren/git-filter-repo`)](https://github.com)** for the officially recommended open-source tool to rewrite Git history and purge accidentally committed secrets cleanly.
- **[Credential Digger (`SAP/credential-digger`)](https://github.com)** for SAP's open-source Git scanner combining regex patterns with machine learning models to filter out false-positive test secrets.
