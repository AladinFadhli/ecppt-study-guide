# Phase 7 — Web Application Penetration Testing

Web testing at eCPPT level covers the same vulnerability classes as eJPT with more depth and more emphasis on turning web flaws into host and network access.

> Conceptual and methodological. Practise against deliberately vulnerable apps in your own [lab](../labs/README.md).

---

## Fundamentals

Be fluent in HTTP methods, status codes, headers, cookies, sessions, and origins, and comfortable reading and modifying raw requests in an intercepting proxy (Burp Suite). You can't test what you can't see and manipulate.

## Web enumeration

Map before you attack: directory/file discovery, technology fingerprinting, virtual host discovery, parameter discovery, and crawling. This is web enumeration — the equivalent of port scanning for an app, and often the whole path (an exposed admin panel, a forgotten backup).

## Vulnerability classes

The eJPT classes all apply — SQL injection, XSS, command injection, file inclusion (LFI/RFI), file upload flaws, authentication flaws, IDOR, directory traversal. At eCPPT level, go deeper and focus on **chaining and impact**:

| Focus | Why it matters at eCPPT |
|---|---|
| **SQL injection to code execution** | Turning data access into a host foothold |
| **File upload / inclusion to shell** | The common web-to-host bridge |
| **Command injection** | Direct server code execution |
| **Authentication and session flaws** | Account takeover, privilege escalation within the app |

The unifying principle is the same: **the application trusted input it should have validated.** Understanding that root cause makes the classes cohere and is exactly what defenders reason about too.

## Web-to-host-to-network

At eCPPT level, a web vulnerability is rarely the goal — it's the front door. The path usually continues: web flaw → shell on the web server → post-exploitation → pivot into the internal network → AD. Keep the whole chain in view.

## Tools

See [tools/web-application.md](../tools/web-application.md).

---

## Phase checklist

- [ ] Solid on web fundamentals and Burp
- [ ] Enumerated content, technologies, and inputs
- [ ] Tested the priority vulnerability classes
- [ ] Confirmed findings by demonstrating impact
- [ ] Turned web access into host access where applicable
- [ ] Continued the chain into the network
- [ ] Recorded findings for the report

⬅️ Back to [README](../README.md) · Next: [reporting](../reporting/README.md)
