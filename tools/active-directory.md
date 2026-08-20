# Active Directory Tools

For the [Active Directory](../methodology/05-active-directory.md) and [lateral movement](../methodology/06-pivoting-lateral-movement.md) phases.

> Use only against a domain you own or are explicitly authorised to test. These are standard, publicly-documented tools used in professional AD assessments.

## Enumeration and analysis

| Tool | Purpose |
|---|---|
| **BloodHound / SharpHound** | Collects AD data and graphs attack paths to high-value targets. Turns enumeration into a visual map of how to reach Domain Admin |
| **ldapsearch** | Query LDAP directly for users, groups, computers, attributes |
| **enum4linux-ng** | Broad SMB/AD enumeration |
| **rpcclient** | Enumerate users, groups, and policy over RPC |
| **PowerView** | PowerShell-based domain enumeration from a compromised Windows host |
| **windapsearch** | LDAP enumeration of users, groups, computers |
| **BloodHound.py** | Python-based collector, run remotely with credentials |

The single most valuable concept: **BloodHound-style graph analysis turns exhaustive enumeration into visible attack paths.** AD compromise is usually a path someone found, not an exploit someone ran.

## Credential and ticket tooling (conceptual)

| Tool | Purpose |
|---|---|
| **impacket suite** | A collection implementing many AD protocols and techniques — enumeration, roasting, remote execution, ticket handling. The standard toolkit for AD work from Linux |
| **CrackMapExec / NetExec** | Enumerate and test credentials across many hosts (SMB/WinRM/LDAP/MSSQL); a swiss-army knife for AD |
| **Kerberoasting/AS-REP tooling** | Request and extract crackable Kerberos material for offline cracking |
| **Rubeus** | Windows Kerberos abuse toolkit (ticket requests, roasting) |
| **hashcat / john** | Crack the material harvested by the above, offline |

## The discipline

These tools are powerful and largely indistinguishable from real attacker tooling — which is exactly why the [ethics](../ETHICS.md) rules are absolute. Use them only in a lab you own or an engagement you're authorised for. Understanding what they do is also understanding how defenders detect them, which is part of being a professional.

## Practise in a lab

Build an AD lab (see [labs/active-directory-lab.md](../labs/active-directory-lab.md)) and run all of this against domains you control. That's how you learn it legally and thoroughly.
