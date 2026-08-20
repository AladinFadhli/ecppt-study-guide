# Active Directory Lab

An AD lab is the single most important practice environment for the eCPPT. It lets you run the entire [Active Directory methodology](../methodology/05-active-directory.md) legally against a domain you own.

> Everything here runs on an isolated network you control. Never point AD tooling at a domain you don't own or aren't authorised to test.

## What you're building

A minimal Windows domain:
- **One Domain Controller** (Windows Server) running AD DS, DNS
- **One or two domain-joined workstations/servers** (Windows)
- **Your attacker VM** (Kali/Parrot) on the same isolated network
- Deliberately introduced misconfigurations to practise against

All on a **host-only/internal network**, isolated from your real LAN and the internet.

## Requirements

AD labs are RAM-hungry. A DC plus one or two member hosts plus your attacker VM realistically wants **32 GB** to be comfortable, though you can economise with fewer/smaller VMs. Windows Server and Windows evaluation editions are available for lab use from Microsoft for a time-limited period.

## Approaches

**Manual build** — install Windows Server, promote it to a DC, create users/groups/SPNs, join a workstation, and introduce misconfigurations yourself. Slow, but you learn an enormous amount about how AD actually works, which pays off in both attack and understanding.

**Automated build** — several well-known open-source projects automate standing up a deliberately-vulnerable AD lab with common misconfigurations preconfigured (roastable accounts, ACL issues, credential reuse). Faster to a practising state. Use these to get reps quickly once you understand the basics from a manual build.

## What to practise

Work the full [AD methodology](../methodology/05-active-directory.md):
- Domain enumeration (users, groups, computers, policies, ACLs)
- Graph the domain and find attack paths
- AS-REP roasting and Kerberoasting against accounts you've set up
- Password spraying within the policy you set
- Credential harvesting from compromised members
- Lateral movement with harvested credentials and tickets
- Domain privilege escalation via the misconfigurations you introduced

## Authorised online AD practice

If building a full lab is impractical, several [authorised platforms](practice-targets.md) offer AD-focused labs and machines you're permitted to attack — a legal way to get domain reps without the hardware.

## The reset habit

Snapshot the DC and members before each attack run so you can roll back. AD state is easy to break and tedious to rebuild; snapshots keep you practising.
