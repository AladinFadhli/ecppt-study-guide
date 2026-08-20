# eCPPT — eLearnSecurity Certified Professional Penetration Tester Study Guide

Free, open study material for INE Security's **eCPPT** certification: methodology notes, tool reference, lab setup guides, and reporting templates.

> **Legal and ethical use only.** Read [ETHICS.md](ETHICS.md) first. Only ever test systems you own or have written permission to test.

> **No exam content.** Written from published objectives and general methodology, never from actual exam tasks (which are under NDA). See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## About the exam

The eCPPT is INE's **intermediate**, fully hands-on penetration testing certification — the step up from eJPT. It validates that you can conduct a professional penetration test end to end and produce a professional report.

| | |
|---|---|
| **Provider** | INE Security (formerly eLearnSecurity) |
| **Level** | Intermediate / professional |
| **Format** | Hands-on practical exam plus a professional report |
| **Prerequisites** | eJPT-level skills strongly recommended |
| **Associated course** | INE's Penetration Testing Professional (PTP) learning path |

> **Version note (v3):** the current eCPPT (v3) was substantially revised. Compared with v2 it added heavy **Active Directory** content, moved to a shorter time-boxed exam delivered in a browser-based environment, and de-emphasised the standalone buffer-overflow and manual-pivoting focus that defined v2. Because reviews of the transition vary and INE continues to adjust it, **confirm the current format and objectives on the [official exam page](https://ine.com/security/certifications/ecppt-certification)** before you rely on any breakdown here.

## What the eCPPT covers

Based on the current published objectives, the exam emphasises:

| Area | Covered in |
|---|---|
| Reconnaissance and enumeration | [methodology/01](methodology/01-information-gathering.md), [02](methodology/02-scanning-enumeration.md) |
| Initial access and exploitation | [methodology/03](methodology/03-exploitation.md) |
| Post-exploitation and privilege escalation | [methodology/04](methodology/04-post-exploitation.md) |
| **Active Directory penetration testing** | [methodology/05](methodology/05-active-directory.md) |
| Pivoting and lateral movement | [methodology/06](methodology/06-pivoting-lateral-movement.md) |
| Web application penetration testing | [methodology/07](methodology/07-web-application.md) |
| Professional reporting | [reporting](reporting/README.md) |

Active Directory is the defining addition over eJPT and a major focus of v3 — budget real time for it.

## Repository layout

```
methodology/   The professional pentest workflow, including Active Directory
tools/         What each tool does and when to use it
labs/          Building a practice lab, including an AD lab
reporting/     Professional report writing, with a template
study-plan/    A structured plan and progress tracker
resources.md   Curated learning resources
```

## How this differs from eJPT

The eJPT proves you can follow the methodology on a small network. The eCPPT proves you can do it **professionally, at greater depth, across an Active Directory environment, and communicate it in a report a client would accept.**

Concretely, the step up is:
- **Active Directory** — a whole domain of attack techniques the eJPT doesn't require
- **Deeper privilege escalation** on both Windows and Linux
- **More realistic networks** requiring lateral movement
- **A professional report** as a graded deliverable, not just flag interpretation

## Disclaimer

Community project, not affiliated with or endorsed by INE Security. "eCPPT" and "eLearnSecurity" are trademarks of their respective owners. For education; use it legally. The [official exam page](https://ine.com/security/certifications/ecppt-certification) is authoritative.

## License

[MIT](LICENSE) for structure; study content under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
