# d31 — Roles, Variables & Templates

| | |
| --- | --- |
| Session | 31 of 48 |
| Month | Month 2 |
| Week | Week 8 — Configuration Management with Ansible |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | KodeKloud |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d30 Writing Ansible Playbooks & Inventories](../d30-ansible-playbooks-and-inventories/README.md) · [Next: d32 Automating Server Setup at Scale](../d32-automating-server-setup-at-scale/README.md)

## Purpose

A role is a playbook split into a known directory layout so a user setup and a directory setup can be reused. Variables and templates fill in the parts that differ per host.

## Outcomes

- Create a role with `tasks/main.yml`.
- Pass a variable from the play and use it in a task.
- Render a template into a file with `ansible.builtin.template`.
- Override a variable for one inventory group.

## Study

### Layout

A role has `tasks`, `handlers`, `templates`, `files`, `defaults`, and `vars`. `defaults` are easy to override. `vars` are not. Start with tasks and defaults.

### Variables

A play sets `vars`. A group sets `group_vars`. A host sets `host_vars`. The same role can create `project_team` on every host and a different admin user where the inventory says so.

### Templates

Jinja templates turn a sudoers drop-in or a config file into text. The template lives in the role. The rendered file is what the host gets. Keep the generated sudoers line as narrow as Lab 01: one command.

### Handlers

A handler runs at the end, and only when a task notifies it. Restarting a service belongs there, so a no-change run does not restart `ssh`.

## This hour

1. Generate a role `lab_users` with one task that creates a group named by a variable.
2. Add a template that writes a two-line file containing the group name.
3. Override the group name for a second play and show the rendered file changed.
4. Add a handler that only runs when the file task reports a change. Prove it skips on the second run.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Where do role defaults sit relative to group variables?
2. What does a template produce that a static file in `files/` does not?
3. When does a handler run?
4. Which Lab 01 file is a template candidate, and how narrow must the rendered sudoers line stay?

## Resources

- [Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- Channel: KodeKloud

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
