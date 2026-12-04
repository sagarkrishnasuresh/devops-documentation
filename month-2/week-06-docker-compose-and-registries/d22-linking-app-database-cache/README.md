# d22 — Linking App, Database & Cache Containers

| | |
| --- | --- |
| Session | 22 of 48 |
| Month | Month 2 |
| Week | Week 6 — Docker Compose & Registries |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d21 Docker Compose for Multi-Service Applications](../d21-docker-compose-multi-service/README.md) · [Next: d23 Pushing & Pulling Images with Docker Hub](../d23-docker-hub-push-pull/README.md)

## Purpose

This hour is the pattern you will reuse in the capstone: an application, a database with a volume, and a cache. They talk on the Compose network. Only the application port is published.

## Outcomes

- Run an app, Postgres or MariaDB, and Redis from one Compose file.
- Put the database files on a named volume.
- Give the app the database address as the service name, not as localhost.
- Prove the cache and the database are not reachable from the host, only from the app network.

## Study

### Names

Inside the Compose network, `db` resolves to the database container. `localhost` inside the app container is the app container itself. The error 'connection refused to localhost:5432' from the app means the URL is wrong, not that Postgres is down.

### State

The database service uses a named volume mounted at its data directory. The image stays generic. Removing the container does not remove the volume unless you ask.

### Cache

Redis is the same shape: a service, no host port, a password via the environment if you set one. The app receives `REDIS_HOST=redis`.

### What you publish

Publish the app port only. Publishing the database to `0.0.0.0` on a lab machine that also has UFW disabled exposes it beyond the exercise.

## This hour

1. Write a Compose file with three services and start it.
2. From the app container, open a TCP connection to `db` on its port and to `redis` on 6379.
3. From the host, show those ports are not listening on the host interfaces.
4. `down` without `-v`, then `up` again, and show a row you inserted is still there.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Why is `localhost` the wrong database host inside the app container?
2. Which service's port is published to the host, and why the others are not?
3. What stores the rows across `docker compose down` without `-v`?
4. Where does the database password come from at run time?

## Resources

- [Compose networking](https://docs.docker.com/compose/how-tos/networking/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
