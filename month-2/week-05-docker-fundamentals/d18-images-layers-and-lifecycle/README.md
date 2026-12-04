# d18 — Images, Layers & the Container Lifecycle

| | |
| --- | --- |
| Session | 18 of 48 |
| Month | Month 2 |
| Week | Week 5 — Docker Fundamentals |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d17 Containers vs. Virtual Machines](../d17-containers-vs-virtual-machines/README.md) · [Next: d19 Writing Dockerfiles](../d19-writing-dockerfiles/README.md)

## Purpose

An image is a stacked set of filesystem layers. A container is a running instance with a thin writable layer on top. This hour uses the Docker CLI to pull, run, stop, and remove, and to read what each command changed.

## Outcomes

- Pull an image and show its layers.
- Run a container, exec into it, stop it, and remove it.
- Explain why deleting a file in a running container does not shrink the image.
- Name the difference between `docker stop` and `docker rm`.

## Study

### Image

`docker pull` fetches layers addressed by a digest. A tag such as `ubuntu:24.04` is a pointer that can move. `docker image history` shows the layers you will later write as Dockerfile lines.

### Container

`docker run --name lab -d IMAGE COMMAND` creates the writable layer and starts the process. `docker ps` is running only. `docker ps -a` includes stopped containers. `docker exec` starts a second process in the same namespaces.

### Stop versus remove

`docker stop` sends SIGTERM to the main process, then SIGKILL if it ignores it. The container object remains. `docker rm` deletes the writable layer. `docker rmi` deletes the image and fails while a container still references it.

### Lifecycle you will repeat

pull or build, run, logs, exec, stop, rm. Week 5's later hours add build and volumes. Do not leave unnamed containers running after the hour.

## This hour

1. Install Docker from the distro or the official Docker package source for your OS, and run `docker version`.
2. Pull `debian:bookworm-slim`, run it with `sleep 300`, and show it in `docker ps`.
3. Exec `ls` inside it, stop it, and show the difference between `docker ps` and `docker ps -a`.
4. Remove the container. Confirm the image is still present.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does a tag point at?
2. Which layer disappears when you `docker rm` a container?
3. Which signal does `docker stop` send first?
4. Why can `docker rmi` fail while `docker ps -a` still shows a container?

## Resources

- [Docker engine overview](https://docs.docker.com/get-started/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
