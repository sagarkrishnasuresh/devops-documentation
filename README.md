# DevOps Course

This repository is the course for getting into DevOps: the lessons, the exercises, and a suggested plan. Someone taking the course keeps their own record of what they have finished, when, and how they scored. That record is not kept here.

## What the course trains

A person who finishes the plan can operate a Linux host, put a change in Git, script a repeated setup, run that change in a container, ship it through a pipeline, describe a host with Ansible, run a small workload on Kubernetes, observe it, and place one piece of infrastructure with Terraform. The last week is a capstone that uses that path on one small service.

The course assumes a Linux machine you can rebuild, a terminal, and permission to use `sudo` when a lesson needs it. It does not assume a job in operations or a cloud account. Cloud work is the last month, and the lessons say what to do when there is no account.

## How the materials are filed

| File | Role |
| --- | --- |
| This file | The suggested plan: months, weeks, and days, each pointing at a lesson |
| `README.md` in a session folder | The lesson: what the hour is for, what to study, four checks, and where to read further |
| `TASKS.md` in the same folder | The exercise for that lesson. Empty until an exercise is written |

Follow the plan in order. Later lessons assume the earlier ones. An exercise that needs several lessons is split across those `TASKS.md` files, and the plan names the order to run the parts. That order can differ from the calendar when a later lesson creates something an earlier check needs, such as the users Lab 01 creates before the permission checks.

## Suggested plan

Twelve weeks. Four days a week. One hour a day. Forty-eight sessions, in three months.

| Month | Weeks | Focus |
| --- | --- | --- |
| Month 1 | 1–4 | The host, the change, and automation: Linux, networking, Git, shell and Python, and how delivery work is planned |
| Month 2 | 5–8 | Package and ship: containers, registries, pipelines, and Ansible |
| Month 3 | 9–12 | Run it, watch it, and place it: Kubernetes, Terraform, metrics and logs, cloud, and the capstone |

The pace is a suggestion. Finish a week before starting the next one. If an hour runs long, keep the same order and move the following day, rather than skipping the lesson.

Week 1, Day 2 is reserved. The lesson for that hour has not been written. The folder is there so the rest of the plan stays numbered.

## Exercise rules

These apply to every exercise, starting with Lab 01.

- `chmod 777` is banned. The exercise names the mode.
- Edit sudoers only with `visudo` or `visudo -f`.
- Use `getent` when you need an account or a group.
- On a permission or SSH error, read it and fix the cause. A root shell that skips the error fails the exercise.
- The expected outcome at the end of the exercise is the definition of done for that work.

## Lab 01 — Users, permissions, scripts, and SSH

The first exercise. It is taught across four lessons. Week 4 and the Ansible week are where this same setup is automated; those exercises are not written yet. `developer` and `devops` stay on the machine when the exercise ends. Only `tester` is removed, and only in the last part.

| Order | Lesson | Part | Exercise |
| --- | --- | --- | --- |
| 1 | d07 Users, Groups & Process Management | A | [TASKS.md](month-1/week-02-networking-and-linux-administration/d07-users-groups-and-processes/TASKS.md) |
| 2 | d04 File Permissions, Ownership & Text Editors | B | [TASKS.md](month-1/week-01-it-devops-and-linux-basics/d04-permissions-ownership-and-editors/TASKS.md) |
| 3 | d06 HTTP/HTTPS, Ports & Protocols | C | [TASKS.md](month-1/week-02-networking-and-linux-administration/d06-http-ports-and-protocols/TASKS.md) |
| 4 | d08 Package Managers, Services & SSH | D, then delete tester | [TASKS.md](month-1/week-02-networking-and-linux-administration/d08-packages-services-and-ssh/TASKS.md) |

Part A creates the accounts. Part B sets `/opt/devops_lab` and the script. Part C proves port 22 and the firewall without locking you out. Part D is the partner SSH and `scp` exercise, and only then removes tester.

## The plan, week by week

## Month 1

