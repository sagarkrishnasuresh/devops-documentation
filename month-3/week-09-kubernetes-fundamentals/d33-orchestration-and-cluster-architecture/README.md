# d33 — Why Orchestration? Cluster Architecture

| | |
| --- | --- |
| Session | 33 of 48 |
| Month | Month 3 |
| Week | Week 9 — Kubernetes Fundamentals |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d32 Automating Server Setup at Scale](../../../month-2/week-08-configuration-management-ansible/d32-automating-server-setup-at-scale/README.md) · [Next: d34 Pods & Deployments](../d34-pods-and-deployments/README.md)

## Purpose

Orchestration restarts and places containers when a single Compose host is no longer the boundary. This hour is the control plane and the node, in enough detail to read a later `kubectl` error.

## Outcomes

- Say what Compose on one host does not do.
- Name the API server, etcd, the scheduler, the kubelet, and a worker node.
- Explain that you talk to the API server, not to a container runtime on a node you picked.
- State what this program will use as a cluster: a local one is enough.

## Study

### The limit of one host

Compose restarts a container on the same machine. It does not place work on a second machine or keep a declared replica count across failures of the host. That is the gap orchestration fills.

### Control plane

The API server is the front door. etcd stores the cluster state. The scheduler chooses a node. Controller managers reconcile desired objects with running ones. You will not administer etcd by hand in this program.

### Nodes

A worker runs the kubelet, which starts the pods the API assigned to it, and a container runtime. A single-node cluster runs both roles and is the right lab. Production hardware is not the point of week 9.

### Desired state, again

You submit an object. Controllers change the cluster until it matches. This is the same idea as Ansible, applied to pods instead of packages.

## This hour

1. Install a local cluster tool you can delete (`kind`, `minikube`, or `k3d`) only if you want a head start on d34. Otherwise draw the components and label which process you will invoke (`kubectl`).
2. Write one sentence on why you will not SSH to a node to start a container once the cluster exists.
3. Name the component that stores objects.
4. Answer the study checks.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What failure does Compose on one host leave unhandled?
2. Which component do you send YAML to?
3. What does the kubelet do?
4. Why is a one-node cluster enough for this week?

## Resources

- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
