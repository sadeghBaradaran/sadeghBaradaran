<div align="center">

# Hi, I'm Sadegh

### DevOps & Cloud Platform Engineer

**I run production Kubernetes, on AWS and on-prem.**

`Kubernetes` · `AWS` · `Terraform` · `GitOps`

<a href="https://github.com/sadeghBaradaran">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&center=true&vCenter=true&width=600&lines=DevOps+%26+Cloud+Engineer;Infrastructure+as+Code+with+Terraform;Kubernetes+%C2%B7+Docker+%C2%B7+Ansible;Observability+with+Prometheus" alt="DevOps & Cloud Engineer. Infrastructure as Code with Terraform. Kubernetes, Docker, Ansible. Observability with Prometheus."/>
</a>

</div>

I build and operate platforms for telecom and digital-advertising companies: leading a migration of **25+ services to AWS** (EKS, Terraform, GitHub Actions with OIDC), running hybrid **K3s clusters** and a multi-tenant data platform.

## 👤 About me

- I build and automate cloud infrastructure: **Terraform** on AWS, **Kubernetes** workloads, and **Ansible** for configuration.
- I care about reproducible environments: remote state, dev/staging/prod parity, and local AWS testing with **LocalStack**.
- I run monitoring with **Prometheus**, exporters, and Alertmanager.
- Currently exploring: agentic workflows and AI-assisted DevOps.

## 📈 Impact

| | |
| --- | --- |
| **25+** services | migrated from self-hosted tooling to AWS without a deploy freeze |
| **3 days → 1 day** | deployment time after standardizing GitOps with Helm and Argo CD |
| **10+** environments | production and staging K3s platforms for telecom customers |
| **20** nodes | across three on-prem K3s clusters, alongside AWS |

## 🧭 How I work

- **GitOps as the delivery path**: a shared Helm chart and Argo CD (App of Apps, ApplicationSets, Image Updater), so every service deploys from Git.
- **No long-lived keys**: CI reaches AWS through GitHub OIDC, workloads get least-privilege roles through EKS Pod Identity, and secrets come from Secrets Manager or Vault via External Secrets.
- **Infrastructure you can rebuild**: Terraform with encrypted, locked remote state, and Ansible for highly available K3s, so a new environment is a repeatable run.
- **Observability as code**: Grafana dashboards and alert packs shipped through Helm and ConfigMaps, with redundant rules cut to reduce noise.

## 🛠️ Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=aws,terraform,kubernetes,docker,ansible,prometheus,grafana,linux,bash,githubactions,postgres,redis,java&perline=13" alt="Tech stack: AWS, Terraform, Kubernetes, Docker, Ansible, Prometheus, Grafana, Linux, Bash, GitHub Actions, PostgreSQL, Redis, Java"/>
</p>

| Area | Tools |
| --- | --- |
| Containers & orchestration | Kubernetes, K3s, EKS, Docker, Helm |
| CI/CD & GitOps | GitHub Actions, GitLab CI, Argo CD, Harbor |
| Cloud & IaC | AWS (EKS, VPC, IAM/OIDC, RDS, Lambda, CloudFront), Terraform, Ansible |
| Security & identity | HashiCorp Vault, External Secrets Operator, Authentik (SSO, RBAC) |
| Observability | Prometheus, Grafana, Loki, Alertmanager, OpenTelemetry, ELK |
| Networking | NGINX Ingress, Traefik, MetalLB, CoreDNS, ExternalDNS, AWS ALB |
| Data & messaging | Kafka (Strimzi), PostgreSQL, Redis, MinIO, Dremio, Spark |
| Scripting & AI tooling | Python, Bash, Ollama, n8n, MCP |

## 🚀 Projects

- **GitOps platform on EKS**: Terraform-provisioned EKS, Argo CD and Helm for dev and prod.
- **CI/CD with security gates**: GitHub Actions, Trivy scans, cosign signing, ECR, automatic Argo CD bumps.
- **Observability stack**: Prometheus, Grafana, Loki and OpenTelemetry with SLO dashboards and a runbook.
- **Incident and cost write-up**: break the platform on purpose, then publish the postmortem and an Infracost breakdown.

## 📫 Get in touch

Open to remote roles and relocation within Europe.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sadeq--baradaran-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sadeq-baradaran)
[![Email](https://img.shields.io/badge/Email-sadegh.baradaran.dev%40gmail.com-0f766e?style=flat&logo=gmail&logoColor=white)](mailto:sadegh.baradaran.dev@gmail.com)