### Week 1 — IT & DevOps Fundamentals + Linux Basics

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d01 | What Is DevOps? | [README](month-1/week-01-it-devops-and-linux-basics/d01-what-is-devops/README.md) | [TASKS](month-1/week-01-it-devops-and-linux-basics/d01-what-is-devops/TASKS.md) |
| 2 | d02 | Topic not set | [README](month-1/week-01-it-devops-and-linux-basics/d02-topic-not-set/README.md) | [TASKS](month-1/week-01-it-devops-and-linux-basics/d02-topic-not-set/TASKS.md) |
| 3 | d03 | Command-Line Navigation & the File System | [README](month-1/week-01-it-devops-and-linux-basics/d03-command-line-and-filesystem/README.md) | [TASKS](month-1/week-01-it-devops-and-linux-basics/d03-command-line-and-filesystem/TASKS.md) |
| 4 | d04 | File Permissions, Ownership & Text Editors | [README](month-1/week-01-it-devops-and-linux-basics/d04-permissions-ownership-and-editors/README.md) | [TASKS](month-1/week-01-it-devops-and-linux-basics/d04-permissions-ownership-and-editors/TASKS.md) |

### Week 2 — Networking & Linux Administration

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d05 | Networking Basics: IP Addressing & DNS | [README](month-1/week-02-networking-and-linux-administration/d05-ip-addressing-and-dns/README.md) | [TASKS](month-1/week-02-networking-and-linux-administration/d05-ip-addressing-and-dns/TASKS.md) |
| 2 | d06 | HTTP/HTTPS, Ports & Protocols | [README](month-1/week-02-networking-and-linux-administration/d06-http-ports-and-protocols/README.md) | [TASKS](month-1/week-02-networking-and-linux-administration/d06-http-ports-and-protocols/TASKS.md) |
| 3 | d07 | Users, Groups & Process Management | [README](month-1/week-02-networking-and-linux-administration/d07-users-groups-and-processes/README.md) | [TASKS](month-1/week-02-networking-and-linux-administration/d07-users-groups-and-processes/TASKS.md) |
| 4 | d08 | Package Managers, Services & SSH | [README](month-1/week-02-networking-and-linux-administration/d08-packages-services-and-ssh/README.md) | [TASKS](month-1/week-02-networking-and-linux-administration/d08-packages-services-and-ssh/TASKS.md) |

### Week 3 — Git & GitHub

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d09 | Git Fundamentals: Init, Commit, Status, Diff | [README](month-1/week-03-git-and-github/d09-git-init-commit-status-diff/README.md) | [TASKS](month-1/week-03-git-and-github/d09-git-init-commit-status-diff/TASKS.md) |
| 2 | d10 | Branching, Merging & Resolving Conflicts | [README](month-1/week-03-git-and-github/d10-branching-merging-conflicts/README.md) | [TASKS](month-1/week-03-git-and-github/d10-branching-merging-conflicts/TASKS.md) |
| 3 | d11 | Remote Repositories & GitHub Basics | [README](month-1/week-03-git-and-github/d11-remotes-and-github/README.md) | [TASKS](month-1/week-03-git-and-github/d11-remotes-and-github/TASKS.md) |
| 4 | d12 | Pull Requests, Code Review & Branching Strategies | [README](month-1/week-03-git-and-github/d12-pull-requests-and-branching-strategies/README.md) | [TASKS](month-1/week-03-git-and-github/d12-pull-requests-and-branching-strategies/TASKS.md) |

