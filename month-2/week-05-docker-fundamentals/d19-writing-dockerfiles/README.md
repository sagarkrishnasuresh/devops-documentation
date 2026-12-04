# d19 — Writing Dockerfiles

| | |
| --- | --- |
| Session | 19 of 48 |
| Month | Month 2 |
| Week | Week 5 — Docker Fundamentals |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d18 Images, Layers & the Container Lifecycle](../d18-images-layers-and-lifecycle/README.md) · [Next: d20 Volumes, Networking & Environment Variables](../d20-volumes-networking-and-env/README.md)

## Purpose

A Dockerfile is the recipe for an image. This hour writes one for a small Python program, uses the layer cache on purpose, and runs the process as a user that is not root.

## Outcomes

- Write a Dockerfile whose `FROM` line pins a base image.
- Explain the cache behaviour of `RUN` versus a changed `COPY`.
- Use `CMD` for the default process and say how `ENTRYPOINT` differs.
- Create a non-root user in the image and run as that user.

## Study

### Instructions you need

`FROM`, `WORKDIR`, `COPY`, `RUN`, `USER`, `CMD`. `RUN` executes at build time and adds a layer. `CMD` is the default process at run time and does not run during the build.

### Cache

Docker reuses a layer when the instruction and its inputs have not changed. Copy dependency manifests and install them before you copy the rest of the source, so a code-only edit does not reinstall packages.

### Process

`CMD ["python3", "app.py"]` is the exec form and does not invoke a shell. The shell form runs via `/bin/sh -c`. Prefer the exec form so signals reach your process. `ENTRYPOINT` is the fixed command; `CMD` supplies arguments to it.

### User

A `USER` line after the files are in place means the container process is not root. File modes in the image still have to let that user read the application. This is the same least-privilege rule as Lab 01, applied to an image.

## This hour

1. Write `~/labs/docker/hello` with a one-file Python program and a Dockerfile that starts it.
2. Build it twice and show the second build using cache.
3. Change only the Python file, build again, and show that the dependency layer was reused.
4. Run it and confirm `id` inside the container is not uid 0. Remove the container when you are done.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Which instruction runs at build time?
2. Why does copying the whole source before installing dependencies hurt the cache?
3. What is the exec form of `CMD`?
4. What does `USER` change, and what does it leave to the file mode?

## Resources

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
