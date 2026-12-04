# Tasks — d06 HTTP/HTTPS, Ports & Protocols

| | |
| --- | --- |
| Lesson | [README.md](README.md) |
| Lab | 01 — Users, permissions, scripts, and SSH |
| Part | C of D |
| Continues in | [d08 Part D](../d08-packages-services-and-ssh/TASKS.md) |

Lab 01 is one exercise taught across four lessons. Do the parts in this order.

| Order | Session | File | What you do |
| --- | --- | --- | --- |
| 1 | d07 | Users, groups, sudo | Create tester, developer, devops, and `project_team` |
| 2 | d04 | Permissions and text | Directory, modes, `grep` / `sed` / `awk`, executable `hello.py` |
| 3 | d06 | Ports and firewall | Prove port 22 is listening and allowed before UFW is enabled |
| 4 | d08 | Services and SSH | Key login, `scp`, then delete tester |

Ground rules for every part:

- `chmod 777` is banned. Use the mode named in the step.
- Never edit `/etc/sudoers` with `vi` or `nano`. Use `visudo` or `visudo -f`.
- Prefer `getent` over reading `/etc/passwd` or `/etc/group` directly.
- On a permission or SSH error, read the message and fix the cause. Do not bypass it with a root shell.
- Do not delete `developer` or `devops`. Only Part D deletes `tester`, and only as the last step.


## Part C — Port 22 and the firewall

Key login, the partner account, and `scp` are Part D. This part only proves the port and the firewall. If `sshd` is not installed yet, install and enable it with the package steps on d08, then return here. Do not enable UFW before the allow rule exists.

### C1. Listening socket

- Show sshd listening on TCP 22.

```bash
sudo ss -lptn 'sport = :22'
```

A line with `:22` and `sshd` is the pass. `connection refused` from a client means this check failed.

### C2. Firewall, without locking yourself out

- Allow TCP 22, then enable UFW, then print the status.
- If you are connected over SSH already, confirm the allow rule is listed before you enable UFW.

```bash
sudo ufw allow 22/tcp
sudo ufw status
sudo ufw enable
sudo ufw status
```

`22/tcp ALLOW` must be visible. If this distro does not use UFW, write the firewall tool it does use, allow TCP 22 there, and record the command in the notes. Do not skip the rule.

### C3. Address and reachability

- Read the IPv4 address your partner will use. It is not `127.0.0.1`.

```bash
ip -4 addr
```

- From the partner machine, check TCP 22 on that address.

```bash
nc -vz PARTNER_IP 22
```

`nmap` or `ssh -v` is an acceptable substitute if `nc` is not installed. The result you want is a successful TCP connection, not only a ping.

### C4. HTTP reading drill

This is the protocol half of the session title. It does not change Lab 01 state.

- Fetch any HTTP or HTTPS URL with `curl -sI` and name the status class (`2xx`, `3xx`, `4xx`, or `5xx`).

```bash
curl -sI https://example.com | head -n 1
```

## Expected outcome

sshd is listening on port 22. The firewall allows `22/tcp` and is enabled. Your partner can open TCP 22 to your lab address. You have not created their account and you have not copied keys; that is d08.

## Notes

<!-- Address you gave your partner, and the firewall command if it was not UFW. -->
