# Phase 2 — Scanning and Enumeration

The foundation of the whole assessment. At eCPPT level you enumerate more services, more thoroughly, across more hosts — and you start enumerating Active Directory specifically.

---

## Scanning workflow

1. Discover live hosts
2. Full TCP port scan (all ports, every host) plus key UDP services
3. Service and version detection on open ports
4. Deep per-service enumeration

The eJPT lesson holds and matters more here: **do not jump from a discovered service to exploitation.** Enumerate the service first. Scale makes shortcuts tempting and thoroughness more valuable.

## Port and service concepts

TCP connect vs SYN scanning, UDP scanning, and port states (open/closed/filtered) are as in eJPT. The well-known ports still apply, with added attention to the AD-related services (88, 389/636, 445, 464, 3268/3269).

## Per-service enumeration

All the eJPT service enumeration applies (FTP, SSH, SMTP, HTTP, SMB, SNMP, databases, RDP). At eCPPT level, go deeper and add the Windows/AD services:

| Service | Enumerate for |
|---|---|
| **SMB (445)** | Shares, null sessions, users, version issues — often the richest Windows target |
| **LDAP (389/636)** | Directory structure, users, groups, computers, sometimes descriptions with credentials |
| **Kerberos (88)** | Valid usernames; sets up AS-REP and Kerberoasting attacks later |
| **RPC (135)** | Interfaces and endpoint mapping |
| **WinRM (5985/5986)** | Remote management access with valid credentials |
| **MSSQL (1433)** | Databases, credentials, links |

## Enumerating Active Directory (introduction)

Even before compromising anything, a lot of AD enumeration is possible — sometimes unauthenticated, more once you have any valid credential:
- Users and groups via LDAP and SMB
- Password policy (to plan credential attacks without lockout)
- Computers and their roles
- Domain and forest structure

This feeds the [Active Directory phase](05-active-directory.md). The deeper your enumeration, the more the domain reveals of its own weaknesses.

## The mindset

Same as always: every open port is an unanswered question, and when you get stuck later the answer is almost always a service you enumerated too shallowly. In an AD environment, "enumerate more" is doubly true — the domain is enormous and most attack paths are enumeration findings, not exploits.

## Tools

See [tools/scanning-enumeration.md](../tools/scanning-enumeration.md).

---

## Phase checklist

- [ ] Full TCP + key UDP scans on all hosts
- [ ] Version/script scans on open ports
- [ ] Every service enumerated deeply
- [ ] Windows/AD services (SMB, LDAP, Kerberos, RPC, WinRM) enumerated
- [ ] Password policy identified before any credential attack
- [ ] Users, groups, computers catalogued
- [ ] Notes and network map updated

➡️ Next: [Phase 3 — Exploitation](03-exploitation.md)
