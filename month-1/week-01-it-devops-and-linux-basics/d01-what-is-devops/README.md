# d01 — What Is DevOps?

| | |
| --- | --- |
| Session | 1 of 48 |
| Month | Month 1 |
| Week | Week 1 — IT & DevOps Fundamentals + Linux Basics |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Next: d02 Topic not set](../d02-topic-not-set/README.md)

## Purpose

This session names the problem the rest of the program trains you to fix: a change is not finished when the code is written. It is finished when it is built, deployed, observed, and recoverable by the same people who wrote it. The twelve weeks are one path, not a pile of tools.

## Outcomes

- State the difference between a code change and a running service.
- Name the practices this program trains, in the order the weeks teach them.
- Place Linux, Git, containers, pipelines, Ansible, Kubernetes, metrics, and cloud on one delivery path.
- Explain why week 1 starts on a host and not in a cloud console.

## Study

### The handoff

Development produces a change. Operations keeps it running. When those are separate queues, the artifact, the config, and the logs live in different places. DevOps is the practice of making that path one system: shared code, shared automation, shared measurements.

### What you will actually build

By week 12 the path is concrete. A change is committed in Git, checked by a pipeline, packed as an image, placed on a host or a cluster by Ansible, Helm, or Terraform, and judged by a metric and a log. Week 1 does not use those tools yet. It makes you competent on the machine they all connect to.

### What this word is not

DevOps is not a product you install and not a team that receives tickets. Tools show up later because a practice needs them: Git for the change, a pipeline for the repeatable build, a container for the same runtime, a playbook for the same host setup.

### How this course is organised

One session is one hour in the suggested plan. The README in the session folder is the lesson. TASKS.md is the exercise for that lesson. You do the exercise with the lesson it belongs to.

## This hour

1. Write a two-sentence definition of DevOps in your own words, then mark which sentence is about people and which is about the delivery path.
2. Sketch commit, build, package, configure, run, and observe as six boxes. Write the week number that teaches each box.
3. Read Month 1 in the course plan and name the four weeks in order.
4. Answer the study checks without looking back at the headings.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What breaks when the person who wrote the change cannot see the log of the running service?
2. Name four practices in this course in the order they are taught.
3. Why does the course start on a Linux host rather than in a cloud account?
4. Which file in a session folder is the lesson, and which file is the exercise?

## Resources

- Video channel: freeCodeCamp.org — listed in the session header

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

This lesson is orientation. The first exercise is Lab 01, in the later Week 1 and Week 2 lessons.
