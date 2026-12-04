# d34 — Pods & Deployments

| | |
| --- | --- |
| Session | 34 of 48 |
| Month | Month 3 |
| Week | Week 9 — Kubernetes Fundamentals |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d33 Why Orchestration? Cluster Architecture](../d33-orchestration-and-cluster-architecture/README.md) · [Next: d35 Services & Namespaces](../d35-services-and-namespaces/README.md)

## Purpose

A pod is the smallest object you run. A Deployment owns a set of identical pods and replaces them when the template changes. This hour creates both and watches a pod come back after you delete it.

## Outcomes

- Run a pod from a manifest and get its logs.
- Explain why you do not create one-off pods for anything you want replaced.
- Create a Deployment with two replicas.
- Delete one pod and show the Deployment creating another.

## Study

### Pod

A pod is one or more containers that share a network namespace and volumes. They are scheduled together. The pod IP changes when the pod is recreated. You do not target a pod IP from outside the cluster.

### Deployment

The Deployment stores a pod template and a replica count. The ReplicaSet it owns creates pods. You edit the Deployment. You do not edit pods to change the application.

### Self-healing preview

Delete a pod. The ReplicaSet sees the count is low and starts a pod. That is the behaviour d36 names. If you delete the Deployment, the pods go away and stay away.

### Manifest shape

Every object has `apiVersion`, `kind`, `metadata`, and `spec`. `metadata.name` is how you will refer to it. Labels on the template must match the selector.

## This hour

1. Start the local cluster if it is not up.
2. Apply a Deployment of two `nginx` or `python` pods in a namespace you created for labs.
3. Delete one pod and show a new one in `kubectl get pods`.
4. Delete the Deployment and show the pods are gone.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Why is a pod IP a bad thing to write down?
2. What owns the pods you created?
3. What happens when you delete a pod the Deployment still wants?
4. Which four keys does every manifest have?

## Resources

- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
