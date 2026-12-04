# d17 — Containers vs. Virtual Machines

| | |
| --- | --- |
| Session | 17 of 48 |
| Month | Month 2 |
| Week | Week 5 — Docker Fundamentals |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d16 Agile & Scrum: Ceremonies, Sprints & Backlogs](../../../month-1/week-04-scripting-and-agile/d16-agile-and-scrum/README.md) · [Next: d18 Images, Layers & the Container Lifecycle](../d18-images-layers-and-lifecycle/README.md)

## Purpose

A virtual machine virtualises hardware and runs a guest kernel. A container virtualises the process environment and shares the host kernel. This hour decides which boundary you need before you write a Dockerfile.

## Outcomes

- State what a VM isolates that a container does not.
- State what an image is, separate from a running container.
- Give one job in this program that belongs in a container and one that stays a VM.
- Name the week 1 host as the place containers will run.

## Study

### The boundary

A VM has its own kernel, its own init, and its own package database. A container is a process tree with its own filesystem view, its own network namespace, and a shared kernel. A kernel exploit is a container escape in a way it is not a VM escape.

### What you package

You package an application process and its libraries in an image. You do not package the lab's SSH daemon or the host firewall. Those stay on the VM you have been administering.

### When the VM remains

The partner SSH exercise, users, and UFW are host concerns. Containers do not replace d07 or d08. They give the application a repeatable filesystem so the pipeline in week 7 can build the same thing twice.

### Cost of the word

Calling every process a container hides whether you have isolation. This hour's test is to point at a process and say whether it is in a container, a VM, or both.

## This hour

1. Draw host, VM, container, and process as four nested or sibling boxes and label the kernel.
2. List Lab 01's pieces and mark each 'host' or 'later container'. `sshd` and `ufw` are host. `hello.py` is a candidate to containerise in week 5.
3. Write one sentence on why `chmod` inside a container does not fix the host file mode.
4. Answer the study checks.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does the container share with the host?
2. Why does Lab 01 stay a host lab?
3. What will week 5 package that week 2 configured on the host?
4. Does a container have its own kernel?

## Resources

- [OCI overview](https://opencontainers.org/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
