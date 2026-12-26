# Defensive Security Intro (TryHackMe) — 🔵 Blue team

**Status:** stub — room https://tryhackme.com/room/defensivesecurityintro (completed; write-up pending)
**Track:** Blue team (defensive) · **Difficulty:** Easy · **Category:** SOC intro / alert triage

What I did in the room:
- Was the first line of defence: a SIEM dashboard showed an alert.
- Something looked wrong: someone touching the admin pages, from IP `32.122.195.63`.
- Checked the latest activity at `https://fakebank.thm/admin`.
- Acted: blocked the attacker's IP, slowed down the admin accounts (rate limit), turned on the protection filters.

To fill (from `../_template.md`): evidence table, verdict/severity, detection rule, lessons.

> Note: `fakebank.thm` is a TryHackMe lab host — nothing here was done against a real site.
