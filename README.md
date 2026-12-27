# Awesome Security Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Defensive security tools for founders, small teams, and developers who ship fast without a security engineer.

This list covers secrets, dependencies, code scanning, cloud, CI/CD, identity, and the newer risks around AI agents, MCP servers, and the software supply chain. Descriptions note where your data goes when that matters.

## Contents

- [Secrets scanning & management](#secrets-scanning--management)
- [Dependencies & vulnerability scanning](#dependencies--vulnerability-scanning)
- [Code scanning (SAST)](#code-scanning-sast)
- [Web app testing & external scanning](#web-app-testing--external-scanning)
- [Identity, auth & access](#identity-auth--access)
- [Cloud & infrastructure](#cloud--infrastructure)
- [CI/CD & GitHub Actions security](#cicd--github-actions-security)
- [AI agent, MCP & LLM security](#ai-agent-mcp--llm-security)
- [Compliance & trust (SOC 2, ISO)](#compliance--trust-soc-2-iso)
- [Endpoint, email & phishing](#endpoint-email--phishing)
- [Monitoring, detection & incident response](#monitoring-detection--incident-response)
- [Checklists & references](#checklists--references)
- [Disclosure](#disclosure)

## Secrets scanning & management

- [1Password](https://1password.com) - Hosted password manager with secrets management for teams and developers.
- [Bitwarden](https://bitwarden.com) - Open-source password and secrets manager, available hosted or self-hosted.
- [detect-secrets](https://github.com/Yelp/detect-secrets) - Runs locally to detect and prevent secrets from being committed to code.
- [Doppler](https://www.doppler.com) - Hosted secrets manager that syncs secrets across environments and cloud providers.
- [GitGuardian](https://www.gitguardian.com) - Detects secrets in code and CI, available as SaaS or self-hosted.
- [Gitleaks](https://github.com/gitleaks/gitleaks) - Runs locally to find hardcoded secrets in Git repositories and files.
- [HashiCorp Vault](https://developer.hashicorp.com/vault) - Stores secrets and controls access to them, self-hosted or as a managed service.
- [Infisical](https://infisical.com) - Open-source platform for secrets, certificates, and machine access, hosted or self-hosted.
- [SOPS](https://github.com/getsops/sops) - Encrypts values in YAML, JSON, ENV, and INI files using KMS, age, or PGP.
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) - Finds leaked credentials locally and can verify them against the provider's API.

## Dependencies & vulnerability scanning

- [Dependabot](https://github.com/dependabot/dependabot-core) - Opens pull requests to update vulnerable or outdated dependencies, built into GitHub.
- [Dependency-Track](https://dependencytrack.org) - Self-hosted OWASP platform that analyzes SBOMs for vulnerable components and policy violations.
- [Grype](https://github.com/anchore/grype) - Runs locally to scan container images and filesystems for known vulnerabilities.
- [OpenSSF Scorecard](https://github.com/ossf/scorecard) - Checks open-source projects against security practices and scores each check.
- [OSV-Scanner](https://github.com/google/osv-scanner) - Scans project dependencies for known vulnerabilities using data from OSV.dev.
- [Renovate](https://github.com/renovatebot/renovate) - Opens pull requests to keep dependencies updated across many package managers.
- [Snyk](https://snyk.io) - Hosted platform that scans code, dependencies, containers, and AI agents for security issues.
- [Socket](https://socket.dev) - Hosted service that flags supply-chain risks in JavaScript, Python, and Go dependencies.
- [Syft](https://github.com/anchore/syft) - CLI tool and library that generates SBOMs from container images and filesystems.
- [Trivy](https://github.com/aquasecurity/trivy) - Scans containers, Kubernetes, repos, and clouds for vulnerabilities, misconfigurations, and secrets.

## Code scanning (SAST)

- [Bandit](https://github.com/PyCQA/bandit) - Finds common security issues in Python code.
- [Bearer](https://github.com/Bearer/bearer) - Static analysis tool that finds and prioritizes security and privacy risks in code.
- [Brakeman](https://brakemanscanner.org) - Static analysis security scanner for Ruby on Rails applications.
- [CodeQL](https://codeql.github.com) - Query-based code analysis engine behind GitHub code scanning, free for open source.
- [gosec](https://github.com/securego/gosec) - Inspects Go source code for security problems.
- [Opengrep](https://github.com/opengrep/opengrep) - Open-source static analysis engine that finds security issues in code.
- [Semgrep](https://semgrep.dev) - Scans source code with SAST, dependency, and secrets checks, with an open-source CLI.
- [SonarQube](https://www.sonarsource.com/products/sonarqube/) - Automates code quality and security reviews, self-hosted or as a cloud service.

## Web app testing & external scanning

- [Burp Suite](https://portswigger.net/burp) - Proxy-based toolkit for testing web apps you own, with a free Community Edition.
- [HoneyWarden](https://honeywarden.com) - Hosted service that scans your site from outside and monitors dependencies (by Corey).
- [MDN HTTP Observatory](https://developer.mozilla.org/en-US/observatory) - Hosted test of a site's HTTP security headers, such as CSP and HSTS.
- [Nikto](https://github.com/sullo/nikto) - Web server scanner that checks your own servers for risky files and outdated software.
- [Nuclei](https://github.com/projectdiscovery/nuclei) - Template-based vulnerability scanner for testing your own apps, APIs, and infrastructure.
- [SecurityHeaders](https://securityheaders.com) - Hosted check that grades a site's HTTP response security headers.
- [SSL Labs](https://www.ssllabs.com/ssltest/) - Hosted test of the TLS configuration of public web servers, from Qualys.
- [Strix](https://github.com/usestrix/strix) - Open-source AI pentesting agents for apps you own; runs locally with your LLM key.
- [testssl.sh](https://testssl.sh) - Command-line tool that checks a server's TLS/SSL configuration and ciphers.
- [ZAP](https://www.zaproxy.org) - Open-source web app scanner and proxy for testing apps you own.

## Identity, auth & access

- [authentik](https://goauthentik.io) - Open-source, self-hosted identity provider for SSO and application access.
- [Clerk](https://clerk.com) - Hosted authentication and user management with prebuilt UI for web and mobile apps.
- [Cloudflare One](https://www.cloudflare.com/sase/) - Hosted zero trust access and network security platform with a free plan.
- [Keycloak](https://www.keycloak.org) - Open-source, self-hosted identity and access management with single sign-on.
- [Ory](https://www.ory.com) - API-first identity and access management, available as a cloud service or self-hosted.
- [Passkeys.dev](https://passkeys.dev) - Developer documentation and tools for implementing passkeys.
- [Tailscale](https://tailscale.com) - Identity-based private network access between devices, servers, and cloud resources.
- [Teleport](https://goteleport.com) - Identity-based access to servers, databases, and Kubernetes for people and machines.
- [WorkOS](https://workos.com) - Hosted APIs for adding SSO, directory sync, and audit logs to your app.
- [Yubico](https://www.yubico.com) - Maker of YubiKey hardware security keys for two-factor authentication.

## Cloud & infrastructure

- [Checkov](https://www.checkov.io) - Scans infrastructure as code, container images, and open-source packages for misconfigurations.
- [CrowdSec](https://www.crowdsec.net) - Open-source security engine that blocks malicious IPs using log analysis and shared blocklists.
- [Fail2ban](https://github.com/fail2ban/fail2ban) - Daemon that bans hosts causing repeated authentication failures, based on log files.
- [Falco](https://falco.org) - Detects unexpected behavior in hosts, containers, and Kubernetes at runtime using rules.
- [kube-bench](https://github.com/aquasecurity/kube-bench) - Checks a Kubernetes deployment against the CIS Kubernetes Benchmark.
- [Kubescape](https://kubescape.io) - Open-source platform that scans Kubernetes clusters and manifests for security issues.
- [Lynis](https://cisofy.com/lynis/) - Open-source security auditing and hardening tool for Linux, macOS, and Unix systems.
- [Prowler](https://github.com/prowler-cloud/prowler) - Open-source security and compliance checks for AWS, Azure, GCP, Kubernetes, and more.
- [Steampipe](https://steampipe.io) - Queries cloud services, code, and logs with SQL, with open-source security benchmarks.

## CI/CD & GitHub Actions security

- [actionlint](https://github.com/rhysd/actionlint) - Static checker for GitHub Actions workflow files.
- [Allstar](https://github.com/ossf/allstar) - GitHub App that sets and enforces security policies across repositories.
- [Chainguard](https://www.chainguard.dev) - Hardened container images, language dependencies, and CI/CD actions, free to start.
- [GitHub artifact attestations](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations) - Records signed build provenance for artifacts built in GitHub Actions, verifiable by consumers.
- [pinact](https://github.com/suzuki-shunsuke/pinact) - CLI that pins versions of GitHub Actions and reusable workflows in workflow files.
- [poutine](https://github.com/boostsecurityio/poutine) - Supply-chain vulnerability scanner for CI/CD build pipelines.
- [Sigstore](https://www.sigstore.dev) - Open-source tools and public services for signing and verifying software artifacts.
- [SLSA](https://slsa.dev) - Framework of standards and controls to prevent tampering in software supply chains.
- [StepSecurity Harden-Runner](https://github.com/step-security/harden-runner) - Agent that monitors network, file, and process activity on GitHub Actions runners.
- [zizmor](https://github.com/zizmorcore/zizmor) - Static analysis tool that finds security issues in GitHub Actions workflows.

## AI agent, MCP & LLM security

- [Garak](https://github.com/NVIDIA/garak) - Open-source scanner that probes LLMs for weaknesses such as prompt injection and jailbreaks.
- [Lakera](https://www.lakera.ai) - Hosted API screening LLM inputs and outputs for prompt attacks, with a free tier.
- [LLM Guard](https://github.com/protectai/llm-guard) - Open-source scanners that sanitize and check LLM prompts and responses locally.
- [Model Context Protocol Security Project](https://github.com/ModelContextProtocol-Security) - Cloud Security Alliance project publishing MCP security guidance, audit tools, and vulnerability data.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - Open-source library for adding programmable safety and security controls to LLM apps.
- [OWASP GenAI Security Project](https://genai.owasp.org) - Free OWASP guidance and resources for securing generative AI and LLM applications.
- [promptfoo](https://www.promptfoo.dev) - Open-source CLI for testing and red teaming LLM apps, which runs locally.
- [PyRIT](https://github.com/Azure/PyRIT) - Open-source Python framework from Microsoft for identifying risks in generative AI systems.
- [skills.sh](https://www.skills.sh) - Directory of AI agent skills that shows third-party security audit results per skill.
- [Snyk Agent Scan](https://github.com/snyk/agent-scan) - Scans installed MCP servers and agent skills for prompt injection via Snyk's API.
- [Soloknuckle](https://github.com/z99wE/soloknuckle) - Open-source CLI and MCP server that runs locally to scan for committed secrets and intercept destructive agent commands.

## Compliance & trust (SOC 2, ISO)

- [Comp AI](https://github.com/trycompai/comp) - Open-source, self-hostable compliance platform for SOC 2, ISO 27001, HIPAA, and GDPR.
- [Probo](https://github.com/getprobo/probo) - Open-source compliance tooling for SOC 2, GDPR, and ISO 27001.

## Endpoint, email & phishing

- [dmarcian](https://dmarcian.com) - Hosted DMARC management for monitoring and enforcing email authentication on your domains.
- [Fleet](https://fleetdm.com) - Open-source device management, patching, and vulnerability reporting, cloud or self-hosted.
- [Have I Been Pwned](https://haveibeenpwned.com) - Searches breached records and alerts you when your email or domain appears.
- [Little Snitch](https://www.obdev.at/products/littlesnitch/) - Network monitor and application firewall for macOS that controls outgoing connections.
- [MXToolbox](https://mxtoolbox.com) - Online DNS and email checks for MX records, blacklists, and mail server configuration.
- [osquery](https://osquery.io) - Exposes operating system state as SQL tables for instrumentation and monitoring.
- [Proton](https://proton.me) - Encrypted email, VPN, cloud storage, and password manager, with a free account.
- [Santa](https://github.com/northpolesec/santa) - Binary and file access authorization system for macOS.

## Monitoring, detection & incident response

- [Better Stack](https://betterstack.com) - Hosted uptime monitoring, incident management, on-call, status pages, and logs.
- [Canarytokens](https://canarytokens.org) - Free tripwire tokens that alert you when someone accesses them.
- [Cloudflare WAF](https://www.cloudflare.com/products/waf/) - Hosted web application firewall that filters traffic at Cloudflare's edge.
- [Security Onion](https://securityonionsolutions.com) - Free and open platform for threat hunting, network security monitoring, and log management.
- [Sentry](https://sentry.io) - Hosted error tracking and performance monitoring, with a self-hosted option.
- [Suricata](https://suricata.io) - Open-source network intrusion detection, prevention, and security monitoring engine.
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) - Self-hosted uptime monitoring tool.
- [Velociraptor](https://github.com/Velocidex/velociraptor) - Endpoint visibility and collection tool that queries host state with VQL.
- [Wazuh](https://wazuh.com) - Free, open-source XDR and SIEM platform for endpoints and cloud workloads.

## Checklists & references

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) - Consensus configuration guides for hardening operating systems, cloud services, and software.
- [CISA Cyber Essentials](https://www.cisa.gov/resources-tools/resources/cyber-essentials) - Guide for small business leaders on where to start with cybersecurity practices.
- [MITRE ATT&CK](https://attack.mitre.org) - Public knowledge base of adversary tactics and techniques from real-world observations.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) - NIST guidance for understanding and managing cybersecurity risk.
- [OWASP ASVS](https://asvs.owasp.org) - Framework of security requirements for designing, building, and testing web applications.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org) - Concise guides on specific application security topics.
- [OWASP Top 10](https://owasp.org/projects/top-ten) - Awareness document listing the top security risks to web applications.

## Disclosure

Entries marked "(by Corey)" are Corey Haines' own products. There are no affiliate, referral, or tracking links anywhere in this list. Listings cannot be bought, and placement within each category is alphabetical.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) before opening a pull request.

---

Maintained by [Corey Haines](https://corey.co).