### Week 4 — Scripting & Agile

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d13 | Bash Scripting: Variables, Loops & Conditionals | [README](month-1/week-04-scripting-and-agile/d13-bash-variables-loops-conditionals/README.md) | [TASKS](month-1/week-04-scripting-and-agile/d13-bash-variables-loops-conditionals/TASKS.md) |
| 2 | d14 | Introduction to Python for Automation | [README](month-1/week-04-scripting-and-agile/d14-python-for-automation/README.md) | [TASKS](month-1/week-04-scripting-and-agile/d14-python-for-automation/TASKS.md) |
| 3 | d15 | SDLC Models & Where DevOps Fits In | [README](month-1/week-04-scripting-and-agile/d15-sdlc-and-devops/README.md) | [TASKS](month-1/week-04-scripting-and-agile/d15-sdlc-and-devops/TASKS.md) |
| 4 | d16 | Agile & Scrum: Ceremonies, Sprints & Backlogs | [README](month-1/week-04-scripting-and-agile/d16-agile-and-scrum/README.md) | [TASKS](month-1/week-04-scripting-and-agile/d16-agile-and-scrum/TASKS.md) |

## Month 2

### Week 5 — Docker Fundamentals

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d17 | Containers vs. Virtual Machines | [README](month-2/week-05-docker-fundamentals/d17-containers-vs-virtual-machines/README.md) | [TASKS](month-2/week-05-docker-fundamentals/d17-containers-vs-virtual-machines/TASKS.md) |
| 2 | d18 | Images, Layers & the Container Lifecycle | [README](month-2/week-05-docker-fundamentals/d18-images-layers-and-lifecycle/README.md) | [TASKS](month-2/week-05-docker-fundamentals/d18-images-layers-and-lifecycle/TASKS.md) |
| 3 | d19 | Writing Dockerfiles | [README](month-2/week-05-docker-fundamentals/d19-writing-dockerfiles/README.md) | [TASKS](month-2/week-05-docker-fundamentals/d19-writing-dockerfiles/TASKS.md) |
| 4 | d20 | Volumes, Networking & Environment Variables | [README](month-2/week-05-docker-fundamentals/d20-volumes-networking-and-env/README.md) | [TASKS](month-2/week-05-docker-fundamentals/d20-volumes-networking-and-env/TASKS.md) |

### Week 6 — Docker Compose & Registries

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d21 | Docker Compose for Multi-Service Applications | [README](month-2/week-06-docker-compose-and-registries/d21-docker-compose-multi-service/README.md) | [TASKS](month-2/week-06-docker-compose-and-registries/d21-docker-compose-multi-service/TASKS.md) |
| 2 | d22 | Linking App, Database & Cache Containers | [README](month-2/week-06-docker-compose-and-registries/d22-linking-app-database-cache/README.md) | [TASKS](month-2/week-06-docker-compose-and-registries/d22-linking-app-database-cache/TASKS.md) |
| 3 | d23 | Pushing & Pulling Images with Docker Hub | [README](month-2/week-06-docker-compose-and-registries/d23-docker-hub-push-pull/README.md) | [TASKS](month-2/week-06-docker-compose-and-registries/d23-docker-hub-push-pull/TASKS.md) |
| 4 | d24 | Setting Up a Private Container Registry | [README](month-2/week-06-docker-compose-and-registries/d24-private-container-registry/README.md) | [TASKS](month-2/week-06-docker-compose-and-registries/d24-private-container-registry/TASKS.md) |

### Week 7 — CI/CD Pipelines

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d25 | CI/CD Concepts: Build, Test, Deploy Automation | [README](month-2/week-07-cicd-pipelines/d25-cicd-concepts/README.md) | [TASKS](month-2/week-07-cicd-pipelines/d25-cicd-concepts/TASKS.md) |
| 2 | d26 | Building a Pipeline with GitHub Actions | [README](month-2/week-07-cicd-pipelines/d26-github-actions-pipeline/README.md) | [TASKS](month-2/week-07-cicd-pipelines/d26-github-actions-pipeline/TASKS.md) |
| 3 | d27 | Automated Testing Gates & Deployment Triggers | [README](month-2/week-07-cicd-pipelines/d27-testing-gates-and-deploy-triggers/README.md) | [TASKS](month-2/week-07-cicd-pipelines/d27-testing-gates-and-deploy-triggers/TASKS.md) |
| 4 | d28 | Pipeline-as-Code & Artifact Management | [README](month-2/week-07-cicd-pipelines/d28-pipeline-as-code-and-artifacts/README.md) | [TASKS](month-2/week-07-cicd-pipelines/d28-pipeline-as-code-and-artifacts/TASKS.md) |

