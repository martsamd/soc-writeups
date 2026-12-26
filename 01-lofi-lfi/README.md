# Lo-Fi — Local File Inclusion (path traversal) to the flag

**Date:** 2026-12-25 · **Platform:** TryHackMe (Advent of Cyber 2026) · **Room:** https://tryhackme.com/room/lofi
**Track:** Red team (offensive) — web exploitation · **Difficulty:** Easy · **Category:** Web — Local File Inclusion (LFI) / Path Traversal
**Target:** `10.65.183.176` (lab only)

## 1. Context
Simulated music-streaming site ("Lo-Fi"). Goal of the room: read the flag file from the server.
Everything below was done inside the TryHackMe lab — no real target.

## 2. Recon

`nmap 10.65.183.176` — open ports:

| Port | Service | Note |
|---|---|---|
| 22 | SSH | login surface — kept for later |
| 80 | HTTP | the web app — main target |

Browsed `http://10.65.183.176` — the site loads normally.

## 3. Enumeration
- Clicked through the discography links: every link goes to a `.php` page with a **`page` parameter**
  (`http://10.65.183.176/?page=...`) → `include($_GET['page'])` pattern.
- Hypothesis: the parameter reaches `include()` without validation → **Local File Inclusion**.

## 4. Exploitation
1. Injected path traversal in the `page` parameter:
   `http://10.65.183.176/?page=../../../etc/passwd` → the page returned `/etc/passwd` → LFI confirmed
   (3 `../` levels from the web root did the job).
2. Replaced the tail `etc/passwd` with the flag file, keeping the same traversal:
   `http://10.65.183.176/?page=../../../flag.txt` → the flag printed.
3. **Flag:** `THM{...}` — *(redacted here; put the value only if you accept it appearing in the repo)*

## 5. Verdict / impact
**True positive — Local File Inclusion.** The web-server user can be made to read any file it has permission to:
source code, configs with database passwords, SSH keys, `/etc/passwd`. With log poisoning or
`allow_url_include=On` it escalates to remote code execution. Severity: **High**.

## 6. Remediation
- Never pass raw user input to `include`/`require`: map an **allowlist** (`?page=beats` → `pages/beats.php`),
  or `basename()` + verify `realpath()` stays inside the allowed directory.
- `php.ini`: `allow_url_include=Off`, `open_basedir=/var/www/app/`.
- Run the web process with a least-privilege user.

## 7. Detection
- Web-access-log pattern: `../` or `%2e%2e` in query strings from one IP, followed by 200s.
- SPL (Splunk) idea: `index=web uri_path="*.php" | where match(uri_query, "\\.\\./|%2e%2e") | stats count by src_ip, uri_query`

## 8. Lessons
- The loop: **recon → hypothesis → test → confirm → escalate reading**. `nmap` said "80 open" and the PHP links
  were the hint; the traversal worked only because the include had no validation.
- The same traversal prefix reached both files — swap the tail (`etc/passwd` → `flag.txt`). If `../`
  fails, also try an absolute path; and probe `/etc/hostname` and the app's own source (`index.php`)
  for other includes.
