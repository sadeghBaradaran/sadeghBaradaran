<div align="center">

# Hi, I'm Sadegh

**DevOps & Cloud Platform Engineer**

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&center=true&vCenter=true&width=600&lines=DevOps+%26+Cloud+Engineer;Infrastructure+as+Code+with+Terraform;Kubernetes+%C2%B7+Docker+%C2%B7+Ansible;Observability+with+Prometheus" alt="DevOps & Cloud Engineer. Infrastructure as Code with Terraform. Kubernetes, Docker, Ansible. Observability with Prometheus."/>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,kubernetes,terraform,docker,ansible,githubactions,prometheus,grafana,linux,bash&amp;perline=10" alt="AWS, Kubernetes, Terraform, Docker, Ansible, GitHub Actions, Prometheus, Grafana, Linux, Bash" />
</p>

[![Portfolio](https://img.shields.io/badge/Portfolio-24292f?style=flat&logo=github&logoColor=white)](https://sadeghbaradaran.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sadeq--baradaran-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sadeq-baradaran)
[![Email Sadegh](https://img.shields.io/badge/Email-sadegh.baradaran.dev%40gmail.com-0f766e?style=flat&logo=gmail&logoColor=white)](mailto:sadegh.baradaran.dev@gmail.com)

</div>

I build and operate production Kubernetes platforms across AWS and on-premises infrastructure for telecom and digital advertising companies. At VOX Solutions, I lead the migration to AWS and operate a multi-tenant data platform serving **8 telecom operators**.

## 📈 Production impact

| Result | What I did |
| --- | --- |
| **25+ services** | I led the move from GitLab CI to GitHub Actions while teams kept deploying. |
| **~3 days → 1 day** | I reduced deployment time by standardizing releases with a shared Helm chart and Argo CD. |
| **10+ environments** | I operated production and staging K3s environments for telecom customers. |
| **20 nodes** | I manage three on-premises K3s clusters for the data platform. |

## 🧭 How I build and run platforms

- **GitOps.** I use Argo CD ApplicationSets to deploy services across environments and keep environment-specific settings in Git.
- **Security.** I replaced long-lived AWS credentials with GitHub Actions OIDC and EKS Pod Identity, separating CI access from workload permissions. I manage secrets through AWS Secrets Manager, Vault and External Secrets.
- **Infrastructure.** I automate infrastructure provisioning with Terraform and Ansible so teams can consistently rebuild development, staging and production environments.
- **Observability.** I ship Grafana dashboards and Prometheus alert rules through Helm and ConfigMaps. I consolidated overlapping rules to reduce alert noise.

[Walk through the delivery pipeline from a Git commit to Amazon EKS](https://sadeghbaradaran.github.io/#pipeline)

## 🚀 Featured projects

### [GitOps on Amazon EKS](https://github.com/sadeghBaradaran/eks-gitops-platform)

I use Terraform to provision EKS and install Argo CD. Argo CD then deploys Pulse, a Go service, from a Helm chart and automatically corrects configuration drift. You can try the same GitOps workflow locally with kind, without an AWS account.

[View the architecture](https://github.com/sadeghBaradaran/eks-gitops-platform#architecture) · [Read the design decisions](https://github.com/sadeghBaradaran/eks-gitops-platform#design-decisions)

### [Reusable AWS infrastructure with Terraform](https://github.com/sadeghBaradaran/terraform-iac-stack)

I built reusable Terraform modules for AWS networking, compute, storage and IAM. Development, staging and production share the same infrastructure definitions while maintaining separate configurations.

[See how the modules fit together](https://github.com/sadeghBaradaran/terraform-iac-stack/blob/main/main.tf) · [Compare environments](https://github.com/sadeghBaradaran/terraform-iac-stack/tree/main/environments)

## 🛠️ Full technology stack

| Area | Tools |
| --- | --- |
| Containers & orchestration | Kubernetes, K3s, EKS, Docker, Helm |
| CI/CD & GitOps | GitHub Actions, GitLab CI, Argo CD, Harbor |
| Cloud & infrastructure | AWS (EKS, VPC, IAM, RDS, Lambda, CloudFront), Terraform, Ansible, LocalStack |
| Security & identity | OIDC, EKS Pod Identity, AWS Secrets Manager, HashiCorp Vault, External Secrets Operator, Authentik (SSO, RBAC) |
| Observability | Prometheus, Grafana, Loki, Alertmanager, OpenTelemetry, ELK |
| Networking | NGINX Ingress, Traefik, MetalLB, CoreDNS, ExternalDNS, AWS ALB |
| Data & messaging | Kafka (Strimzi), PostgreSQL, Redis, MinIO, Dremio, Spark |
| Scripting & AI tooling | Python, Bash, Ollama, n8n, MCP |

## 📫 Get in touch

I'm open to remote roles and relocation within Europe. [Email me](mailto:sadegh.baradaran.dev@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/sadeq-baradaran).
