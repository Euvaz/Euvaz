# Virgil Lopez

Site reliability and platform engineer in Gallatin, TN.
I build, automate, and operate production services, mostly on Microsoft Azure.

## What I work on

- **Reliability:** Service level objectives, alerting, root cause analysis, and blameless postmortems
- **Platforms:** Azure environments managed with Terraform, with least-privilege access and keyless deployments
- **Services:** Event-driven integrations in Rust and TypeScript, with retries and duplicate detection
- **Automation:** Linux builds with Ansible and CIS baselines, and Python checks that run in CI

## Featured project

[**gitops-home**](https://github.com/Euvaz/gitops-home) defines my home Kubernetes cluster, built on Talos Linux.

- **Delivery:** Flux applies every change from Git, and Renovate proposes dependency updates.
- **Secrets:** SOPS and age keep secrets encrypted, so the whole configuration can be public.
- **Data:** Rook-Ceph provides storage, an operator manages PostgreSQL, and VolSync handles backups.
- **Networking and observability:** Cilium, Prometheus, and Grafana.

## Tools

| Area                     | Tools                                           |
|--------------------------|-------------------------------------------------|
| Cloud and infrastructure | Azure, Terraform, Ansible, Linux                |
| Containers               | Kubernetes, Helm, Flux, Docker, Podman          |
| CI/CD                    | GitHub Actions, Renovate                        |
| Observability            | Azure Monitor, Prometheus, Grafana, Elastic     |
| Languages                | Python, Rust, TypeScript, Bash, PowerShell, SQL |

## Currently

Preparing for the Certified Kubernetes Administrator (CKA) exam.
