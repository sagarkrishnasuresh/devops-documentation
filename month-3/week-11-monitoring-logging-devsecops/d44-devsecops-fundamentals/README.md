# d44 — Security Fundamentals & Introduction to DevSecOps

| | |
| --- | --- |
| Session | 44 of 48 |
| Month | Month 3 |
| Week | Week 11 — Monitoring, Logging & DevSecOps |
| Day | 4 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d43 Centralized Logging with the ELK/EFK Stack](../d43-centralized-logging-elk-efk/README.md) · [Next: d45 Core Cloud Concepts Across AWS, Azure & GCP](../../week-12-cloud-and-capstone/d45-cloud-concepts-aws-azure-gcp/README.md)

## Purpose

DevSecOps puts the same checks in the path you already automated, instead of a review at the end. This hour ties that idea to rules you have already followed since Lab 01.

## Outcomes

- List three controls already present in Lab 01 and the pipeline.
- Add one automated check that fails the build on a known-bad pattern.
- Explain least privilege for a human, a file, and a pipeline secret.
- Name one control that still requires a person.

## Study

### Already in the program

No `777`. `visudo` for sudoers. tester is not in the group. SSH keys are mode `600`. Secrets are not in git. The image in week 5 runs as a non-root user. The pipeline fails closed on a red test. DevSecOps is these rules in the pipeline, not a new product.

### Shift left

A secret scanner or a dependency advisory on the pull request fails the change before it is an image. A scanner only on a running server finds the problem after you shipped it.

### Identity

A pipeline uses its own credential, stored as a secret in the CI system, with permission to push an image and nothing else. A laptop token pasted into YAML is a leaked credential the moment the repo is shared.

### What stays human

Deciding that developer may run one command, reviewing a firewall change, and approving a deploy to a shared environment are still decisions. Automation enforces the decision. It does not invent it.

## This hour

1. Write five controls from earlier weeks and the session that introduced each.
2. Add a workflow step, or a local hook you run by hand, that fails if a file contains a string you treat as a secret marker.
3. Confirm the step fails on a bad commit and passes when that string is gone.
4. List one decision you will not automate in the capstone.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Where were file permissions already a security control?
2. What does 'shift left' change about when a secret scan runs?
3. What permission should a CI credential not have?
4. Name a decision that stays with a person.

## Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
