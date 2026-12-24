# Hi, I'm Mohammed 👋

**DevOps · Cloud security · AI automation** | Bengaluru, India

I build automated, secure cloud delivery and AI tools that work on real data, and I'm always learning (and sharing what I learn).

## What I work on

| | Focus | Tools |
|---|---|---|
| ⚙️ **DevOps** | CI/CD, infrastructure as code, containers, monitoring | Azure, Terraform, Docker, Kubernetes, GitHub Actions, Azure DevOps, Prometheus, Grafana |
| 🛡️ **Security** | Pipeline and cloud security, ethical hacking | EC-Council CCSE · CEH v12 · CHFI, GitHub Actions hardening, OIDC, least privilege |
| 🤖 **AI automation** | Assistants over your own documents, LLM apps | Azure OpenAI, LangChain, Claude, RAG, Python |

## Platform & SRE projects

Each one has tests, hardened CI (SHA-pinned actions, least-privilege tokens) and a README that says what is and isn't verified.

| Project | What it shows |
|---|---|
| [**slo-as-code**](https://github.com/Aleem8088/slo-as-code) | SLOs in YAML → Prometheus multi-window burn-rate alerts and Grafana dashboards; the alerts themselves are unit-tested with promtool |
| [**progressive-delivery-canary**](https://github.com/Aleem8088/progressive-delivery-canary) | Argo Rollouts canary gated on Prometheus success rate and p95; on kind, a good version is promoted and a bad one is aborted automatically |
| [**gitops-platform-blueprint**](https://github.com/Aleem8088/gitops-platform-blueprint) | Argo CD app-of-apps for a whole platform: pinned add-ons, Kyverno policies, team namespaces, PR-based dev → staging → prod promotion |
| [**terraform-azure-aks-landing-zone**](https://github.com/Aleem8088/terraform-azure-aks-landing-zone) | Terraform modules for a private, locked-down AKS platform; `terraform test` with mocked providers, checkov, OIDC plan and approval-gated apply |
| [**otel-observability-stack**](https://github.com/Aleem8088/otel-observability-stack) | OpenTelemetry metrics, logs and traces, correlated in Grafana (Prometheus, Loki, Tempo), with tail sampling, SLO alerts and runbooks |
| [**preview-env-operator**](https://github.com/Aleem8088/preview-env-operator) | Kubernetes operator in Go: a quota- and NetworkPolicy-fenced preview environment per pull request, deleted when its TTL expires |
| [**policy-guardrails**](https://github.com/Aleem8088/policy-guardrails) | OPA/Rego policies for Kubernetes, Terraform plans, Dockerfiles and GitHub Actions, with expiring waivers, SARIF and a reusable Action |
| [**golden-path-service-template**](https://github.com/Aleem8088/golden-path-service-template) | Copier template that scaffolds a service with Helm chart, hardened CI, SBOM, SLOs and a runbook; every variant is built and deployed in CI |
| [**incident-autopilot**](https://github.com/Aleem8088/incident-autopilot) | Alertmanager → incidents with a timeline, guarded runbook auto-remediation (dry-run, allowlist, cooldowns, approvals) and postmortem drafts |
| [**kube-rightsizer**](https://github.com/Aleem8088/kube-rightsizer) | Go CLI that compares real CPU/memory usage from Prometheus with Kubernetes requests and recommends right-sized values with estimated savings |

## More projects

| Project | What it shows |
|---|---|
| [**two-click-release-demo**](https://github.com/Aleem8088/two-click-release-demo) | CI/CD: test → build → staging → one-click approval → production, with OIDC (no stored cloud secrets) and rollback |
| [**pipeline-security-lab**](https://github.com/Aleem8088/pipeline-security-lab) | I attacked my own GitHub Actions pipeline, then hardened it one commit at a time (work in progress, dummy secrets only) |
| [**rag-chatbot-demo**](https://github.com/Aleem8088/rag-chatbot-demo) | Document Q&A with validated citations and an honest "not found"; tests and an eval included |
| [**system-design-daily**](https://github.com/Aleem8088/system-design-daily) | One small system design project a day: diagram, code, trade-offs |
| [**DevOps & DevSecOps projects**](https://github.com/Aleem8088/-DevOps-DevSecOps-Projects-Repository) | Hands-on DevOps / DevSecOps learning log |
| [**CodeAlpha network sniffer**](https://github.com/Aleem8088/CodeAlpha_Basic_Network_Sniffer) | Python packet sniffer from a cybersecurity internship |

> All demos are built from scratch with sample data. No client or employer code.

## Certifications

| Field | Certifications |
|---|---|
| **Security** (EC-Council) | Certified Cloud Security Engineer (CCSE) · Certified Ethical Hacker (CEH v12) · Computer Hacking Forensic Investigator (CHFI) · Certified Network Defender (CND) |
| **Cloud** (Oracle) | OCI 2025 Certified DevOps Professional · Certified Generative AI Professional · Certified AI Foundations Associate |
| **AI engineering** (Anthropic) | Claude Certified Architect: [Professional](https://www.credly.com/badges/6d6a6b31-9880-4339-b659-25c1b6424ccf) and [Foundations](https://www.credly.com/badges/ffca1144-3f4a-4f42-916e-a59c04145d46) · Claude Certified Developer: [Professional](https://www.credly.com/badges/9f7f3d0a-f166-4d92-bdeb-d97a303b854d) and [Foundations](https://www.credly.com/badges/6f204e3c-0179-4c78-8bfc-d4dd9df39fd1) · Claude Certified Associate: [Foundations](https://www.credly.com/badges/4f5f6f40-edf1-4020-bcd1-54cfb3fc3343) · [All badges on Credly](https://www.credly.com/users/mohammed-aleemullah.d47a6f14) |

Courses: Building with the Claude API, Claude in Amazon Bedrock, Claude on Google Cloud (Anthropic); Containers, Kubernetes and OpenShift (Cognitive Class).

## Currently

Learning and writing about securing CI/CD pipelines and building reliable LLM apps.

## Say hello

Open to select small projects in DevOps, cloud security and AI automation. [Contra profile](https://contra.com/mohammed_aleemullah_zgr1gty4)
