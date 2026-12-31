# Jason Achkar Diab

**Software Developer · Security Champion · AI Security · Cloud Security · DevSecOps**

I build security products that help developers understand what their systems can access, where vulnerabilities exist, and whether their security controls actually work.

At **Genetec**, I work on developer platform security, access governance, infrastructure automation and CI/CD. I'm also my team's Security Champion and an **M.S. Cybersecurity student at Georgia Tech**.

[Portfolio](https://jasonachkardiab.com) · [LinkedIn](https://www.linkedin.com/in/jason-achkar-diab) · [Research](https://docs.jasonachkardiab.com/) · [Email](mailto:jasonachkardiab@gmail.com)

---

## Security products & research

| [ModelFence](https://modelfence.ca) | [SecureObs](https://secureobs.com) |
| :--- | :--- |
| [![ModelFence website with an illustrative AI access graph](./modelfence.webp)](https://modelfence.ca) | [![SecureObs website with an illustrative security scan](./secureobs.webp)](https://secureobs.com) |
| AI agent security · **111 detection rules** | Application and cloud security · **7 integrated scanners** |
| [Website](https://modelfence.ca) · [Documentation](https://docs.modelfence.ca) | [Website](https://secureobs.com) · [Documentation](https://docs.secureobs.com) |
| **[LASA](https://lasa.secureobs.com)** | **[Cybersecurity Writeups](https://docs.jasonachkardiab.com/)** |
| [![LASA documentation with a sample terminal scan](./lasa.webp)](https://lasa.secureobs.com) | [![Cybersecurity Writeups research website](./cybersecurity-writeups.webp)](https://docs.jasonachkardiab.com/) |
| Linux attack surface analysis · Open source | Security experiments · Runnable labs and source code |
| [Source](https://github.com/jasonachkar/lasa) · [Documentation](https://lasa.secureobs.com) | [Source](https://github.com/jasonachkar/cybersecurity-writeups) · [Research site](https://docs.jasonachkardiab.com/) |

### ModelFence — AI agent security

What can an AI agent access, and how do you know? I built ModelFence to discover AI agents, MCP servers, tools, models and identities, then map their permissions and data flows.

- Built **111 detection rules across 14 rule families** (November 2026 catalog) covering excessive agency, prompt injection, insecure tool use, data leakage and AI supply-chain risks, mapped to OWASP LLM Top 10 and MITRE ATLAS.
- Analyze coding-agent configurations and CI pipelines across GitHub, Azure DevOps and GitLab, with cloud AI discovery integrations for Azure AI, AWS Bedrock and Google Vertex AI.
- Built authorized prompt-injection assessments and MCP authentication checks, plus OpenTelemetry ingestion that tracks agent activity and new data destinations without collecting prompt bodies by default.
- Developed an AI-assisted QA workflow that reproduces bugs independently, tests proposed patches in a separate copy and rejects fixes that alter protected tests or workflows.
- Enforced tenant isolation through server-side authorization and PostgreSQL row-level security, with OAuth/OIDC, scoped access and audit logging.

**Stack:** .NET 10, Angular, PostgreSQL, Node.js, OpenTelemetry, Docker, Azure, Terraform

### SecureObs — Application and cloud security

I built SecureObs to automate security scanning across repositories and help teams understand how individual infrastructure misconfigurations can combine into an attack path.

- Generates GitHub Actions and Azure DevOps pipelines that run up to **seven scanners** for source code, dependencies, secrets, containers and IaC. Findings flow into a central dashboard for deduplication and triage; blocking issues fail the build.
- Parses Terraform configurations and sanitized plans into a graph of network exposure, identities and sensitive Azure resources. Managed analysis runs in short-lived containers without customer cloud credentials.
- Built **ControlProof** to examine GitHub workflow dependencies, token permissions and branch policies for potential ways to bypass release security checks.
- Designed tenant isolation at both application and database layers, scoped revocable API credentials, audit logs, managed identities, Key Vault and private networking.
- Connected ModelFence through an account-authorized integration and built end-to-end canaries to validate scan ingestion and build-gate behavior.

**Stack:** .NET 10, Angular, Python, Go, PostgreSQL, Docker, Azure, Terraform

### LASA — Linux Attack Surface Analyzer

A read-only Go scanner that correlates processes, network listeners, filesystem permissions, capabilities and namespaces to identify risks that isolated configuration checks miss.

- Detects potentially exposed privileged services, weak container isolation, dangerous capabilities and writable sensitive files.
- Runs locally without cloud services, supports scan comparison and reports, and includes automated tests, fuzzing and an optional eBPF sensor. Missing evidence is reported as unknown; privileged sensor coverage has documented verification limits.

**Stack:** Go, Linux, C/eBPF

### Cybersecurity Writeups — Selected research

I publish runnable experiments with source code, test results and known limitations. These are a few examples:

| Experiment | Recorded results |
| :--- | :--- |
| [MCP tool authorization](https://github.com/jasonachkar/cybersecurity-writeups/blob/main/ai-security/mcp-tool-authorization-lab.md) | **31 calls across 16 scenarios** against a simulated compromised agent; scoped permissions and approval gates. |
| [Docker hardening](https://github.com/jasonachkar/cybersecurity-writeups/tree/main/labs/docker-security) | **86 → 10 executables** in the hardened example; 85/85 runtime assertions in a recorded test. |
| [Kubernetes security](https://github.com/jasonachkar/cybersecurity-writeups/tree/main/labs/kubernetes-security) | **83/83 assertions** in a local cluster run covering RBAC, admission and network policy. |
| [Linux detection engineering](https://github.com/jasonachkar/cybersecurity-writeups/blob/main/linux-security/host-telemetry-detection-lab.md) | Nine detection rules tested against 855 labeled synthetic events and selected real system-call traces. |
| [Vulnerability research](https://github.com/jasonachkar/cybersecurity-writeups/tree/main/vulnerability-research) | Vulnerable and remediated implementations of MCP SSRF, multi-tenant BOLA and CI/CD identity risks. |

---

## Development & roadmap

[Security Engineering Roadmap](https://github.com/users/jasonachkar/projects/9) · Integration work, release milestones and verification across all four projects.

| Project | Planning and evidence | Published work |
| --- | --- | --- |
| LASA | [Project board](https://github.com/users/jasonachkar/projects/7) · [Implementation history](https://github.com/jasonachkar/lasa/issues/90) | [Releases](https://github.com/jasonachkar/lasa/releases) |
| Cybersecurity Writeups | [Research board](https://github.com/users/jasonachkar/projects/8) · [Lab history](https://github.com/jasonachkar/cybersecurity-writeups/issues/37) | [Articles and labs](https://docs.jasonachkardiab.com) |

## Technical focus

| Area | Tools and practices |
| :--- | :--- |
| AI security | Agent identity, MCP, prompt injection, guardrails, AI telemetry, OWASP LLM Top 10, MITRE ATLAS |
| Cloud and identity | Azure, AWS Bedrock, Vertex AI, Entra ID, OAuth/OIDC, workload identities, Terraform, Key Vault |
| DevSecOps and AppSec | Azure DevOps, GitHub Actions, SAST, DAST, SCA, IaC scanning, policy as code, API authorization, threat modeling |
| Systems and detection | Linux, Docker, Kubernetes, seccomp, eBPF, Sentinel, KQL, OpenTelemetry |
| Development | C#/.NET, Go, Python, TypeScript, Angular, Node.js, PowerShell, SQL |

## Education & credentials

- **Georgia Institute of Technology** — M.S. Cybersecurity, Information Security (in progress)
- **Concordia University** — Bachelor of Computer Science
- CompTIA Security+ · Microsoft AZ-900 · Google Cybersecurity Professional Certificate · TryHackMe: AI Security

Montréal, Canada · English, French, Arabic