### Week 8 — Configuration Management with Ansible

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d29 | Configuration Management Principles & Idempotency | [README](month-2/week-08-configuration-management-ansible/d29-configuration-management-and-idempotency/README.md) | [TASKS](month-2/week-08-configuration-management-ansible/d29-configuration-management-and-idempotency/TASKS.md) |
| 2 | d30 | Writing Ansible Playbooks & Inventories | [README](month-2/week-08-configuration-management-ansible/d30-ansible-playbooks-and-inventories/README.md) | [TASKS](month-2/week-08-configuration-management-ansible/d30-ansible-playbooks-and-inventories/TASKS.md) |
| 3 | d31 | Roles, Variables & Templates | [README](month-2/week-08-configuration-management-ansible/d31-ansible-roles-variables-templates/README.md) | [TASKS](month-2/week-08-configuration-management-ansible/d31-ansible-roles-variables-templates/TASKS.md) |
| 4 | d32 | Automating Server Setup at Scale | [README](month-2/week-08-configuration-management-ansible/d32-automating-server-setup-at-scale/README.md) | [TASKS](month-2/week-08-configuration-management-ansible/d32-automating-server-setup-at-scale/TASKS.md) |

## Month 3

### Week 9 — Kubernetes Fundamentals

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d33 | Why Orchestration? Cluster Architecture | [README](month-3/week-09-kubernetes-fundamentals/d33-orchestration-and-cluster-architecture/README.md) | [TASKS](month-3/week-09-kubernetes-fundamentals/d33-orchestration-and-cluster-architecture/TASKS.md) |
| 2 | d34 | Pods & Deployments | [README](month-3/week-09-kubernetes-fundamentals/d34-pods-and-deployments/README.md) | [TASKS](month-3/week-09-kubernetes-fundamentals/d34-pods-and-deployments/TASKS.md) |
| 3 | d35 | Services & Namespaces | [README](month-3/week-09-kubernetes-fundamentals/d35-services-and-namespaces/README.md) | [TASKS](month-3/week-09-kubernetes-fundamentals/d35-services-and-namespaces/TASKS.md) |
| 4 | d36 | kubectl Essentials, YAML Manifests & Self-Healing | [README](month-3/week-09-kubernetes-fundamentals/d36-kubectl-yaml-and-self-healing/README.md) | [TASKS](month-3/week-09-kubernetes-fundamentals/d36-kubectl-yaml-and-self-healing/TASKS.md) |

### Week 10 — Kubernetes Advanced + Infrastructure as Code

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d37 | Helm Charts for Packaging Applications | [README](month-3/week-10-kubernetes-and-terraform/d37-helm-charts/README.md) | [TASKS](month-3/week-10-kubernetes-and-terraform/d37-helm-charts/TASKS.md) |
| 2 | d38 | ConfigMaps, Secrets & Networking Basics | [README](month-3/week-10-kubernetes-and-terraform/d38-configmaps-secrets-and-networking/README.md) | [TASKS](month-3/week-10-kubernetes-and-terraform/d38-configmaps-secrets-and-networking/TASKS.md) |
| 3 | d39 | Infrastructure as Code Principles & Terraform Basics | [README](month-3/week-10-kubernetes-and-terraform/d39-terraform-principles/README.md) | [TASKS](month-3/week-10-kubernetes-and-terraform/d39-terraform-principles/TASKS.md) |
| 4 | d40 | Provisioning Real Infrastructure with Terraform | [README](month-3/week-10-kubernetes-and-terraform/d40-provisioning-with-terraform/README.md) | [TASKS](month-3/week-10-kubernetes-and-terraform/d40-provisioning-with-terraform/TASKS.md) |

