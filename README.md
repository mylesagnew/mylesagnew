# Hi, I'm Myles Agnew 👋

**Cybersecurity engineer: practical SecDevOps, cloud hardening, AI-agent security, and automation for small teams, MSPs and security operators.**  
*Australia · 18+ years in tech · I build small security tools that operators can run, audit and automate.*

[![Website](https://img.shields.io/badge/mylesagnew.com-0A0A0A?style=flat&logo=googlechrome&logoColor=white)](https://www.mylesagnew.com)
[![X](https://img.shields.io/badge/@mylesagnew-000000?style=flat&logo=x&logoColor=white)](https://twitter.com/mylesagnew)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--2918--2466-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0004-2918-2466)

### What I build

- 🤖 **AI-agent security tooling:** prompt linting, prompt-injection and risk checks, SARIF output, CI gates.
- ☁️ **Infrastructure resilience and hardening:** Linux, Windows Server and macOS host auditing, Azure log collection, plus GitHub and Cloudflare backup and recovery.
- 🛰️ **Threat-intel and SOC enablement:** OpenCTI labs, log and traffic triage, defensive workflows.

---

## 🚀 Featured builds

| Project | What it does | Stack | Security angle | Status |
|---|---|---|---|---|
| **[promptgenie](https://github.com/mylesagnew/promptgenie)** | Lints, scans, tests and runs AI-agent prompts; gates them in CI | Python · GitHub Actions | Prompt-injection and agentic-risk rules, SARIF, threat model | [![CI](https://github.com/mylesagnew/promptgenie/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mylesagnew/promptgenie/actions/workflows/ci.yml) |
| **[github-backup](https://github.com/mylesagnew/github-backup)** | Mirrors every repo you own (incl. orgs) into checksummed archives; guided restore | Bash · Bats | Token never in argv, traversal-safe extraction, sha256 verification | [![CI](https://github.com/mylesagnew/github-backup/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mylesagnew/github-backup/actions/workflows/ci.yml) |
| **[cloudflare-backup](https://github.com/mylesagnew/cloudflare-backup)** | Exports every Cloudflare DNS zone to timestamped BIND files | Bash · curl · jq | Read-only token kept off argv, `.env` never sourced, owner-only atomic exports, non-zero exit on any failure | [![Release](https://img.shields.io/github/v/release/mylesagnew/cloudflare-backup?label=release)](https://github.com/mylesagnew/cloudflare-backup/releases) |
| **ssh-genie** | Stores, rotates and uses SSH keys in Delinea Secret Server; connect, deploy to `authorized_keys`, rotate with verified cut-over | Bash · curl · jq · OpenSSH | Keys used via a private short-lived ssh-agent (never left on disk), secrets kept off argv, new key proven on every host before the vault changes | Private repo |
| **[host-audit](https://github.com/mylesagnew/host-audit)** | Read-only security and health audits for Linux servers, Windows Server and macOS | Bash · PowerShell | One JSON/SARIF output contract across all three, no false PASS, per-platform attested releases | [![Release](https://img.shields.io/github/v/release/mylesagnew/host-audit?label=release)](https://github.com/mylesagnew/host-audit/releases) |
| **[azure-syslog](https://github.com/mylesagnew/azure-syslog)** | Hardened rsyslog collector for Azure Landing Zones: Terraform or Bicep from Cloud Shell, or a Deploy to Azure button for the portal | Terraform · Bicep · ARM · Ansible | No public IP, Key Vault TLS via managed identity, private Blob archive with tiered retention | Offline-validated |
| **[java2shell-detection](https://github.com/mylesagnew/java2shell-detection)** | Host-side CVE-2026-114938 (Java2Shell) exposure check | Python · PowerShell | JVM version × CPU feature × intrinsic flags; no network trigger by design | [![test](https://github.com/mylesagnew/java2shell-detection/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/mylesagnew/java2shell-detection/actions/workflows/test.yml) |
| **[casaos-installation-deb13](https://github.com/mylesagnew/casaos-installation-deb13)** | Installs Docker Engine and CasaOS on Debian 13 with a plan, dry run and full log | Bash · Bats | Docker key fingerprint pinned, CasaOS installer hash-pinned (never piped to bash), HTTPS-only | [![Release](https://img.shields.io/github/v/release/mylesagnew/casaos-installation-deb13?label=release)](https://github.com/mylesagnew/casaos-installation-deb13/releases) |
| **[poc_opencti](https://github.com/mylesagnew/poc_opencti)** | One-script OpenCTI threat-intel lab on Docker Compose | Bash · Docker | Generated secrets, localhost-bound services, lab-only scope | Lab / PoC |

*Also in the lab: [velocideploy](https://github.com/mylesagnew/velocideploy) (Velociraptor deployment), [powershell](https://github.com/mylesagnew/powershell).*

## 🧰 Free browser tools on mylesagnew.com

Client-side security utilities. Where it makes sense, your data stays in your browser.

**Check a site or server**
- **[PQC tester](https://www.mylesagnew.com/pqctest/)**: checks whether a site negotiates post-quantum TLS key exchange.
- **[Redirect tracer](https://www.mylesagnew.com/redirect-tracer/)**: follows and explains every hop in a redirect chain.
- **[PHP2Shell checker](https://www.mylesagnew.com/php2shell-checker/)**: passive version and header check for CVE-2026-109618/9.
- **[Ad blocker test](https://www.mylesagnew.com/adblock-test/)**: shows what your blocker hides and stops, with the filter rule behind each check.

**DNS and site ownership**
- **[Zone diff](https://www.mylesagnew.com/zone-diff/)** and **[zone review](https://www.mylesagnew.com/zone-review/)**: compare DNS zone files and flag stale, risky or revealing records.
- **[Site handover](https://www.mylesagnew.com/site-handover/)**: take over or hand back a client site without losing control of any service.
- **[Renewal runway](https://www.mylesagnew.com/renewal-runway/)**: track domains, certificates, tokens and licences before they lapse.
- **[Restore drill](https://www.mylesagnew.com/restore-drill/)**: time a DNS, WordPress or Git restore and keep a dated record.

**Triage and review**
- **[Phishing analyser](https://www.mylesagnew.com/phishing-analyser/)**: explainable, rule-based phishing triage for pasted emails.
- **[Access log triage](https://www.mylesagnew.com/access-log-triage/)**: finds requests in Apache/Nginx logs that may have got through.
- **[n8n workflow review](https://www.mylesagnew.com/n8n-review/)**: checks a workflow for open webhooks, secrets and injection before you import it.
- **[Network traffic triage](https://www.mylesagnew.com/network-triage/)** and **[Windows event log triage](https://www.mylesagnew.com/windows-event-logs/)**: learn-by-doing triage of Wireshark and Security-log CSVs.

**Threat intel and reference**
- **[Australian ransomware tracker](https://www.mylesagnew.com/australia-ransomware/)**: Australian organisations named on leak sites, refreshed every six hours.
- **[AI agent prompt library](https://www.mylesagnew.com/tools/ai-agent-prompts.html)**: ten copy-ready system prompts for AI business agents.
- **[S3 + CloudFront cost calculator](https://www.mylesagnew.com/s3-cloudfront-cost-calculator.html)**: estimate static-site delivery and storage costs.

More writing and resources: **[AI security](https://www.mylesagnew.com/ai-security/)** · **[OSINT workflow](https://www.mylesagnew.com/osint.html)** · **[Website security baseline](https://www.mylesagnew.com/website-security-baseline.html)** · **[All tools](https://www.mylesagnew.com/tools/)**

---

## 🎯 Current focus

- Securing AI-agent workflows: prompt policy, CI gates, least-privilege tool use
- SecDevOps automation that turns security controls into repeatable, testable pipelines
- Cloud and web hardening for small teams and MSPs (Cloudflare, AWS, WordPress)
- Practical threat-intel and SOC workflows

## 🛠️ Stack

![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=ffdd54)
![Bash](https://img.shields.io/badge/Bash-121011?style=flat&logo=gnu-bash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Security and observability:** Splunk · Velociraptor · OpenCTI · Grafana · Prometheus · WAF · IAM · threat modelling · DNS security · endpoint forensics

## 🤝 Collaborate with me on

- AI-agent security tooling and prompt-security CI
- Secure cloud and infrastructure automation
- WordPress and web hardening
- SOC / CTI enablement and lab builds

Open an issue on any repo, or get in touch via **[mylesagnew.com](https://www.mylesagnew.com)**. Security reports go through each repo's private advisory link in `SECURITY.md`.

---

<details>
<summary>📊 GitHub stats</summary>

<img src="stats/overview.svg" alt="GitHub stats" width="420" />
<img src="stats/languages.svg" alt="Most used languages" width="420" />

<sub>Self-generated daily by a standard-library script in this repo (<code>scripts/generate_stats.py</code>), so it includes private work as totals only.</sub>

</details>

*Coffee addict. Surfer. Dad. Still learning.* ☕🏄
