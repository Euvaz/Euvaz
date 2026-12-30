# Virgil Lopez

Site reliability and platform engineer in Gallatin, TN.
I build, automate, and operate production services, mostly on Microsoft Azure.

## What I work on

- **Reliability:** Service level objectives, alerting, root cause analysis, and blameless postmortems
- **Platforms:** Azure environments managed with Terraform, with least-privilege access and keyless deployments
- **Services:** Event-driven integrations in Rust and TypeScript, with retries and duplicate detection
- **Automation:** Linux builds with Ansible and CIS baselines, and Python checks that run in CI

## Projects

### [gitops-home](https://github.com/Euvaz/gitops-home)

My home Kubernetes cluster, defined entirely in Git and built on Talos Linux.

- **Delivery:** Flux applies every merged change, Renovate proposes updates, and CI validates each pull request.
- **Networking:** Cilium replaces kube-proxy, the load balancer, and the ingress controller, with Gateway API for routing.
- **Security:** SOPS and age encrypt every secret, and an internal certificate authority is limited to one private domain.
- **Data:** Rook-Ceph replicates storage across three nodes, and backups are kept outside the cluster.

### [resume-generator-latex](https://github.com/Euvaz/resume-generator-latex)

A containerized pipeline that builds tailored resumes from encrypted content in a public repository.
Builds use pinned versions, run offline, and keep decrypted source files in memory.

### [dotfiles](https://github.com/Euvaz/dotfiles)

My Artix Linux configuration for Emacs, Foot, Tmux, and Bash, managed with chezmoi.
It follows [guix-config](https://github.com/Euvaz/guix-config), an archived setup that defined my whole laptop in GNU Guix.

## Tools

| Area                     | Tools                                           |
|--------------------------|-------------------------------------------------|
| Cloud and infrastructure | Azure, Terraform, Ansible, Linux                |
| Containers               | Kubernetes, Helm, Flux, Docker, Podman          |
| Networking               | Cilium, Gateway API, WireGuard                  |
| CI/CD                    | GitHub Actions, Renovate                        |
| Observability            | Azure Monitor, Prometheus, Grafana, Elastic     |
| Languages                | Python, Rust, TypeScript, Bash, PowerShell, SQL |

## Currently

Preparing for the Certified Kubernetes Administrator (CKA) exam.
