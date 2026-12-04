# d24 — Setting Up a Private Container Registry

| | |
| --- | --- |
| Session | 24 of 48 |
| Month | Month 2 |
| Week | Week 6 — Docker Compose & Registries |
| Day | 4 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d23 Pushing & Pulling Images with Docker Hub](../d23-docker-hub-push-pull/README.md) · [Next: d25 CI/CD Concepts: Build, Test, Deploy Automation](../../week-07-cicd-pipelines/d25-cicd-concepts/README.md)

## Purpose

A private registry holds images that must not be public. This hour runs a registry you control and pushes to it with TLS or with a clearly marked insecure lab exception.

## Outcomes

- Run a registry container and say who can reach it.
- Tag and push an image to that registry's address.
- Pull the same image using the registry address, not Docker Hub.
- State what a registry does not do: it does not run the container.

## Study

### What it is

A registry is an HTTP service that stores layers and manifests. `registry:2` is the reference implementation. Harbor, GitHub Container Registry, ECR, and Artifact Registry are the same role with access control added.

### Addressing

The image name starts with the registry host and port, for example `localhost:5000/hello:lab`. Without that prefix, Docker pushes to Docker Hub.

### TLS

Docker expects HTTPS. A local registry on localhost is the lab case. If you disable TLS checks, limit that setting to this registry's host in the Docker daemon config, and do not copy that config to a shared environment.

### Access

A private registry without authentication is private only by network position. Note who can open the port. Do not publish it past the lab host unless you have added auth.

## This hour

1. Start `registry:2` bound to localhost.
2. Tag the hello image for `localhost:5000/hello:lab` and push it.
3. Remove the local image and pull it from `localhost:5000`.
4. Stop the registry container at the end of the hour and note that the images inside its volume still exist if you mounted one.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. How does Docker decide an image goes to your registry and not to Docker Hub?
2. Does the registry run the application?
3. What is missing if the registry port is open and there is no login?
4. What happens to stored images when the registry container is removed but its volume is not?

## Resources

- [Registry image](https://distribution.github.io/distribution/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
