# Write-ups — SOC / Blue Team

Portfólio de investigações feitas em laboratórios públicos (TryHackMe, CyberDefenders, LetsDefend, BTLO).
Cada pasta é um caso: contexto, evidências, análise, veredito, detecção e lições.

**Trilha:** 🔵 Blue (defensivo/SOC) · 🔴 Red (ofensivo). Os dois lados entram aqui: o azul é o foco (vagas de SOC); o vermelho treina o "pensar como atacante" que alimenta a detecção.

| # | Data | Trilha | Lab | Tipo | Link |
|---|---|---|---|---|---|
| 01 | 2026-12-25 | 🔴 Red | Lo-Fi — TryHackMe (Advent of Cyber 2026) | Web / LFI — path traversal | [01-lofi-lfi](01-lofi-lfi/README.md) |
| 02 | — | — | — | — | — |
| 03 | — | 🔵 Blue | Defensive Security Intro (TryHackMe) — rascunho | — | [03-defensive-security-intro](03-defensive-security-intro/README.md) |

Regras:
- 1–2 páginas por write-up, em inglês (mercado em dólar) — ou pt-BR se o alvo for só Brasil.
- Sem dado real de cliente/empresa. Só labs públicos.
- Toda afirmação tem evidência (campo de log, cabeçalho, linha do PCAP, horário).
- Termina sempre com uma regra de detecção (Sigma/KQL/Splunk) e o que ficou em aberto.

Template: [`_template.md`](_template.md)
