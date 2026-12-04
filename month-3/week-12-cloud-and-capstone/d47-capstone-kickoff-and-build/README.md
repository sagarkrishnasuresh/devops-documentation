# d47 — Capstone Project: Kickoff & Build

| | |
| --- | --- |
| Session | 47 of 48 |
| Month | Month 3 |
| Week | Week 12 — Cloud Fundamentals & Capstone Project |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d46 Compute, Storage & Managed Services Hands-On](../d46-compute-storage-managed-services/README.md) · [Next: d48 Capstone Completion, Final Assessment & Presentation Prep](../d48-capstone-completion-and-assessment/README.md)

## Purpose

The capstone is one small service that uses the path the program trained: git, a pipeline, a container, a host or cluster configuration, and one metric or log you can show. This hour freezes the scope and builds the first running slice.

## Outcomes

- Write a definition of done that names the five proof points.
- Create the repository and the first pipeline run.
- Run the service in a container on your lab host or cluster.
- Leave a written list of what is still missing for d48.

## Study

### Scope

A single HTTP or CLI program is enough. Suggested shape: the hello program, a `/health` response, an image built by GitHub Actions and tagged with the commit SHA, run by Compose or a Deployment, config injected as an environment variable, and `up` or a log line you can point at. Adding a second feature is out of scope if the path is not done.

### Definition of done

A reviewer can clone the repo, point at the green workflow, run one command from the README, and see the process answer. The README in the capstone repo is part of the deliverable. This training repo stays the place for your session notes.

### What you reuse

Lab 01's least-privilege habits, the Dockerfile rules from week 5, the workflow from week 7, and either the Ansible description or the Kubernetes manifests. You do not have to use every tool. You have to use the path.

### Build today

End the hour with the service running from a command another person could repeat. A slide deck is d48.

## This hour

1. Write the definition of done at the top of this session's notes.
2. Create the capstone repository and push a workflow that runs a test.
3. Containerise the program and run it.
4. List the unfinished proof points for the last session.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What are the five proof points in your definition of done?
2. What is explicitly out of scope?
3. Which earlier lab's rule still forbids a world-writable file in this project?
4. What must be true at the end of this hour, before any slides exist?

## Resources

- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