### Week 11 — Monitoring, Logging & DevSecOps

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d41 | Metrics Collection with Prometheus | [README](month-3/week-11-monitoring-logging-devsecops/d41-prometheus-metrics/README.md) | [TASKS](month-3/week-11-monitoring-logging-devsecops/d41-prometheus-metrics/TASKS.md) |
| 2 | d42 | Visualization with Grafana | [README](month-3/week-11-monitoring-logging-devsecops/d42-grafana/README.md) | [TASKS](month-3/week-11-monitoring-logging-devsecops/d42-grafana/TASKS.md) |
| 3 | d43 | Centralized Logging with the ELK/EFK Stack | [README](month-3/week-11-monitoring-logging-devsecops/d43-centralized-logging-elk-efk/README.md) | [TASKS](month-3/week-11-monitoring-logging-devsecops/d43-centralized-logging-elk-efk/TASKS.md) |
| 4 | d44 | Security Fundamentals & Introduction to DevSecOps | [README](month-3/week-11-monitoring-logging-devsecops/d44-devsecops-fundamentals/README.md) | [TASKS](month-3/week-11-monitoring-logging-devsecops/d44-devsecops-fundamentals/TASKS.md) |

### Week 12 — Cloud Fundamentals & Capstone Project

| Day | Session | Topic | Lesson | Exercise |
| --- | --- | --- | --- | --- |
| 1 | d45 | Core Cloud Concepts Across AWS, Azure & GCP | [README](month-3/week-12-cloud-and-capstone/d45-cloud-concepts-aws-azure-gcp/README.md) | [TASKS](month-3/week-12-cloud-and-capstone/d45-cloud-concepts-aws-azure-gcp/TASKS.md) |
| 2 | d46 | Compute, Storage & Managed Services Hands-On | [README](month-3/week-12-cloud-and-capstone/d46-compute-storage-managed-services/README.md) | [TASKS](month-3/week-12-cloud-and-capstone/d46-compute-storage-managed-services/TASKS.md) |
| 3 | d47 | Capstone Project: Kickoff & Build | [README](month-3/week-12-cloud-and-capstone/d47-capstone-kickoff-and-build/README.md) | [TASKS](month-3/week-12-cloud-and-capstone/d47-capstone-kickoff-and-build/TASKS.md) |
| 4 | d48 | Capstone Completion, Final Assessment & Presentation Prep | [README](month-3/week-12-cloud-and-capstone/d48-capstone-completion-and-assessment/README.md) | [TASKS](month-3/week-12-cloud-and-capstone/d48-capstone-completion-and-assessment/TASKS.md) |

## Repository layout

