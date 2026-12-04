# d40 — Provisioning Real Infrastructure with Terraform

| | |
| --- | --- |
| Session | 40 of 48 |
| Month | Month 3 |
| Week | Week 10 — Kubernetes Advanced + Infrastructure as Code |
| Day | 4 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d39 Infrastructure as Code Principles & Terraform Basics](../d39-terraform-principles/README.md) · [Next: d41 Metrics Collection with Prometheus](../../week-11-monitoring-logging-devsecops/d41-prometheus-metrics/README.md)

## Purpose

This hour points Terraform at a real API. If you have a cloud account, that is one small compute instance you can destroy. If you do not, the local provider plus a precise import or a documented blocker is the honest outcome. Do not leave an instance running because the hour ended.

## Outcomes

- Select a provider and authenticate without committing a key.
- Plan one resource you can identify and destroy.
- Apply it and show the resource exists outside Terraform.
- Destroy it and show the plan is empty.

## Study

### Scope

One resource. A network and a VM and a database is the capstone, not this hour. The skill is the loop against an API that can cost money or fill a disk.

### Credentials

Use the provider's environment variables or a local credentials file that is gitignored. `terraform.tfvars` with secrets stays out of the repository. A key in a commit is a leaked key.

### Identity of the resource

The plan's resource address and the ID in state are how you find it in the console to confirm destruction. Write both in your notes before you destroy it.

### If you cannot use a cloud

Say so in the notes. Complete the hour on a resource the `local` or `docker` provider creates, and list the cloud resource you would have created: one instance, in one region, with a name prefixed `devops-lab`, destroyed the same day.

## This hour

1. Create the smallest resource your chosen provider allows.
2. Find it in the provider's UI or API and match the ID to state.
3. Change one attribute, plan, and apply.
4. Run `terraform destroy` and confirm the resource is gone the same day.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Where do credentials live for this lab?
2. How do you match a Terraform address to a console object?
3. What do you run before you stop for the day?
4. What is the single resource this hour is limited to?

## Resources

- [Terraform providers](https://registry.terraform.io/browse/providers)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
