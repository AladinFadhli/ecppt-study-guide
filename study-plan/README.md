# eCPPT Study Plan

A structured path assuming you already have eJPT-level skills. Most people need **8–12 weeks**; the Active Directory material is the biggest time sink and the most important. Adjust the calendar, keep the sequence.

If you don't yet have eJPT-level fundamentals, start with the [eJPT guide](https://ine.com/security/certifications/ejpt-certification) first — the eCPPT assumes them.

---

## Weeks 1–2 — Refresh and deepen fundamentals

- Confirm you can enumerate any service thoroughly (revisit [scanning and enumeration](../methodology/02-scanning-enumeration.md))
- Build/refresh your [home lab](../labs/home-lab-setup.md)
- Deepen exploitation: more manual work, msfvenom, adapting standalone exploits ([exploitation](../methodology/03-exploitation.md))
- Practise on medium-difficulty boot-to-root machines

## Weeks 3–4 — Privilege escalation in depth

- Work [post-exploitation](../methodology/04-post-exploitation.md) thoroughly
- Drill Linux and Windows privilege escalation until you can do it manually, not just via scripts
- Learn credential gathering properly — it's the bridge to AD
- Use GTFOBins and LOLBAS as references; understand the mechanisms

## Weeks 5–7 — Active Directory (the core)

Budget the most time here. AD is the defining eCPPT skill.

- Build an [Active Directory lab](../labs/active-directory-lab.md)
- Work through [AD methodology](../methodology/05-active-directory.md) systematically
- Understand Kerberos properly — most AD attacks are Kerberos abuses
- Practise: domain enumeration, graph analysis, AS-REP roasting, Kerberoasting, password spraying, credential dumping, lateral movement, domain escalation
- Use authorised AD-focused platform content for extra reps

**Goal:** compromise a domain end to end in your lab, understanding each step.

## Week 8 — Pivoting and lateral movement

- Work [pivoting and lateral movement](../methodology/06-pivoting-lateral-movement.md)
- Combine network pivoting with AD lateral movement in a multi-network lab
- Practise the full chain: external foothold → pivot → internal AD → domain compromise
- Keep network+credential diagrams throughout

## Week 9 — Web application depth

- Work [web application testing](../methodology/07-web-application.md)
- Focus on turning web flaws into host access and continuing the chain into the network
- PortSwigger Academy for depth if needed

## Weeks 10+ — Integration, reporting, and mock exams

- Read the [reporting](../reporting/README.md) guide; internalise the professional report structure
- Do full end-to-end engagements in your lab and **write complete reports** — the report is a graded deliverable
- Run timed mock assessments against fresh multi-host/AD environments
- Identify weak phases and drill them
- Final pass through the whole [methodology](../methodology/)

---

## Readiness criteria

- [ ] Can enumerate broadly and deeply, unaided
- [ ] Can exploit manually, not only via Metasploit
- [ ] Can escalate privileges on Linux and Windows by hand
- [ ] Understand Kerberos and the core AD attacks
- [ ] Can compromise a domain end to end in a lab
- [ ] Can combine pivoting with AD lateral movement
- [ ] Can turn web flaws into network access
- [ ] Can write a complete, professional penetration test report
- [ ] Have completed full mock engagements with reports

Track progress in [progress-tracker.md](progress-tracker.md).

## Exam-day approach

- **Enumerate exhaustively.** In AD especially, the path is an enumeration finding.
- **Take notes continuously** — hosts, credentials, tickets, paths, evidence. You need them for the report.
- **Keep a living map** of the network and which credentials work where.
- **Understand before you run** — protect the target environment.
- **Budget time for the report.** It's a deliverable, not an afterthought.
