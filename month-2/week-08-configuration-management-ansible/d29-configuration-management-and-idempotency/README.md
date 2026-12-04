# d29 — Configuration Management Principles & Idempotency

| | |
| --- | --- |
| Session | 29 of 48 |
| Month | Month 2 |
| Week | Week 8 — Configuration Management with Ansible |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | KodeKloud |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d28 Pipeline-as-Code & Artifact Management](../../week-07-cicd-pipelines/d28-pipeline-as-code-and-artifacts/README.md) · [Next: d30 Writing Ansible Playbooks & Inventories](../d30-ansible-playbooks-and-inventories/README.md)

## Purpose

Configuration management describes the host you want and applies that description until the host matches it. Idempotent means a second run changes nothing if the host already matches. This hour uses that word on the Lab 01 setup before Ansible exists.

## Outcomes

- Define desired state and drift.
- Show a command that is safe to run twice and a command that is not.
- Explain why `useradd` fails the second time and what an idempotent user task does instead.
- List the Lab 01 outcomes that a later playbook must reproduce.

## Study

### Desired state

You write 'user devops exists, group project_team contains devops and developer, `/opt/devops_lab` is mode 2770'. You do not write 'run useradd'. The tool decides whether a change is required.

### Idempotency

Run once and run twice should leave the same host. `mkdir -p` is idempotent. `useradd` without a check is not, because the second run errors. `userdel -r tester` is intentionally not part of the steady state; tester's removal was a cleanup, not a desired user.

### Drift

Drift is a hand edit that makes the host differ from the description. The next apply corrects it. That is why the lab banned one-off `chmod 777`: the next honest apply would revert it, or the description would be wrong.

### What will be encoded

Users developer and devops, group project_team, the sudo drop-in for one command, the directory and file modes, the SSH service enabled. Packages and unit state from d08 belong in the same description.

## This hour

1. Write the Lab 01 end state as ten declarative lines. No shell commands.
2. Mark `userdel tester` as out of the desired state, with a reason.
3. Run `mkdir -p ~/labs/idem` twice and `mkdir ~/labs/idem` twice. Record which one errors.
4. Answer the study checks.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does a second apply do when nothing drifted?
2. Why is bare `useradd` a poor desired-state action?
3. Which Lab 01 action must stay out of the steady-state description?
4. What is drift?

## Resources

- Channel: KodeKloud

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

The playbook that applies this description is added when the Ansible sessions are the ones being covered. The description you write today is the input to that task.
