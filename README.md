<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/zellige/banner-mobile-dark.svg"><source media="(max-width: 600px)" srcset="assets/zellige/banner-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/zellige/banner-dark.svg"><img src="assets/zellige/banner-light.svg" width="100%" alt="ctf-writeups. Two training machines, explained step by step, with lessons for defenders. Hack The Box, TryHackMe."></picture>

**Authorized adversary practice · methodology · defensive takeaways**

A structured record of TryHackMe, Hack The Box, and boot2root exercises. The purpose is not to collect flags or publish copy-paste exploitation. It is to build repeatable reasoning, understand attack paths, and identify the telemetry and hardening opportunities that defenders need to see.

> **Responsible use:** Every target documented here was accessed only in an authorized training platform, CTF, owned lab, or explicitly permitted environment. Do not reproduce these techniques against systems you do not own or lack written permission to test.

[Validation workflow](#from-attack-path-to-defensive-insight) · [Write-up template](TEMPLATE.md) · [Pentest notes](https://github.com/y-zahidi/pentest-cheatsheet) · [Detection lab](https://github.com/y-zahidi/home-lab-siem)

## From attack path to defensive insight

| Understand the surface | Validate the path | Improve the defense |
|:--|:--|:--|
| Reconnaissance and enumeration establish what is exposed. | The lab-only path shows how a weakness can be chained. | The final takeaway identifies useful telemetry, a detection hypothesis, and a hardening question. |

The repository is part of my authorized security practice: offensive learning is valuable when it produces a better defensive question.

## What every write-up contains

Each walkthrough follows the same structure in [`TEMPLATE.md`](TEMPLATE.md) so that the methodology—not the individual command—is reusable.

| Section | Purpose |
|:--|:--|
| **Box card** | Declares the authorized platform, operating system, difficulty, and scope. |
| **Reconnaissance** | Records the observed attack surface and the reasoning behind the next step. |
| **Enumeration** | Shows how each reachable service was investigated. |
| **Foothold** | Explains the controlled training path to initial access. |
| **Privilege escalation** | Documents the reasoning from limited access to elevated access. |
| **Defensive takeaway** | Captures useful telemetry, a defensive detection idea, and a hardening action. |

Flags are redacted. The goal is to communicate decision-making and defensive learning, not to publish solutions without context.

## Index

### TryHackMe

| Box | Operating system | Difficulty | Focus | Write-up |
|---|---|---|---|---|
| [Blue](tryhackme/blue) | Windows 7 | Easy | SMB and MS17-010 | [Read the write-up](tryhackme/blue/README.md) |

### Hack The Box

| Box | Operating system | Difficulty | Focus | Write-up |
|---|---|---|---|---|
| [Lame](hackthebox/lame) | Linux | Easy | Samba and CVE-2007-2447 | [Read the write-up](hackthebox/lame/README.md) |

The initial machines are deliberately well-known training targets. They demonstrate the documentation format and allow the methodology to be read without presenting novelty as a substitute for quality.

## Reading conventions

| Label | Meaning |
|:--|:--|
| `$BOX` | The target address assigned inside the authorized lab. |
| `$ATTACKER` | The address of the local training machine on the lab network. |
| `<flag>` | Redacted CTF flag content. |
| Code blocks | Commands used in the documented authorized environment, not instructions for third-party systems. |

## Companion work

| Repository | Connection |
|:--|:--|
| [pentest-cheatsheet](https://github.com/y-zahidi/pentest-cheatsheet) | Concise methodology notes that support the write-ups. |
| [home-lab-siem](https://github.com/y-zahidi/home-lab-siem) | The defensive telemetry, detection, and validation side of the same practice. |
| [DECEPTR-UNIFIED](https://github.com/y-zahidi/DECEPTR-UNIFIED) | A cyberdeception and validation architecture showcase. |

## License

[MIT](LICENSE).

**Yassir Zahidi** · [Portfolio](https://y-zahidi.github.io) · [LinkedIn](https://www.linkedin.com/in/yassir-zahidi/) · [GitHub](https://github.com/y-zahidi)

---

<sub>**More security work:** [home-lab-siem](https://github.com/y-zahidi/home-lab-siem) · [DECEPTR-UNIFIED](https://github.com/y-zahidi/DECEPTR-UNIFIED) · [plsql-siem-database](https://github.com/y-zahidi/plsql-siem-database) · [pentest-cheatsheet](https://github.com/y-zahidi/pentest-cheatsheet) · [everything else](https://github.com/y-zahidi)</sub>
