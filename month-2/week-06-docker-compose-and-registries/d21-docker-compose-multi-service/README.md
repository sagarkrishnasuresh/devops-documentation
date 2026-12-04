# d21 — Docker Compose for Multi-Service Applications

| | |
| --- | --- |
| Session | 21 of 48 |
| Month | Month 2 |
| Week | Week 6 — Docker Compose & Registries |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d20 Volumes, Networking & Environment Variables](../../week-05-docker-fundamentals/d20-volumes-networking-and-env/README.md) · [Next: d22 Linking App, Database & Cache Containers](../d22-linking-app-database-cache/README.md)

## Purpose

Compose describes a set of containers, their networks, and their volumes in one file so you stop typing long `docker run` lines. This hour is the file format and the lifecycle commands.

## Outcomes

- Write a Compose file with two services on one network.
- Start it in the background and read logs for one service.
- Explain what `depends_on` waits for, and what it does not.
- Remove the stack, including volumes, on purpose.

## Study

### The file

A Compose file has `services`, and usually `volumes`. Each service has `image` or `build`, and optional `ports`, `environment`, and `volumes`. The project name prefixes the resources Compose creates.

### Commands

`docker compose up -d` creates and starts. `docker compose ps` shows the project. `docker compose logs SERVICE` follows one service. `docker compose down` removes containers and the network. `down -v` also removes named volumes, which deletes database data.

### depends_on

It starts dependencies first. It does not wait until a database is ready to accept connections. A real wait is a healthcheck or retry logic in the app. Do not treat a successful `up` as proof the app can query the database.

### One project

Run Compose from the directory of the file, or pass `-f`. Two directories are two projects. Do not point two projects at one host port.

## This hour

1. Turn the single container from d19 into a Compose service and add a second service that only sleeps, on the same network.
2. From the app service, resolve the other service by its Compose service name.
3. Restart one service and show the other stayed up.
4. Bring the project down and show `docker ps` no longer lists it.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does `depends_on` guarantee?
2. What does `docker compose down -v` delete that `down` keeps?
3. How do two services find each other without a published port?
4. Why do two Compose projects conflict when both publish host port 8080?

## Resources

- [Compose specification](https://docs.docker.com/compose/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
