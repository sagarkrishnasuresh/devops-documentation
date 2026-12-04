# d23 — Pushing & Pulling Images with Docker Hub

| | |
| --- | --- |
| Session | 23 of 48 |
| Month | Month 2 |
| Week | Week 6 — Docker Compose & Registries |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d22 Linking App, Database & Cache Containers](../d22-linking-app-database-cache/README.md) · [Next: d24 Setting Up a Private Container Registry](../d24-private-container-registry/README.md)

## Purpose

A registry stores images. Docker Hub is the public one this hour uses. You tag an image with a name you are allowed to push, and you pull it on a second machine or after a local delete.

## Outcomes

- Log in to a registry without putting the password in the shell history more than once.
- Tag a local image as `NAMESPACE/NAME:TAG`.
- Push it and pull it back after removing the local copy.
- Explain why `latest` is a weak tag for anything you will deploy twice.

## Study

### Names

An image name is registry, namespace, repository, and tag. Docker Hub is the default registry. `hello:lab` is local only until you retag it as `yourname/hello:lab`.

### Auth

`docker login` stores a credential for the registry. Use an access token if the account has one, and do not commit it. `~/.docker/config.json` holds the login. Treat that file as a secret.

### Push and pull

`docker push` uploads layers that the registry does not already have. `docker pull` downloads them. After `docker rmi` locally, a pull is the proof the registry has the image.

### Tags

Pin a tag you can say out loud, such as a date or a git short hash. `latest` moves. Week 7's pipeline will tag with the commit so the running image matches a git revision.

## This hour

1. Build the d19 image if it is gone, tag it for your Docker Hub namespace, and push it.
2. Remove the local tag and pull the same tag.
3. Show the digest from `docker image inspect` matches on a second pull.
4. Log out when the hour ends if this is a shared lab machine.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Which part of the image name makes it pushable to your account?
2. What remains on the registry after you delete the local image?
3. Why will the pipeline avoid a floating `latest` tag?
4. Where does `docker login` store the credential?

## Resources

- [Docker Hub](https://docs.docker.com/docker-hub/)
- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
