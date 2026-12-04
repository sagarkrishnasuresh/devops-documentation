# d46 — Compute, Storage & Managed Services Hands-On

| | |
| --- | --- |
| Session | 46 of 48 |
| Month | Month 3 |
| Week | Week 12 — Cloud Fundamentals & Capstone Project |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d45 Core Cloud Concepts Across AWS, Azure & GCP](../d45-cloud-concepts-aws-azure-gcp/README.md) · [Next: d47 Capstone Project: Kickoff & Build](../d47-capstone-kickoff-and-build/README.md)

## Purpose

This hour creates one compute instance and one storage object in the cloud you chose, or records a hard blocker and uses the closest local equivalent. Both remote resources are destroyed before you stop.

## Outcomes

- Create one compute instance with a name you can search for.
- Create one private object-storage bucket or equivalent and upload one non-secret file.
- Reach the instance with the SSH habit from Lab 01, or state why the network blocked you.
- Delete the instance, the storage, and any security group or firewall rule you added.

## Study

### Compute

One small instance, in the region you wrote down, with a key pair you already know how to use. Security group or firewall: allow SSH from your address only, not from the world, unless the lab network requires otherwise and you tear it down immediately.

### Storage

Create a bucket that is not public. Upload a text file with no credentials in it. A public bucket is the cloud version of mode `777`.

### Managed service, named

You do not have to start a paid database. You do have to name the managed service you would use for the capstone database and the setting that keeps it off the public internet.

### Cleanup

Delete is part of the hour, not a follow-up. Check the console for the instance, the disk, the public IP, and the bucket. A Terraform workspace from d40 should `destroy` if that is how you created them.

## This hour

1. Create the instance and the private bucket, or write the account blocker at the top of your notes and do the permission and naming steps against the local Terraform file from d40.
2. SSH to the instance or record the exact error.
3. Upload and download the text file.
4. Delete every billable object and list what you deleted.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Which address is allowed to SSH, in the rule you created?
2. What makes a bucket the same class of mistake as mode `777`?
3. Which managed service would hold the capstone database, and how is it kept private?
4. What did you delete before the end of the hour?

## Resources

- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

The hands-on is this session's task. If the cloud account is missing, the TASKS file tells you what to record instead of skipping the hour in silence.
