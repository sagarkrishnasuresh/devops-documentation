# d32 — Automating Server Setup at Scale

| | |
| --- | --- |
| Session | 32 of 48 |
| Month | Month 2 |
| Week | Week 8 — Configuration Management with Ansible |
| Day | 4 of 4 |
| Length | 1 hour |
| Video channel | KodeKloud |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d31 Roles, Variables & Templates](../d31-ansible-roles-variables-templates/README.md) · [Next: d33 Why Orchestration? Cluster Architecture](../../../month-3/week-09-kubernetes-fundamentals/d33-orchestration-and-cluster-architecture/README.md)

## Purpose

Scale here means the same playbook against more than one host, with a limit when you need one of them. This hour adds a second inventory host and runs the play with a serial or a limit.

## Outcomes

- Add a second host to the inventory.
- Run the playbook against the group and against one host with `--limit`.
- Read the recap and say which host changed.
- Explain what you still refuse to parallelise: a destructive cleanup.

## Study

### Group

A group such as `lab` lists both machines. The play's `hosts: lab` selects them. `ansible-playbook site.yml --limit partner` selects one. Limits are how you avoid experimenting on both hosts.

### Parallel

Ansible forks run hosts at once. That is fine for file modes and packages. It is not fine for a step you have not made idempotent. The tester deletion from Lab 01 stays a manual, last, single-host action until a task says otherwise.

### Failure

A failed host does not roll back the host that succeeded. Read the recap. Fix the failed host and rerun. Idempotency is what makes the rerun safe.

### The picture

Week 2 built one host by hand. This session is the same end state expressed so a third host is an inventory line. Cloud and Terraform in later weeks create the machine; Ansible still configures it.

## This hour

1. Duplicate the inventory entry against a second reachable host, or a second local connection name if you have only one machine. Be explicit in your notes which you did.
2. Apply the demo playbook to the group.
3. Change one host by hand and rerun with `--limit` so only that host is corrected.
4. Write the recap into your notes.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does `--limit` change?
2. Why is a failed host not rolled back automatically?
3. Which Lab 01 step stays single-host and manual for now?
4. What does Ansible still own after Terraform creates a machine?

## Resources

- [Inventory patterns](https://docs.ansible.com/ansible/latest/inventory_guide/intro_patterns.html)
- Channel: KodeKloud

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
