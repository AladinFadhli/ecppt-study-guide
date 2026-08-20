# Phase 5 — Active Directory Penetration Testing

The defining addition of eCPPT v3 and the area most people underestimate. This guide covers AD attack **concepts and methodology** — what each technique is, why it works, and how it fits the kill chain — so you understand and can defend against them, and reproduce them in your own lab.

> Conceptual and methodological. Practise only in an AD lab you own (see [labs](../labs/active-directory-lab.md)).

---

## Why Active Directory matters

Active Directory is how most organisations manage identity. It's a single, sprawling, interconnected system, which makes it both central to defenders and rich in attack paths for testers. AD attacks are less about software exploits and more about **abusing legitimate features and misconfigurations** — which is exactly why enumeration matters so much.

## Core AD concepts you must understand

Before attacking anything, understand the structure:

| Concept | What it is |
|---|---|
| **Domain** | A collection of objects (users, computers, groups) under one administrative boundary |
| **Domain Controller (DC)** | The server running AD; holds the database of all objects |
| **Forest** | One or more domains sharing a schema and trust |
| **Organisational Units (OUs)** | Containers for organising and delegating objects |
| **Kerberos** | The primary authentication protocol; understanding it underlies most AD attacks |
| **NTLM** | Legacy authentication still widely present |
| **Group Policy (GPO)** | Centralised configuration; misconfigurations are attack paths |
| **Service Principal Names (SPNs)** | Link services to accounts; central to Kerberoasting |
| **Domain/Enterprise Admins** | The high-value groups; effectively "game over" |

Kerberos in particular repays real study — a large share of AD attacks are abuses of how Kerberos issues and validates tickets.

## The AD attack methodology

AD testing follows a loop: enumerate → find a weakness → gain or escalate credentials/access → enumerate again from the new position → repeat until domain compromise.

### 1. Domain enumeration
With any domain context (even a low-privileged user), enumerate exhaustively: users, groups, computers, group memberships, password policy, trusts, GPOs, ACLs, and the relationships between them. **This is where attack paths are discovered** — AD compromise is usually an enumeration finding, not an exploit. Tools that map the domain graph (BloodHound-style analysis) turn this enumeration into visible attack paths.

### 2. Credential access techniques (conceptual)

| Technique | The idea (why it works) |
|---|---|
| **AS-REP Roasting** | Accounts without Kerberos pre-authentication let you request crackable material offline |
| **Kerberoasting** | Any authenticated user can request service tickets for SPN accounts; the tickets are crackable offline into the service account's password |
| **Password spraying** | One common password against many enumerated users, within the password policy to avoid lockout |
| **Credential dumping** | Extracting hashes and secrets from a compromised host (conceptually — from the local store, cache, or memory) |

### 3. Lateral movement (conceptual)

| Technique | The idea |
|---|---|
| **Pass-the-Hash** | Authenticate with an NTLM hash without knowing the plaintext |
| **Pass-the-Ticket** | Reuse a Kerberos ticket to move as another identity |
| **Overpass-the-Hash** | Use an NTLM hash to obtain Kerberos tickets |
| **Reusing local admin credentials** | A shared local admin password across hosts enables sweeping movement |

The recurring theme: AD lets you **move by reusing credentials and tickets**, not by exploiting bugs. Once you understand that, the techniques cohere into one idea expressed many ways.

### 4. Privilege escalation within the domain
Abusing misconfigurations that enumeration reveals: excessive ACLs and delegation rights, dangerous group memberships, GPO abuse, and Kerberos delegation misconfigurations. Each is a legitimate feature turned against the domain.

### 5. Domain dominance (conceptual)
Techniques that represent full compromise — Golden and Silver Tickets, DCSync-style replication abuse. Understand what these *represent* (total, persistent control) and why defenders fear them, rather than treating them as buttons to press. In a professional test they demonstrate maximum impact and must be handled carefully and within scope.

## The defender's view

Because AD attacks abuse legitimate functionality, understanding them is also understanding how to **detect and prevent** them — least privilege, tiered administration, monitoring for roasting and abnormal ticket activity, and cleaning up ACLs and stale accounts. This dual perspective is what makes a professional pentester valuable, and it's genuinely useful knowledge beyond the exam.

## Tools

See [tools/active-directory.md](../tools/active-directory.md) for enumeration and analysis tooling. Everything is to be used only against a domain you own or are authorised to test.

---

## Phase checklist

- [ ] Understood domain/forest structure and Kerberos basics
- [ ] Enumerated users, groups, computers, policies, trusts, ACLs
- [ ] Mapped attack paths (graph analysis)
- [ ] Identified roastable accounts and spray opportunities within policy
- [ ] Understood the lateral-movement techniques available from your position
- [ ] Identified domain privilege-escalation misconfigurations
- [ ] Recorded every credential, path, and finding with evidence

➡️ Next: [Phase 6 — Pivoting and Lateral Movement](06-pivoting-lateral-movement.md)
