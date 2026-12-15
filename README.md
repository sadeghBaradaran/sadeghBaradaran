<div align="center">

# Hi, I'm Sadegh

**DevOps & Cloud Platform Engineer**

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&center=true&vCenter=true&width=600&lines=DevOps+%26+Cloud+Engineer;Infrastructure+as+Code+with+Terraform;Kubernetes+%C2%B7+Docker+%C2%B7+Ansible;Observability+with+Prometheus" alt="DevOps & Cloud Engineer. Infrastructure as Code with Terraform. Kubernetes, Docker, Ansible. Observability with Prometheus."/>
</p>

Open to remote roles and relocation within Europe

[Portfolio](https://sadeghbaradaran.github.io/) · [LinkedIn](https://www.linkedin.com/in/sadeq-baradaran) · [Email](mailto:sadegh.baradaran.dev@gmail.com)

</div>

I run Kubernetes on AWS and on-premises for telecom and digital advertising companies. At VOX Solutions, I led the move from GitLab CI to GitHub Actions for **25+ services** while teams kept deploying.

## Production work

- **Delivery.** I cut deployment time from about **3 days to 1** by standardizing releases with a shared Helm chart and Argo CD.
- **Kubernetes operations.** I operate **20 nodes across 3 on-premises K3s clusters** for a data platform serving **8 telecom operators**. I use Ansible to automate cluster setup and monitoring.
- **AWS access.** I replaced long-lived AWS keys with GitHub Actions OIDC for CI and EKS Pod Identity for workloads.

[Walk through the delivery pipeline from a Git commit to Amazon EKS](https://sadeghbaradaran.github.io/#pipeline)

## Public projects

### [GitOps on Amazon EKS](https://github.com/sadeghBaradaran/eks-gitops-platform)

I use Terraform to provision EKS and install Argo CD. Argo CD then deploys Pulse, a Go service, from a Helm chart and automatically corrects configuration drift. You can try the same GitOps workflow locally with kind, without an AWS account.

[View the architecture](https://github.com/sadeghBaradaran/eks-gitops-platform#architecture) · [Read the design decisions](https://github.com/sadeghBaradaran/eks-gitops-platform#design-decisions)

### [Reusable AWS infrastructure with Terraform](https://github.com/sadeghBaradaran/terraform-iac-stack)

I split networking, compute, storage and access control into reusable modules. Development, staging and production share the same infrastructure code, with separate settings for each environment.

[See how the modules fit together](https://github.com/sadeghBaradaran/terraform-iac-stack/blob/main/main.tf) · [Compare environments](https://github.com/sadeghBaradaran/terraform-iac-stack/tree/main/environments)
