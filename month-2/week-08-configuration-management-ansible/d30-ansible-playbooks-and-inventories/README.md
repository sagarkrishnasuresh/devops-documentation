# d30 — Writing Ansible Playbooks & Inventories

| | |
| --- | --- |
| Session | 30 of 48 |
| Month | Month 2 |
| Week | Week 8 — Configuration Management with Ansible |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | KodeKloud |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d29 Configuration Management Principles & Idempotency](../d29-configuration-management-and-idempotency/README.md) · [Next: d31 Roles, Variables & Templates](../d31-ansible-roles-variables-templates/README.md)

## Purpose

An inventory names the hosts. A playbook names the desired tasks. This hour writes both for a single lab host and runs them with `--check` before they change anything.

## Outcomes

- Write an inventory with one host and a connection you can explain.
- Write a playbook that uses modules, not raw shell, for a package, a user, and a file.
- Run `ansible-playbook --check` and read the diff.
- Run it for real, then run it again and show zero changes.

## Study

### Inventory

The simplest inventory is an INI file with a group and a host, plus `ansible_user`. For a local drill, `ansible_connection=local` targets the machine you are on. For the partner host, the connection is SSH and uses the key from Lab 01.

### Playbook

A play selects `hosts`, becomes a user, and lists `tasks`. Each task calls a module: `ansible.builtin.apt` or `dnf`, `ansible.builtin.user`, `ansible.builtin.file`. `ansible.builtin.command` is the fallback when no module exists, not the default.

### Check mode

`--check` asks modules to report what they would change. Not every command module supports it. Read the output before you apply a playbook that touches users.

### The lab target

When the Lab 01 playbook is added to this lesson, it should converge a host on the end state from d29. Until that exercise is written, practice modules on `~/labs/ansible` paths, not on `/opt/devops_lab`, so the live lab stays intact.

## This hour

1. Install `ansible` and confirm `ansible --version`.
2. Write an inventory and a playbook that create `~/labs/ansible/demo` with mode `0750`.
3. Run check mode, then apply, then apply again.
4. Change the mode by hand and show the next run puts it back.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does the inventory decide that the playbook does not?
2. Why is a file module better than `command: chmod`?
3. What did the second run report?
4. Why are you practicing under `~/labs/ansible` before rewriting `/opt/devops_lab`?

## Resources

- [Ansible user guide](https://docs.ansible.com/ansible/latest/playbook_guide/index.html)
- Channel: KodeKloud

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

A full Lab 01 playbook will be added to TASKS.md with this lesson. Practice stays outside `/opt/devops_lab` until that exercise is written.
