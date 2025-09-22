# Rana Khalil Web Hacking Roadmap

A structured, beginner-friendly guide to learning web application security from scratch. Built around Rana Khalil's YouTube playlists, PortSwigger Web Security Academy labs, and Hack The Box challenges — all free resources, organised into a clear 30-day plan.

---

## What This Repository Contains

| File | Description |
|---|---|
| `README.md` | This file — overview, structure, and how to use the repo |
| `Web_Hacking_Roadmap.md` | The full roadmap — learning order, 30-day plan, topic deep-dives, examples, and resources |

---

## Who This Is For

This roadmap is aimed at people who are new to web security and want a structured path rather than scattered tutorials. It suits:

- Beginners with no prior hacking experience
- CTF players wanting to strengthen their web vulnerability knowledge
- Bug bounty hunters building a solid foundation
- Security students preparing for certifications such as eJPT, BSCP, or OSCP

The only assumption is basic familiarity with how websites work — HTTP requests, HTML forms, and browser DevTools.

---

## What You Will Learn

The roadmap covers nine core web vulnerability classes, taught in order from simplest to most complex:

1. Broken Access Control (IDOR)
2. Authentication Vulnerabilities
3. CSRF — Cross-Site Request Forgery
4. CORS — Cross-Origin Resource Sharing misconfigurations
5. SQL Injection (classic, error-based, and blind)
6. Directory Traversal
7. Command Injection
8. SSRF — Server-Side Request Forgery
9. Business Logic Vulnerabilities

Each topic includes a plain-English explanation, annotated payload examples, step-by-step Burp Suite testing instructions, and links to the corresponding PortSwigger labs.

---

## How to Use This Roadmap

**Step 1 — Set up your tools.**
Before starting any topic, install and configure Burp Suite Community Edition and FoxyProxy. Create free accounts on PortSwigger Web Security Academy and, optionally, Hack The Box. The Tools Setup section of the roadmap walks through each one.

**Step 2 — Follow the learning order.**
The topics are sequenced deliberately. Each one builds on the previous. Do not skip ahead — later vulnerabilities like SSRF and business logic become much easier once you understand sessions, HTTP manipulation, and injection fundamentals.

**Step 3 — Watch, then lab.**
For each topic, watch the relevant Rana Khalil playlist to understand the concept, then immediately work through the linked PortSwigger labs to reinforce it with hands-on practice.

**Step 4 — Take notes.**
The roadmap includes a note-taking template designed for this kind of study. Fill it in for every vulnerability. By the end of Day 30, you will have a personal reference document that covers every topic in your own words.

**Step 5 — Track your progress.**
A checklist is included in the roadmap. Copy it into Notion, Obsidian, or any markdown editor and tick items off as you complete them.

---

## Resources Used

| Resource | Purpose | Cost |
|---|---|---|
| [Rana Khalil on YouTube](https://www.youtube.com/@RanaKhalil101) | Video explanations for each vulnerability class | Free |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | Structured labs with guided practice | Free |
| [Hack The Box](https://www.hackthebox.com) | Real-world web challenges mapped to each topic | Free tier available |
| [Burp Suite Community Edition](https://portswigger.net/burp/communitydownload) | HTTP proxy and testing toolkit | Free |

---

## Suggested Certifications After Completing This Roadmap

| Certification | Level | Notes |
|---|---|---|
| [eJPT by INE](https://ine.com/certifications/ejpt-certification) | Beginner | Good entry-level practical exam |
| [BSCP by PortSwigger](https://portswigger.net/web-security/certification) | Intermediate | Directly aligned with this roadmap's content |
| [OSCP by Offensive Security](https://www.offsec.com/courses/pen-200/) | Advanced | Industry-standard penetration testing certification |

---

## Contributing

Contributions are welcome. If you find a broken link, an outdated payload, or want to add coverage for a topic not yet included:

1. Fork the repository
2. Create a branch: `git checkout -b fix/your-topic`
3. Make your changes
4. Open a Pull Request with a clear description of what was changed and why

Please keep contributions practical and beginner-accessible, in keeping with the spirit of the roadmap.

---

## Legal Disclaimer

This repository is intended for educational use only. All practice should be done on platforms designed for legal security testing — such as PortSwigger Web Security Academy, Hack The Box, DVWA, and WebGoat.

Do not test any system you do not own or do not have explicit written permission to test. Unauthorised access to computer systems is illegal in virtually every jurisdiction.

---

## Acknowledgements

- [Rana Khalil](https://www.youtube.com/@RanaKhalil101) — for creating clear, methodical web security content that genuinely works for beginners
- [PortSwigger](https://portswigger.net/web-security) — for building and maintaining the best free web security lab platform available
- [OWASP](https://owasp.org) — for decades of open, freely available security knowledge

---
**@kayShahbaaz (kayn0x)**