```text
devops-documentation/
├── README.md
├── month-1/
│   ├── week-01-it-devops-and-linux-basics/
│   │   ├── d01-what-is-devops/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d02-topic-not-set/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d03-command-line-and-filesystem/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   └── d04-permissions-ownership-and-editors/
│   │       ├── README.md
│   │       └── TASKS.md
│   ├── week-02-networking-and-linux-administration/
│   │   ├── d05-ip-addressing-and-dns/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d06-http-ports-and-protocols/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d07-users-groups-and-processes/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   └── d08-packages-services-and-ssh/
│   │       ├── README.md
│   │       └── TASKS.md
│   ├── week-03-git-and-github/
│   │   ├── d09-git-init-commit-status-diff/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d10-branching-merging-conflicts/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d11-remotes-and-github/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   └── d12-pull-requests-and-branching-strategies/
│   │       ├── README.md
│   │       └── TASKS.md
│   └── week-04-scripting-and-agile/
│       ├── d13-bash-variables-loops-conditionals/
│       │   ├── README.md
│       │   └── TASKS.md
│       ├── d14-python-for-automation/
│       │   ├── README.md
│       │   └── TASKS.md
│       ├── d15-sdlc-and-devops/
│       │   ├── README.md
│       │   └── TASKS.md
│       └── d16-agile-and-scrum/
│           ├── README.md
│           └── TASKS.md
├── month-2/
│   ├── week-05-docker-fundamentals/
│   │   ├── d17-containers-vs-virtual-machines/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d18-images-layers-and-lifecycle/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d19-writing-dockerfiles/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   └── d20-volumes-networking-and-env/
│   │       ├── README.md
│   │       └── TASKS.md
│   ├── week-06-docker-compose-and-registries/
│   │   ├── d21-docker-compose-multi-service/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d22-linking-app-database-cache/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d23-docker-hub-push-pull/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   └── d24-private-container-registry/
│   │       ├── README.md
│   │       └── TASKS.md
│   ├── week-07-cicd-pipelines/
│   │   ├── d25-cicd-concepts/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d26-github-actions-pipeline/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   ├── d27-testing-gates-and-deploy-triggers/
│   │   │   ├── README.md
│   │   │   └── TASKS.md
│   │   └── d28-pipeline-as-code-and-artifacts/
│   │       ├── README.md
│   │       └── TASKS.md
│   └── week-08-configuration-management-ansible/
│       ├── d29-configuration-management-and-idempotency/
│       │   ├── README.md
│       │   └── TASKS.md
│       ├── d30-ansible-playbooks-and-inventories/
│       │   ├── README.md
│       │   └── TASKS.md
│       ├── d31-ansible-roles-variables-templates/
│       │   ├── README.md
│       │   └── TASKS.md
│       └── d32-automating-server-setup-at-scale/
│           ├── README.md
│           └── TASKS.md
└── month-3/
    ├── week-09-kubernetes-fundamentals/
    │   ├── d33-orchestration-and-cluster-architecture/
    │   │   ├── README.md
    │   │   └── TASKS.md
    │   ├── d34-pods-and-deployments/
    │   │   ├── README.md
    │   │   └── TASKS.md
    │   ├── d35-services-and-namespaces/
    │   │   ├── README.md
    │   │   └── TASKS.md
    │   └── d36-kubectl-yaml-and-self-healing/
    │       ├── README.md
    │       └── TASKS.md
    ├── week-10-kubernetes-and-terraform/
    │   ├── d37-helm-charts/
    │   │   ├── README.md
    │   │   └── TASKS.md
    │   ├── d38-configmaps-secrets-and-networking/
    │   │   ├── README.md
    │   │   └── TASKS.md
    │   ├── d39-terraform-principles/
    │   │   ├── README.md
    │   │   └── TASKS.md
    │   └── d40-provisioning-with-terraform/
    │       ├── README.md
    │       └── TASKS.md
    ├── week-11-monitoring-logging-devsecops/
    │   ├── d41-prometheus-metrics/
    │   │   ├── README.md
    │   │   └── TASKS.md
    │   ├── d42-grafana/
    │   │   ├── README.md
    │   │   └── TASKS.md
    │   ├── d43-centralized-logging-elk-efk/
    │   │   ├── README.md
    │   │   └── TASKS.md
    │   └── d44-devsecops-fundamentals/
    │       ├── README.md
    │       └── TASKS.md
    └── week-12-cloud-and-capstone/
        ├── d45-cloud-concepts-aws-azure-gcp/
        │   ├── README.md
        │   └── TASKS.md
        ├── d46-compute-storage-managed-services/
        │   ├── README.md
        │   └── TASKS.md
        ├── d47-capstone-kickoff-and-build/
        │   ├── README.md
        │   └── TASKS.md
        └── d48-capstone-completion-and-assessment/
            ├── README.md
            └── TASKS.md
```

## Adding a lesson or an exercise

1. Find the session in the plan above.
2. The lesson goes in that folder's `README.md`. The exercise goes in `TASKS.md`.
3. An exercise includes the objective, the rules, the steps, and the expected outcome.
4. If the exercise needs the result of an earlier lesson, name that lesson at the top and link its `TASKS.md`.
5. Add a row under Lab 01, or a new lab section on this page, when the exercise is part of a lab that spans lessons.

Week 1, Day 2 stays a placeholder until its lesson is written.
