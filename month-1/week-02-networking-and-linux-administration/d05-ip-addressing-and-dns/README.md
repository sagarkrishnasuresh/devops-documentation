# d05 — Networking Basics: IP Addressing & DNS

| | |
| --- | --- |
| Session | 5 of 48 |
| Month | Month 1 |
| Week | Week 2 — Networking & Linux Administration |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | NetworkChuck |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d04 File Permissions, Ownership & Text Editors](../../week-01-it-devops-and-linux-basics/d04-permissions-ownership-and-editors/README.md) · [Next: d06 HTTP/HTTPS, Ports & Protocols](../d06-http-ports-and-protocols/README.md)

## Purpose

Before SSH works you have to say which machine you mean. This hour is IPv4 addressing on a host, the default route, and the difference between a name and an address. The partner exercise in Lab 01 starts from the address you find here.

## Outcomes

- Read your own IPv4 address and prefix length from `ip addr`.
- Explain a private address, localhost, and a default route.
- Resolve a name with the system resolver and say which file or server answered.
- Give a partner the address they will use for port 22, not a hostname you have not checked.

## Study

### Address and prefix

`ip -4 addr` shows the interface, the address, and the prefix, for example `192.168.1.20/24`. The prefix says which other addresses are on-link. `127.0.0.1` is localhost and is not the address a partner uses.

### Private ranges

`10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16` are private. Lab machines almost always sit in one of these. The address you hand your partner is the one on the interface that faces them, not the address on `lo`.

### Route

`ip route` shows the default route. Traffic that is not on-link goes there. If two VMs cannot see each other, the first check is whether they share a network, not whether SSH is installed.

### Names

`getent hosts NAME` uses the same resolver the system uses. `/etc/hosts` is local and overrides DNS for the names listed there. Do not put a partner's address in a task answer unless you have just read it from their machine.

## This hour

1. Record the IPv4 address and prefix of the interface you will use for the pair exercise.
2. Show the default route and name the gateway.
3. Resolve `localhost` with `getent hosts localhost` and explain why that result is useless to your partner.
4. Write the partner-facing address in your session notes so d06 and d08 do not have to rediscover it.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Which address do you give a partner, and which one do you keep for local tests?
2. What does `/24` change about who is on-link?
3. What does `getent hosts` consult that a guess does not?
4. Where is the default route printed?

## Resources

- [`ip` manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- Channel: NetworkChuck

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

An exercise file has not been added. The address from this lesson is required by Lab 01 Parts C and D.
