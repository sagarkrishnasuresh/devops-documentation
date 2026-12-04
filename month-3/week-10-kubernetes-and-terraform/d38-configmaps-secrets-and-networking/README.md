# d38 — ConfigMaps, Secrets & Networking Basics

| | |
| --- | --- |
| Session | 38 of 48 |
| Month | Month 3 |
| Week | Week 10 — Kubernetes Advanced + Infrastructure as Code |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d37 Helm Charts for Packaging Applications](../d37-helm-charts/README.md) · [Next: d39 Infrastructure as Code Principles & Terraform Basics](../d39-terraform-principles/README.md)

## Purpose

ConfigMaps and Secrets inject configuration into pods. This hour uses both and repeats the network rule: traffic enters through a Service.

## Outcomes

- Mount a ConfigMap as environment variables and as a file.
- Create a Secret and state what it does not protect you from.
- Show a pod receiving config without rebuilding the image.
- Trace a request from a port-forward to a pod through the Service.

## Study

### ConfigMap

A ConfigMap holds non-secret configuration. Pods reference it by name. Changing it does not restart pods by itself. A new pod, or a rollout you trigger, picks up the change.

### Secret

A Secret is a separate object type for credentials. The value is base64 in the manifest, which is encoding, not encryption. Anyone who can `kubectl get secret -o yaml` in that namespace can read it. Do not commit a real secret manifest. Use a local file that is gitignored, or create the object out of band.

### Injection

Environment variables are simple and visible in the process list. A mounted file is better for a credential the process can read from disk. Pick one in the lab and write down the trade-off.

### Path

Client, Service, endpoints, pod IP, container port. If any label or port in that chain is wrong, name which one. Namespace DNS from d35 still applies.

## This hour

1. Create a ConfigMap with `PORT=8080` and a pod that prints it.
2. Change the ConfigMap, restart the pod, and show the new value.
3. Create a Secret from a file you do not commit, mount it, and confirm `git status` does not show the secret.
4. Draw the four hops of the request path in your notes.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Does base64 on a Secret encrypt it?
2. Why might a changed ConfigMap leave the running pod on the old value?
3. Who can read a Secret in the namespace?
4. Name the object that holds the stable address.

## Resources

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
