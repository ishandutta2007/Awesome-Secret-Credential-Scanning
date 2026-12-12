<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Secret & Credential Scanning" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome-Secret-Credential-Scanning

## 🛡️ Top Secret & Credential Scanning Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  

*Focused on Git History Secret Detection, Pre-Commit Hooks, CI/CD Credential Scanning, Active Token Verification, Entropy & Regex Rulesets & Container/Cloud Leak Discovery*  

**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Secret & Credential Scanning**. These tools detect hardcoded API keys, cloud IAM credentials, private SSH/TLS keys, database connection strings, and OAuth tokens across Git commit histories, pull requests, CI/CD pipelines, container images, chat logs, and object storage buckets before attackers can exploit them.

**Examples** include Datadog Secret Scanning, GitGuardian, TruffleHog Enterprise, Gitleaks, Nightfall AI, Snyk Code/Secrets, Semgrep Secrets, Spectral (Check Point), Doppler Secret Scanning, and Cycode (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for high-speed Git secret scanners, active credential verifiers, entropy-based pre-commit hooks, multi-surface (Docker/S3/Slack/Jira) leak scanners, and curated secret regex rule databases — ideal for AppSec engineers, DevSecOps teams, open-source maintainers, and software developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global secret & credential scanning market (part of the broader Application Security & Secrets Management ecosystem) is estimated at **$1.5B–$2.5B+ annually** and growing rapidly due to cloud-native sprawl, CI/CD automation, and AI-assisted coding. The sector is **moderately fragmented**: hyperscalers and platform giants (Microsoft/GitHub, Datadog, Check Point, Snyk) bundle secret scanning into broader DevSecOps suites, while specialized best-of-breed vendors (GitGuardian, Truffle Security, Semgrep, Cycode) compete on detection accuracy, active token verification, and non-human identity (NHI) governance.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[GitHub Secret Protection (GHAS)](https://github.com)** | Native GitHub secret scanning and push protection blocking commits containing known partner tokens before they reach remote repositories. | $19/active committer/month (requires GitHub Team at $4/user/mo or Enterprise at $21/user/mo) | Free forever for all public repositories (unlimited repos & committers); no free tier for private repos | ~$7.5B acquisition (Microsoft parent ~$3T+ market cap) |
| **[Datadog Secret Scanning](https://datadoghq.com)** | Cloud-native application security solution scanning source code repositories, CI/CD pipelines, and live logs for exposed credentials with automated validity checks. | $15/host/month (billed annually; or ~$40/host/month in Code Security Bundle) | 14-day free trial (no permanent free tier) | ~$60B–$67B market cap (~$1.2B+ TTM revenue) |
| **[Spectral (by Check Point)](https://checkpoint.com)** | Developer-first code security and secret scanning engine protecting source code, IaC, build logs, and binaries from hardcoded credentials and misconfigurations. | Starts at $475/month (Business Plan, billed annually for 25 contributors) | Free forever for up to 10 contributors (90-day active committers) | ~$17.4B market cap (~$2.75B TTM revenue, Check Point) |
| **[Snyk (Snyk Code & Secrets)](https://snyk.io)** | Developer-first security platform detecting hardcoded credentials, tokens, and private keys directly inside IDEs, pull requests, and CI/CD builds. | Starts at $25/contributing developer/month (Team Plan) | Free forever: 100 Snyk Code tests/mo, 200 Open Source tests/mo, 300 IaC tests/mo, 100 Container tests/mo | ~$3.7B–$5B valuation (~$300M–$326M ARR) |
| **[GitGuardian](https://gitguardian.com)** | Enterprise secrets detection and remediation platform monitoring public GitHub, private Git repositories, Slack, Jira, and containers with 400+ detectors and automated honeytokens. | Starts at ~$17–$18/developer/month (Growth/Business tier, billed annually) | Free forever (Starter): up to 25 contributing developers, 10,000 API calls/month, 500 NHI secrets | ~$250M–$500M valuation ($106M funding) |
| **[Semgrep Secrets](https://semgrep.dev)** | Static analysis and secret scanning engine combining semantic code reachability, entropy checks, and live HTTP token validation to minimize false positives. | Starts at $15–$20/contributor/month (billed annually) | Free forever: up to 10 monthly contributors and 10 private repositories (CLI open-source unlimited) | $395M+ valuation ($153M+ total funding) |
| **[Cycode](https://cycode.com)** | Complete Application Security Posture Management (ASPM) platform featuring continuous secrets detection across SDLC tools, repositories, CI/CD logs, and containers. | Starts at ~$30/monitored developer/month ($360/developer/year via AWS Marketplace) | Sales-assisted evaluation sandbox / custom demo only (no self-serve free tier) | ~$224M+ valuation (~$30M–$40M est. ARR) |
| **[Nightfall AI](https://nightfall.ai)** | Cloud-native Data Loss Prevention (DLP) and secret scanning platform using machine learning to detect exposed API keys, credentials, and PII across SaaS apps and GenAI tools. | ~$20,000–$60,000/year for mid-sized deployments (Foundation & Premier editions) | 7-day Proof of Value (POV) for DLP; Developer API Free tier up to 3 GB scanned data/month | ~$25M–$35M est. ARR ($60.3M funding) |
| **[Truffle Security (TruffleHog Enterprise)](https://trufflesecurity.com)** | Enterprise credential discovery and active verification platform scanning Git, Slack, Confluence, Jira, S3, and Docker registries to pinpoint live leaked secrets. | Custom enterprise quote based on org size & scanned environments | Sales-assisted free trial / Proof of Concept (POC) for Enterprise; open-source CLI free forever | $40M total funding (Series B) |
| **[Doppler (SecretOps & Leak Prevention)](https://doppler.com)** | Cloud secrets management platform offering automated secret scanning, rotation, and centralized environment variable injection to eliminate `.env` file leaks. | Starts at $21/user/month (Team Plan) | Free forever (Developer Plan): up to 3 free users, 10 projects, 4 environments/project, 5 config syncs, 3-day logs | $28.9M total funding (Series B) |



## 🛠️ Open-Source GitHub Projects

- **[Trivy (`aquasecurity/trivy`)](https://github.com/aquasecurity/trivy)** [![Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive open-source security scanner featuring built-in secret detection across container image layers, Kubernetes manifests, filesystems, and Git repositories.

- **[Infisical (`Infisical/infisical`)](https://github.com/Infisical/infisical)** [![Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Open-source SecretOps platform combining centralized secret injection with built-in continuous Git secret scanning and leak alerts.

- **[Gitleaks (`gitleaks/gitleaks`)](https://github.com/gitleaks/gitleaks)** [![Stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  Fast, lightweight open-source SAST tool written in Go for detecting hardcoded secrets, API keys, and tokens across Git histories, commits, and pre-commit hooks.

- **[TruffleHog (`trufflesecurity/trufflehog`)](https://github.com/trufflesecurity/trufflehog)** [![Stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  Industry-leading open-source secret scanner capable of discovering, classifying, and actively verifying 800+ credential types across Git, S3, GCS, Docker images, and filesystems.

- **[Semgrep OSS (`semgrep/semgrep`)](https://github.com/semgrep/semgrep)** [![Stars](https://img.shields.io/github/stars/semgrep/semgrep?style=social&color=white)](https://github.com/semgrep/semgrep/stargazers)  
  Fast, open-source static analysis engine supporting community and custom YAML secret detection rules across 30+ programming languages and configuration formats.

- **[pre-commit (`pre-commit/pre-commit`)](https://github.com/pre-commit/pre-commit)** [![Stars](https://img.shields.io/github/stars/pre-commit/pre-commit?style=social&color=white)](https://github.com/pre-commit/pre-commit/stargazers)  
  Industry-standard open-source multi-language Git hook framework widely used to enforce Gitleaks, TruffleHog, and detect-secrets automatically before every commit.

- **[git-filter-repo (`newren/git-filter-repo`)](https://github.com/newren/git-filter-repo)** [![Stars](https://img.shields.io/github/stars/newren/git-filter-repo?style=social&color=white)](https://github.com/newren/git-filter-repo/stargazers)  
  Officially recommended open-source tool to rewrite Git history and purge accidentally committed secrets cleanly.

- **[git-secrets (`awslabs/git-secrets`)](https://github.com/awslabs/git-secrets)** [![Stars](https://img.shields.io/github/stars/awslabs/git-secrets?style=social&color=white)](https://github.com/awslabs/git-secrets/stargazers)  
  Official AWS Labs Git hook utility preventing developers from committing AWS access keys, secret keys, and custom forbidden patterns into Git repositories.

- **[BFG Repo-Cleaner (`rtyley/bfg-repo-cleaner`)](https://github.com/rtyley/bfg-repo-cleaner)** [![Stars](https://img.shields.io/github/stars/rtyley/bfg-repo-cleaner?style=social&color=white)](https://github.com/rtyley/bfg-repo-cleaner/stargazers)  
  Fast, JVM-based scrubbing tool for removing leaked passwords, private keys, and credentials from Git commit histories.

- **[Gitrob (`michenriksen/gitrob`)](https://github.com/michenriksen/gitrob)** [![Stars](https://img.shields.io/github/stars/michenriksen/gitrob?style=social&color=white)](https://github.com/michenriksen/gitrob/stargazers)  
  Open-source reconnaissance tool for discovering potentially sensitive files and credentials pushed to public GitHub repositories.

- **[DefectDojo (`DefectDojo/django-DefectDojo`)](https://github.com/DefectDojo/django-DefectDojo)** [![Stars](https://img.shields.io/github/stars/DefectDojo/django-DefectDojo?style=social&color=white)](https://github.com/DefectDojo/django-DefectDojo/stargazers)  
  Leading open-source vulnerability and secret triage management platform deduplicating findings from Gitleaks, TruffleHog, and Trivy into centralized remediation workflows.

- **[detect-secrets (`Yelp/detect-secrets`)](https://github.com/Yelp/detect-secrets)** [![Stars](https://img.shields.io/github/stars/Yelp/detect-secrets?style=social&color=white)](https://github.com/Yelp/detect-secrets/stargazers)  
  Yelp's enterprise-focused open-source secret scanning client designed to prevent new secrets from entering codebases via baseline allowlisting and multi-plugin entropy heuristics.

- **[Shhgit (`eth0izzle/shhgit`)](https://github.com/eth0izzle/shhgit)** [![Stars](https://img.shields.io/github/stars/eth0izzle/shhgit?style=social&color=white)](https://github.com/eth0izzle/shhgit/stargazers)  
  Open-source real-time secret monitoring tool that watches public code streams and local directories for newly committed credentials and private keys.

- **[S3Scanner (`sa7mon/S3Scanner`)](https://github.com/sa7mon/S3Scanner)** [![Stars](https://img.shields.io/github/stars/sa7mon/S3Scanner?style=social&color=white)](https://github.com/sa7mon/S3Scanner/stargazers)  
  Open-source cloud storage auditing tool used by security teams to discover misconfigured public S3 buckets and exposed sensitive credential files.

- **[Nosey Parker (`praetorian-inc/noseyparker`)](https://github.com/praetorian-inc/noseyparker)** [![Stars](https://img.shields.io/github/stars/praetorian-inc/noseyparker?style=social&color=white)](https://github.com/praetorian-inc/noseyparker/stargazers)  
  Command-line secret scanner written in Rust by Praetorian engineered for high-throughput discovery of secrets and sensitive data across massive Git histories and filesystems.

- **[Canarytokens (`thinkst/canarytokens`)](https://github.com/thinkst/canarytokens)** [![Stars](https://img.shields.io/github/stars/thinkst/canarytokens?style=social&color=white)](https://github.com/thinkst/canarytokens/stargazers)  
  Open-source honeytoken generator by Thinkst enabling defenders to plant fake AWS keys, database credentials, and URLs in codebases to trigger instant breach alerts if accessed.

- **[cloud_enum (`initstring/cloud_enum`)](https://github.com/initstring/cloud_enum)** [![Stars](https://img.shields.io/github/stars/initstring/cloud_enum?style=social&color=white)](https://github.com/initstring/cloud_enum/stargazers)  
  Multi-cloud OSINT tool to enumerate public resources and exposed credential stores across AWS, Azure, and GCP.

- **[Talisman (`thoughtworks/talisman`)](https://github.com/thoughtworks/talisman)** [![Stars](https://img.shields.io/github/stars/thoughtworks/talisman?style=social&color=white)](https://github.com/thoughtworks/talisman/stargazers)  
  Thoughtworks' open-source pre-commit and pre-push Git hook tool validating outgoing changesets to ensure secrets, private keys, and sensitive files never leave developer workstations.

- **[ggshield (`GitGuardian/ggshield`)](https://github.com/GitGuardian/ggshield)** [![Stars](https://img.shields.io/github/stars/GitGuardian/ggshield?style=social&color=white)](https://github.com/GitGuardian/ggshield/stargazers)  
  GitGuardian's open-source CLI for detecting 400+ types of secrets in local repositories, CI/CD pipelines, and Docker images.

- **[Secrets Patterns DB (`mazen160/secrets-patterns-db`)](https://github.com/mazen160/secrets-patterns-db)** [![Stars](https://img.shields.io/github/stars/mazen160/secrets-patterns-db?style=social&color=white)](https://github.com/mazen160/secrets-patterns-db/stargazers)  
  Comprehensive open-source repository curating over 1,600+ regular expression patterns for identifying API keys, tokens, and secrets across cloud and SaaS providers.

- **[GitGot (`BishopFox/GitGot`)](https://github.com/BishopFox/GitGot)** [![Stars](https://img.shields.io/github/stars/BishopFox/GitGot?style=social&color=white)](https://github.com/BishopFox/GitGot/stargazers)  
  Semi-automated, feedback-driven tool by Bishop Fox to rapidly search and triage exposed secrets across GitHub.

- **[GitHound (`tillson/git-hound`)](https://github.com/tillson/git-hound)** [![Stars](https://img.shields.io/github/stars/tillson/git-hound?style=social&color=white)](https://github.com/tillson/git-hound/stargazers)  
  Open-source reconnaissance and secret hunting tool utilizing GitHub search APIs, regex rules, and scoring heuristics to uncover exposed API keys across public repositories.

- **[Horusec (`ZupIT/horusec`)](https://github.com/ZupIT/horusec)** [![Stars](https://img.shields.io/github/stars/ZupIT/horusec?style=social&color=white)](https://github.com/ZupIT/horusec/stargazers)  
  Open-source security orchestration CLI integrating multiple static analyzers and secret leak detectors into unified CI/CD pipelines.

- **[Kingfisher (`mongodb/kingfisher`)](https://github.com/mongodb/kingfisher)** [![Stars](https://img.shields.io/github/stars/mongodb/kingfisher?style=social&color=white)](https://github.com/mongodb/kingfisher/stargazers)  
  High-speed open-source secret scanning and active validation tool built by MongoDB in Rust using Hyperscan/Vectorscan for blazing-fast regex matching across repositories.

- **[DumpsterDiver (`securing/DumpsterDiver`)](https://github.com/securing/DumpsterDiver)** [![Stars](https://img.shields.io/github/stars/securing/DumpsterDiver?style=social&color=white)](https://github.com/securing/DumpsterDiver/stargazers)  
  Open-source tool for analyzing big volumes of various file types in search of hardcoded secrets, high-entropy strings, and leaked keys.

- **[Tartufo (`godaddy/tartufo`)](https://github.com/godaddy/tartufo)** [![Stars](https://img.shields.io/github/stars/godaddy/tartufo?style=social&color=white)](https://github.com/godaddy/tartufo/stargazers)  
  GoDaddy's open-source Git repository scanner searching commit histories, branches, and pre-commit diffs for high-entropy strings and regex-matched credentials.

- **[Whispers (`Skyscanner/whispers`)](https://github.com/Skyscanner/whispers)** [![Stars](https://img.shields.io/github/stars/Skyscanner/whispers?style=social&color=white)](https://github.com/Skyscanner/whispers/stargazers)  
  Open-source static code analysis tool from Skyscanner designed to identify hardcoded secrets and dangerous functions inside structured configuration files (YAML, JSON, XML, Dockerfile).

- **[Credential Digger (`SAP/credential-digger`)](https://github.com/SAP/credential-digger)** [![Stars](https://img.shields.io/github/stars/SAP/credential-digger?style=social&color=white)](https://github.com/SAP/credential-digger/stargazers)  
  SAP's open-source Git scanner combining regex patterns with machine learning models to filter out false-positive test secrets.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Secret-Credential-Scanning&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Secret-Credential-Scanning&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Secret-Credential-Scanning**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security and DevSecOps community

☕ **Buy me a coffee** on my [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)!
