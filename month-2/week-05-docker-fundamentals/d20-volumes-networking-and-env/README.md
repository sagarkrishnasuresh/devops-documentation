# d20 — Volumes, Networking & Environment Variables

| | |
| --- | --- |
| Session | 20 of 48 |
| Month | Month 2 |
| Week | Week 5 — Docker Fundamentals |
| Day | 4 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d19 Writing Dockerfiles](../d19-writing-dockerfiles/README.md) · [Next: d21 Docker Compose for Multi-Service Applications](../../week-06-docker-compose-and-registries/d21-docker-compose-multi-service/README.md)

## Purpose

A container filesystem disappears with `docker rm` unless you mount a volume. This hour publishes a port, sets configuration through the environment, and keeps data off the writable layer.

## Outcomes

- Publish a container port to a host port and reach it from the host.
- Pass configuration with an environment variable and with `--env-file`.
- Mount a named volume and show that data survives `docker rm`.
- State why a secret does not belong in `ENV` inside the image.

## Study

### Publish

`-p 8080:8000` maps host port 8080 to container port 8000. The process inside must listen on `0.0.0.0`, not only `127.0.0.1`, or the mapping has nothing to connect to. This is the same listen-address idea as d06.

### Environment

`-e PORT=8000` and `--env-file` inject configuration at run time. `ENV` in the Dockerfile bakes a default into the image. Defaults that are not secret can be baked. Passwords cannot.

### Volumes

A named volume is managed by Docker and outlives the container. A bind mount uses a host path and is how you edit code locally. Database files belong on a volume. The image stays free of that data so the same image can run twice.

### Networks

Containers on the default bridge reach each other by IP. A user-defined bridge gives DNS names. You will use those names in Compose next week. You do not need to publish a database port to the host if only the app container talks to it.

## This hour

1. Run a container that serves a page on container port 8000 and curl it via a published host port.
2. Change the listen port with an environment variable and show the old port refusing connections.
3. Write a file into a named volume, remove the container, start a new one with the same volume, and cat the file.
4. Confirm the secret you used, if any, is not in `docker image history`.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What is wrong with a process that listens only on 127.0.0.1 inside a published container?
2. Which values may be `ENV` in the image, and which must be injected at run time?
3. What remains after `docker rm` if you used a named volume?
4. When should a database port stay unpublished?

## Resources

- [Docker storage](https://docs.docker.com/engine/storage/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
