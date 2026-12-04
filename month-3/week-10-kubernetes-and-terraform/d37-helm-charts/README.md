# d37 — Helm Charts for Packaging Applications

| | |
| --- | --- |
| Session | 37 of 48 |
| Month | Month 3 |
| Week | Week 10 — Kubernetes Advanced + Infrastructure as Code |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d36 kubectl Essentials, YAML Manifests & Self-Healing](../../week-09-kubernetes-fundamentals/d36-kubectl-yaml-and-self-healing/README.md) · [Next: d38 ConfigMaps, Secrets & Networking Basics](../d38-configmaps-secrets-and-networking/README.md)

## Purpose

Helm packages a set of manifests as a chart and renders them with values for each environment. This hour installs a chart and then templates one of your own from the d36 manifests.

## Outcomes

- Install a chart and list the release.
- Change one value and upgrade the release.
- Template a local chart from your Deployment and Service.
- Uninstall the release and show the objects are gone.

## Study

### Release

A release is a named install of a chart. `helm list -n labs` shows it. `helm uninstall` removes the objects the release created. This is the unit you operate, not a pile of unrelated applies.

### Values

`values.yaml` holds defaults. `--set` or a second values file overrides them for an environment. The image tag belongs here so you are not editing templates to deploy a new SHA.

### Templates

Templates are the manifests with `{{ .Values.image }}` in place of fixed strings. `helm template` renders them locally so you can read the YAML before you install.

### What not to hide

A chart that nobody can render and read is worse than the two manifests you already understand. Keep the first chart thin: Deployment, Service, and the values that differ.

## This hour

1. Vendor-install nothing you cannot uninstall. Prefer a local chart.
2. Create a chart containing the d36 objects, with image and replica count as values.
3. `helm template` and read the output.
4. `helm upgrade --install hello ./chart -n labs`, then change the replica value and upgrade again.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What is a release?
2. Where does the image tag live so the template stays stable?
3. What does `helm template` avoid doing?
4. What does uninstall remove?

## Resources

- [Helm docs](https://helm.sh/docs/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
