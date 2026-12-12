# Jason Achkar Diab

**Software Developer | AI Security · Cloud Security · DevSecOps · Application Security**

I build security tools and work on the infrastructure, identities and CI/CD systems that engineering teams depend on.

At **Genetec**, I work on the Software Configuration Management & Tools (SCMT) team within Engineering Effectiveness and serve as my team's **Security Champion**. My work includes securing developer platforms, managing access and service identities, administering enterprise AI tools, and automating infrastructure and delivery controls.

Outside work, I build security products and publish hands-on research. I'm particularly interested in how AI agents use credentials and tools, how cloud misconfigurations combine into attack paths, and how to test whether security controls actually work.

- **M.S. in Cybersecurity**, Georgia Institute of Technology — in progress, Information Security specialization
- **Bachelor of Computer Science**, Concordia University
- **Montréal, Canada** · English, French and Arabic

[Portfolio](https://jasonachkardiab.com) · [LinkedIn](https://www.linkedin.com/in/jason-achkar-diab) · [Security Research](https://docs.jasonachkardiab.com/) · [Email](mailto:jasonachkardiab@gmail.com)

---

## Featured projects

| Project | What it does | Explore |
| :--- | :--- | :--- |
| **ModelFence** | AI agent security, tool permissions, data flows and runtime telemetry | [Website](https://modelfence.ca) · [Docs](https://docs.modelfence.ca) |
| **SecureObs** | Application and cloud security, automated scanning, attack-path analysis and CI/CD controls | [Website](https://secureobs.com) · [Docs](https://docs.secureobs.com) |
| **LASA** | Local Linux attack surface and privilege analysis | [Source](https://github.com/jasonachkar/lasa) · [Docs](https://lasa.secureobs.com) |
| **Cybersecurity Writeups** | Reproducible security research, technical labs and vulnerability studies | [Source](https://github.com/jasonachkar/cybersecurity-writeups) · [Research site](https://docs.jasonachkardiab.com/) |

### ModelFence — AI agent security

[Product website](https://modelfence.ca) · [Documentation](https://docs.modelfence.ca)

An AI security platform I built to answer three questions: **What AI agents and tools are in use? What can they access? Where does their data go?**

As companies adopt coding assistants, Model Context Protocol (MCP) servers and automated agents, those tools inherit real permissions. ModelFence discovers and analyzes those permissions so security teams can identify risky configurations and investigate observed activity.

- **AI inventory and access mapping:** discovers agents, MCP servers, tools, models and identities from repositories, cloud AI configurations and runtime telemetry. Maps their permissions and data destinations in a graph.
- **Security assessments:** 111 detection rules across 14 rule families in the November 2026 catalog, covering excessive agency, prompt injection, insecure tool use, data leakage, AI supply-chain risks and cloud AI configuration. Rules are mapped to OWASP Top 10 for LLM Applications and MITRE ATLAS.
- **Developer and cloud integrations:** analyzes GitHub Actions, Azure DevOps, GitLab and coding-agent configurations, with discovery integrations for Azure AI, AWS Bedrock and Google Vertex AI.
- **Active testing:** implements authorized, request-budgeted prompt-injection assessments and MCP authentication checks. Distinguishes configured permissions from observed or verified behavior.
- **AI security telemetry:** ingests OpenTelemetry traces and logs to track agent and tool activity and identify new data destinations. Limits collected attributes and disables prompt-body capture by default.
- **Platform security:** server-side authorization, tenant isolation through PostgreSQL row-level security, OAuth/OIDC authentication and audit logging.
- **AI-assisted investigation:** built a QA workflow that uses a model to propose bug fixes, independently reproduces failures, tests patches in a separate copy and rejects changes to protected tests or workflows.

ModelFence focuses on discovery, assessment and monitoring; it is not an inline enforcement gateway.

**Stack:** C# · ASP.NET Core 10 · Angular · PostgreSQL · Node.js · OpenTelemetry · Docker · Azure Container Apps · Terraform

### SecureObs — Application and cloud security

[Product website](https://secureobs.com) · [Documentation](https://docs.secureobs.com)

A multi-tenant security platform I built to automate security scanning, centralize vulnerability management and help developers understand which infrastructure risks to fix first.

- **Automated repository onboarding:** generates CI/CD pipelines for GitHub Actions and Azure DevOps. A versioned Docker image runs up to seven configurable scanners without requiring pipeline edits every time a scanner changes.
- **Security scanning:** integrates Semgrep, Gitleaks, Trivy, Bandit, ESLint security rules, OSV-Scanner and Checkov for source code, dependencies, secrets, containers and infrastructure as code. Normalizes results into a common finding format, deduplicates recurring and overlapping issues, and supports triage and SARIF export.
- **Release protection:** configurable security gates fail builds when blocking findings remain. Pull request comments surface findings directly in the developer workflow.
- **Cloud attack-path analysis:** parses Terraform configurations and sanitized plan topology into a resource graph. Connects network exposure, identity permissions and sensitive services to rank potential Azure attack paths. Managed analysis runs in a short-lived isolated container without customer cloud credentials.
- **ControlProof:** examines GitHub workflow dependencies, triggers, token permissions and branch policies to identify whether required checks or deployment controls could be bypassed. Azure DevOps support currently focuses on configuration discovery.
- **Secure SaaS architecture:** application-level tenant authorization backed by database row-level security, scoped and revocable API credentials, audit logs, Azure managed identities, Key Vault and private networking.
- **Integration and verification:** connects ModelFence findings to SecureObs through an account-authorized integration. End-to-end canary tooling checks that scanner findings reach the API and blocking findings fail builds as expected.

**Stack:** C# · ASP.NET Core 10 · Angular · Python · Go · PostgreSQL · Docker · Azure · Terraform

### LASA — Linux Attack Surface Analyzer

[GitHub repository](https://github.com/jasonachkar/lasa) · [Documentation](https://lasa.secureobs.com)

An open-source, read-only Linux security scanner written in Go. I built LASA because an isolated configuration finding often tells only part of the story: a network listener, a privileged process and weak isolation can be far more significant when they occur together.

- Collects process, network, filesystem, mount and namespace metadata and correlates it into conditional risk scenarios.
- Detects potentially exposed privileged services, dangerous Linux capabilities, weak process isolation, writable sensitive paths and risky container configurations.
- Evaluates evidence before assigning findings; missing permissions or unavailable data remain unknown rather than being reported as safe.
- Supports local scanning, scheduled scans, report comparison, and JSON, SARIF and HTML output. Runs without a cloud service and does not collect process arguments or environments.
- Includes automated tests, fuzzing and an optional eBPF sensor; privileged sensor and deployment coverage remain subject to the documented verification limits.

**Stack:** Go · Linux · C/eBPF · CLI tooling

### Cybersecurity Writeups — Research and hands-on labs

[GitHub repository](https://github.com/jasonachkar/cybersecurity-writeups) · [Research website](https://docs.jasonachkardiab.com/)

My public research collection covers AI security, cloud IAM, application security, Linux and container security, detection engineering and secure CI/CD. I publish runnable experiments, explain the controls I implemented, and document what the results do and do not establish.

| Research | What I built and tested |
| :--- | :--- |
| [AI agent and MCP authorization](https://github.com/jasonachkar/cybersecurity-writeups/blob/main/ai-security/mcp-tool-authorization-lab.md) | A tool authorization gateway with scoped identities, tool allowlists, human approvals and audit logging. Tested 31 proposed calls across 16 scenarios using a deterministic stand-in for a compromised agent. |
| [Docker hardening](https://github.com/jasonachkar/cybersecurity-writeups/tree/main/labs/docker-security) | Compared insecure and hardened containers using runtime assertions, a seccomp profile derived from system-call traces, SBOMs and image signing. Reduced executables from 86 to 10 in the hardened example. |
| [Kubernetes security](https://github.com/jasonachkar/cybersecurity-writeups/tree/main/labs/kubernetes-security) | Built and tested workload RBAC, admission policies and default-deny network policies on a local cluster. Compared PSA, CEL validation, Kyverno and OPA. |
| [Linux detection engineering](https://github.com/jasonachkar/cybersecurity-writeups/blob/main/linux-security/host-telemetry-detection-lab.md) | Implemented nine SQL detection rules, tested against 855 labeled synthetic events, and cross-checked selected behaviors with real system-call traces. |
| [Vulnerability research](https://github.com/jasonachkar/cybersecurity-writeups/tree/main/vulnerability-research) | Paired vulnerable and remediated implementations for MCP tool SSRF, multi-tenant broken object-level authorization and CI/CD identity risks on controlled targets. |

---

## Technical focus

| Area | Technologies and practices |
| :--- | :--- |
| **AI security** | Agent identity, MCP tool authorization, prompt injection, data leakage, guardrails, AI developer tool governance, OpenTelemetry, OWASP LLM Top 10, MITRE ATLAS |
| **Cloud and identity** | Azure, AWS Bedrock, Google Vertex AI, Microsoft Entra ID, OAuth/OIDC, workload identities, RBAC, Key Vault, private networking, Terraform |
| **DevSecOps** | Azure DevOps Server and Services, GitHub Actions, GitLab CI, security gates, SAST, DAST, SCA, secrets and IaC scanning, policy as code |
| **Application security** | API authorization, multi-tenant isolation, PostgreSQL row-level security, threat modeling, STRIDE, secure code review, OWASP Top 10 |
| **Linux and containers** | Docker, Kubernetes, Linux capabilities, seccomp, network policies, SBOMs, image signing |
| **Detection and response** | Microsoft Sentinel, KQL, MITRE ATT&CK, security telemetry, log analysis |
| **Development** | C#/.NET, Go, Python, TypeScript, Angular, Node.js, PowerShell, Bash, SQL |

## Education and credentials

- Georgia Institute of Technology — M.S. Cybersecurity (in progress)
- Concordia University — Bachelor of Computer Science
- CompTIA Security+
- Microsoft Certified: Azure Fundamentals (AZ-900)
- Google Cybersecurity Professional Certificate
- TryHackMe: AI Security

## Connect

I'm interested in AI security, cloud security, DevSecOps and application security roles where I can build and improve technical security controls.

[Portfolio](https://jasonachkardiab.com) · [LinkedIn](https://www.linkedin.com/in/jason-achkar-diab) · [Email](mailto:jasonachkardiab@gmail.com)
