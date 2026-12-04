# d45 — Core Cloud Concepts Across AWS, Azure & GCP

| | |
| --- | --- |
| Session | 45 of 48 |
| Month | Month 3 |
| Week | Week 12 — Cloud Fundamentals & Capstone Project |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d44 Security Fundamentals & Introduction to DevSecOps](../../week-11-monitoring-logging-devsecops/d44-devsecops-fundamentals/README.md) · [Next: d46 Compute, Storage & Managed Services Hands-On](../d46-compute-storage-managed-services/README.md)

## Purpose

The three large clouds name the same ideas differently. This hour is the shared model: account boundary, region, identity, compute, storage, and network. You do not need three accounts.

## Outcomes

- Define account, region, and availability zone.
- Map compute, object storage, and network names across AWS, Azure, and GCP at the level of one row each.
- State the shared-responsibility split for a VM you patch versus a managed database you do not.
- Choose one cloud for d46 and write why.

## Study

### Boundary

An account (AWS), subscription (Azure), or project (GCP) is the billing and permission boundary. A region is a geography. An availability zone is a failure domain inside the region. Lab resources from d40 and d46 go in one region so you can find them and delete them.

### Identity

IAM is the permission system. A user or a workload gets a role. The role is the least-privilege idea from sudo, applied to an API. Root or Owner used for daily lab work repeats the root-shell mistake from week 2.

### Same shapes

Compute: EC2, Azure VM, Compute Engine. Object storage: S3, Blob, Cloud Storage. Network isolation: VPC, VNet, VPC. You need the mapping so a document about one cloud is readable in another.

### Responsibility

On a VM you patch the OS, which is why weeks 1 and 2 exist. On a managed service the provider patches the platform and you still own the data, the access policy, and the bill.

## This hour

1. Build a three-column table of account, compute, object storage, and network for AWS, Azure, and GCP.
2. Mark, for a VM and for object storage, who patches what.
3. Choose the cloud for the next session and the region, and write the cleanup rule: delete the resource the same day.
4. Answer the study checks.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What is a region, as distinct from an account?
2. Give the object-storage name in each of the three clouds.
3. Who patches the guest OS on a VM you created?
4. Which cloud will you use tomorrow, and what will you delete?

## Resources

- [AWS shared responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [Azure shared responsibility](https://learn.microsoft.com/azure/security/fundamentals/shared-responsibility)
- [GCP shared responsibility](https://cloud.google.com/docs/security/shared-responsibility)
- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
