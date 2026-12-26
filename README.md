# SOC / Blue Team Write-ups

Investigations done in public labs (TryHackMe, CyberDefenders, LetsDefend, BTLO).
Each folder is one case: context, evidence, analysis, verdict, detection and lessons.

**Track legend:** 🔵 Blue (defensive / SOC) · 🔴 Red (offensive). Both sides live here: blue is the focus
(SOC roles); red trains the attacker mindset that feeds detection.

| # | Date | Track | Lab | Type | Link |
|---|---|---|---|---|---|
| 01 | 2026-12-25 | 🔴 Red | Lo-Fi — TryHackMe (Advent of Cyber 2026) | Web / LFI — path traversal | [01-lofi-lfi](01-lofi-lfi/README.md) |
| 02 | — | — | — | — | — |
| 03 | — | 🔵 Blue | Defensive Security Intro (TryHackMe) — draft | — | [03-defensive-security-intro](03-defensive-security-intro/README.md) |

Rules:
- 1–2 pages per write-up, in English.
- No real client/company data. Public labs only.
- Every claim carries evidence (log field, header, PCAP line, timestamp).
- Always ends with a detection rule (Sigma / KQL / SPL) and what stayed open.

Template: [`_template.md`](_template.md)
