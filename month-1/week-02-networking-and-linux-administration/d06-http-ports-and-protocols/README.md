# d06 — HTTP/HTTPS, Ports & Protocols

| | |
| --- | --- |
| Session | 6 of 48 |
| Month | Month 1 |
| Week | Week 2 — Networking & Linux Administration |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | NetworkChuck |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d05 Networking Basics: IP Addressing & DNS](../d05-ip-addressing-and-dns/README.md) · [Next: d07 Users, Groups & Process Management](../d07-users-groups-and-processes/README.md)

## Purpose

A port is the number a client adds to an address so the host knows which process should receive the connection. This hour covers that, the HTTP status line you will see for the rest of the program, and the firewall step that Lab 01 requires before UFW is turned on.

## Outcomes

- Explain an IP address, a protocol, and a port as three different facts.
- Show a process listening on TCP 22 with `ss`.
- Read an HTTP status class from a response line.
- Allow TCP 22 in UFW before enabling UFW.

## Study

### Ports

SSH is TCP 22. HTTP is TCP 80. HTTPS is TCP 443. A closed port and a filtered port fail differently: refused means nothing is listening or a reject rule fired; a timeout often means a filter dropped the packet.

### Listening

`ss -lptn` lists listening TCP sockets and, with privileges, the process. Lab 01 requires the SSH daemon to be listening on port 22. `ss -lptn 'sport = :22'` is the check.

### HTTP as the later default

A request has a method and a path. A response has a status. `2xx` succeeded, `3xx` redirects, `4xx` is the client's request, `5xx` is the server. `curl -v` prints the status line. You do not need a web server today; you need to be able to read that line when Docker and Kubernetes expose one.

### UFW without locking yourself out

Enabling UFW with no allow rule drops the SSH session you are using. Lab 01 Part C is explicit: `ufw allow 22/tcp`, then enable, then `ufw status`. Confirm the rule is present before you disconnect.

## This hour

1. Identify every listening TCP port on your lab host and name the one Lab 01 cares about.
2. Say what `connection refused` on port 22 implies before you blame the partner's IP.
3. Run Lab 01 Part C in TASKS.md once `sshd` is installed. Installation itself is d08 if it is missing; the port and firewall checks are this session.
4. Leave key login and `scp` for d08.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What three values identify an SSH connection to a partner?
2. What does `ss` show that `ping` does not?
3. Why is the UFW allow rule created before `ufw enable`?
4. Which HTTP status class means the server failed?

## Resources

- [`ss` manual](https://man7.org/linux/man-pages/man8/ss.8.html)
- [UFW](https://help.ubuntu.com/community/UFW)
- Channel: NetworkChuck

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

Lab 01 Part C, the port and firewall slice, is the task for this session.
