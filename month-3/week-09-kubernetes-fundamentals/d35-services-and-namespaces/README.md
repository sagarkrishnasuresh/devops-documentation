# d35 — Services & Namespaces

| | |
| --- | --- |
| Session | 35 of 48 |
| Month | Month 3 |
| Week | Week 9 — Kubernetes Fundamentals |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d34 Pods & Deployments](../d34-pods-and-deployments/README.md) · [Next: d36 kubectl Essentials, YAML Manifests & Self-Healing](../d36-kubectl-yaml-and-self-healing/README.md)

## Purpose

A Service gives a stable address and a DNS name to a changing set of pods. A namespace separates objects in one cluster. This hour publishes the Deployment from d34 inside the cluster and, if you need it, to the local host.

## Outcomes

- Create a Service that selects the Deployment's pods.
- Resolve the Service name from another pod.
- Explain ClusterIP, and when NodePort is only a lab convenience.
- Put the objects in a namespace that is not `default`.

## Study

### Selector

The Service has a selector. Pods with those labels receive traffic. If the labels do not match the template, the Service has no endpoints and connections fail. `kubectl get endpoints` is the check.

### Types

ClusterIP is reachable inside the cluster. NodePort opens a high port on the node. LoadBalancer asks a cloud for an address you may not have locally. Use ClusterIP for the app-to-app path and a local port-forward when you want your browser.

### DNS

CoreDNS answers `SERVICE.NAMESPACE.svc.cluster.local`. From a pod in the same namespace the short name is enough. `localhost` is still the pod itself, the same mistake as in Compose.

### Namespaces

A namespace is a naming boundary and a place to attach quotas and policy later. It is not, by itself, a security boundary against a privileged pod. Lab work goes in `labs`, not in `kube-system`.

## This hour

1. Apply a Service for the d34 Deployment in namespace `labs`.
2. Run a temporary pod and `wget` the Service name.
3. Break the selector on purpose, observe empty endpoints, and fix it.
4. Port-forward the Service and open it from the host, then stop the port-forward.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does the Service selector have to match?
2. Why does the pod IP not belong in the client config?
3. What does a namespace not guarantee?
4. Which Service type is enough inside the cluster?

## Resources

- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
