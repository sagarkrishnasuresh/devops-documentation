# d39 — Infrastructure as Code Principles & Terraform Basics

| | |
| --- | --- |
| Session | 39 of 48 |
| Month | Month 3 |
| Week | Week 10 — Kubernetes Advanced + Infrastructure as Code |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d38 ConfigMaps, Secrets & Networking Basics](../d38-configmaps-secrets-and-networking/README.md) · [Next: d40 Provisioning Real Infrastructure with Terraform](../d40-provisioning-with-terraform/README.md)

## Purpose

Infrastructure as code means the cloud or the lab resources are created by a reviewed file, and Terraform is the tool this program uses. This hour is the workflow: init, plan, apply, and the state file.

## Outcomes

- Explain plan versus apply.
- Initialise a working directory and read a plan that adds one resource.
- Apply it, change the file, and plan the update.
- Say what state contains and why it is not committed when it holds secrets or is local-only for this lab.

## Study

### The loop

You edit `.tf` files. `terraform init` downloads providers. `terraform plan` prints what would change. `terraform apply` does that and writes state. A plan with no diff means the real resource matches the file.

### Resources and providers

A provider talks to an API. A resource is one object, such as a file on disk via the local provider, or a VM via a cloud provider. This hour may use the `local` provider so the workflow is real without a cloud bill. The resource type changes in d40 and d46; the loop does not.

### State

State maps your resource addresses to real IDs. Losing it makes the next plan want to create duplicates. Do not hand-edit it. A local state file from a lab stays out of git if it contains anything sensitive; the `.tf` files go in git.

### Drift

A change made in a console will show up as a diff on the next plan. That is the point. Fix the file or let apply put the resource back, on purpose.

## This hour

1. Install Terraform and run `terraform version`.
2. Write a configuration that creates a local file with a fixed name and content under `~/labs/terraform`.
3. Plan, apply, change the content, and plan again.
4. Destroy it at the end of the hour if you do not need it for d40, and show an empty plan afterward.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does plan refuse to change?
2. What does init download?
3. Why is state not a file you tidy by hand?
4. How does a console edit appear the next time you plan?

## Resources

- [Terraform workflow](https://developer.hashicorp.com/terraform/intro)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
