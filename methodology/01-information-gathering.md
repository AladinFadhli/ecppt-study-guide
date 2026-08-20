# Phase 1 — Information Gathering

At eCPPT level, reconnaissance is the same discipline as eJPT but applied to larger, more realistic environments. The fundamentals don't change; the scale and thoroughness required go up.

---

## Passive vs active

- **Passive** — no direct interaction with target systems (WHOIS, DNS, certificate transparency, OSINT). Invisible to the target.
- **Active** — direct interaction (host discovery, scanning, banner grabbing). Richer, but logged.

In professional work, passive recon comes first and stays strictly within scope. Everything you learn narrows where active tools point.

## What you're building

A complete picture of the attack surface: domains and subdomains, live hosts, exposed services and versions, technologies in use, and — for eCPPT specifically — any early signals of an **Active Directory environment** (domain controllers, Windows hosts, Kerberos/LDAP services, domain naming).

## DNS and domain reconnaissance

The record types and techniques from eJPT still apply — A/AAAA, MX, NS, TXT, CNAME, PTR, and the zone-transfer (AXFR) check against discovered name servers. In an AD context, DNS is doubly important: **domain controllers are usually DNS servers**, and DNS records frequently reveal the domain structure, controllers, and key hosts.

## Spotting an Active Directory environment early

Signals that you're facing AD, which shapes the whole engagement:
- Windows hosts clustered together
- Services on 88 (Kerberos), 389/636 (LDAP/LDAPS), 445 (SMB), 464 (kpasswd), 3268/3269 (Global Catalog)
- A consistent internal domain name in DNS and certificates
- One or more hosts behaving like domain controllers

Recognising this early lets you plan for the AD-specific methodology in [phase 5](05-active-directory.md).

## Note-taking at scale

Larger environments make disciplined notes essential, not optional. One record per host, a master host/service list, a running credential list, and a network map you update as you go. Your report is assembled from these notes — and in a bigger environment, memory alone will fail you.

## Tools

See [tools/reconnaissance.md](../tools/reconnaissance.md).

---

## Phase checklist

- [ ] Scope confirmed in writing
- [ ] DNS enumerated; zone transfer tested
- [ ] Subdomains and attack surface mapped
- [ ] Live hosts discovered
- [ ] Active Directory presence assessed
- [ ] Structured notes and initial network map started

➡️ Next: [Phase 2 — Scanning and Enumeration](02-scanning-enumeration.md)
