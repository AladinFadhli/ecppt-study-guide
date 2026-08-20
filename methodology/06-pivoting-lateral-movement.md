# Phase 6 — Pivoting and Lateral Movement

Reaching and compromising systems beyond your initial foothold. At eCPPT level this combines network pivoting (as in eJPT) with AD lateral movement (from phase 5).

> Conceptual and methodological. Practise in your own [lab](../labs/README.md).

---

## Two related ideas

- **Network pivoting** — routing traffic through a compromised host to reach a network segment you couldn't reach directly. A networking problem.
- **Lateral movement** — using credentials/tickets to authenticate to other hosts you *can* reach. An identity problem.

Real engagements need both: pivot to reach an internal segment, then move laterally across it using harvested credentials.

## Network pivoting

The eJPT concepts apply directly: discover additional interfaces and internal ranges on a compromised host, then establish a route inward.

| Technique | Idea |
|---|---|
| **SSH tunnelling** | Local, remote, and dynamic (SOCKS) forwarding through an SSH-accessible host |
| **SOCKS proxy + proxychains** | Route many tools through one tunnel to the internal network |
| **chisel** | Tunnelling when SSH isn't available |
| **Framework routing** | Add a route through a session and run further modules internally |

Workflow: compromise edge host → situational awareness → establish tunnel/route → **enumerate the internal network through the pivot** → exploit → repeat. Step four is the methodology restarting from a new position. Draw the network and keep it updated — this is the antidote to pivoting confusion.

## Lateral movement in AD

Once inside a domain, movement is usually about **credentials and tickets**, not tunnels:
- Pass-the-Hash, Pass-the-Ticket, Overpass-the-Hash (from [phase 5](05-active-directory.md))
- Reusing local admin credentials across hosts
- Remote execution with valid credentials (SMB, WinRM, WMI, scheduled tasks — conceptually)

The enumeration you did tells you *where* your credentials are valid; lateral movement is using them there.

## Combining them

A realistic eCPPT path: web foothold on a DMZ host → pivot into the internal network → enumerate AD → harvest a credential → spray/reuse it laterally → escalate within the domain → domain compromise. Every arrow is a phase of the methodology repeating from a new vantage point.

## Keep the map

The single most valuable habit: a living diagram of hosts, networks, and which credentials work where. In an AD engagement with pivoting, losing track is the main source of wasted time.

## Tools

See [tools/pivoting.md](../tools/pivoting.md) and [tools/active-directory.md](../tools/active-directory.md).

---

## Phase checklist

- [ ] Internal networks discovered from compromised hosts
- [ ] Tunnels/routes established and enumeration run through them
- [ ] Credentials/tickets used for lateral movement where valid
- [ ] Network + credential map kept current
- [ ] Internal and domain targets compromised methodically

➡️ Next: [Phase 7 — Web Application Testing](07-web-application.md)
