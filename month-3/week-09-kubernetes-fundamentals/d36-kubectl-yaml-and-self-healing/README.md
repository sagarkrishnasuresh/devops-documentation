# d36 — kubectl Essentials, YAML Manifests & Self-Healing

| | |
| --- | --- |
| Session | 36 of 48 |
| Month | Month 3 |
| Week | Week 9 — Kubernetes Fundamentals |
| Day | 4 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d35 Services & Namespaces](../d35-services-and-namespaces/README.md) · [Next: d37 Helm Charts for Packaging Applications](../../week-10-kubernetes-and-terraform/d37-helm-charts/README.md)

## Purpose

`kubectl` is the client. This hour is the short command set you will use for the rest of the cluster weeks, and a precise meaning of self-healing: a controller creates what the object asks for.

## Outcomes

- Use `get`, `describe`, `logs`, `apply`, and `delete -f` without looking them up.
- Apply a manifest from a file and show the object that changed.
- Read a crash loop from `describe` and from logs.
- State which object to edit when a pod is wrong: the controller, not the pod.

## Study

### Commands

`kubectl get pods -n labs -o wide` lists them. `describe` shows events, which is where scheduling and probe failures appear. `logs` shows the process output and `--previous` shows the crashed container. `apply -f` reconciles the file. `delete -f` removes what the file created.

### YAML

Keep manifests in the repository from this hour on. A cluster you only clicked into existence cannot be rebuilt. One file per object, or a single file with `---` separators, both are fine if `apply` sees them.

### Self-healing

A Deployment with `replicas: 2` heals a deleted pod. It does not heal a bad image tag: it will keep creating pods that crash. Healing restores the declared state, including a declared bug. Fix the declaration.

### Probes

A readiness probe stops a Service from sending traffic to a pod that is not ready. A liveness probe restarts a container the kubelet considers stuck. Mis-set liveness probes cause restarts. You should be able to see those restarts in `describe`.

## This hour

1. Put the Deployment and Service manifests in `~/labs/k8s` and apply them from the files.
2. Set the image to a tag that does not exist, describe the pod, and read the event.
3. Fix the tag, apply, and show the rollout finish.
4. Scale to 2, delete one pod, and name the controller that replaced it.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Which command shows Events?
2. Why does self-healing recreate a crash-looping pod?
3. What do you edit to change the image, the pod or the Deployment?
4. What is the difference between a readiness probe and a liveness probe?

## Resources

- [kubectl cheat sheet](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
