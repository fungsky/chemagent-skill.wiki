# FAQ

🌐 [中文](FAQ) | **English**

> Quick answers for installation, usage, and troubleshooting.

## Installation

**Q1: How to install in Codex?**
Copy `skills/chemagent` to `~/.codex/skills/chemagent` (skill mode), or clone the repo (plugin mode — `.codex-plugin/plugin.json` declares the skill directory).

**Q2: How to install in Hermes?**
Copy `platforms/hermes/chemagent` to `%LOCALAPPDATA%\hermes\skills\chemagent`, or:

\`\`\`bash
hermes skills install https://github.com/fungsky/chemagent-skill/raw/main/platforms/hermes/chemagent/SKILL.md --name chemagent
\`\`\`

Restart the Hermes session after installing — skills are indexed at session start.

**Q3: How to install in OpenClaw / ClawHub?**
Copy `platforms/openclaw/chemagent` to your skills directory (usually `~/.openclaw/skills/chemagent`), or publish to ClawHub.

## Backend & Data

**Q4: health check fails / connection refused?**
Check whether port 8000 is listening and whether `CHEMAGENT_API_BASE` or `--api-base` is overridden; follow the skill's self-check flow, or start the backend:

\`\`\`powershell
$env:CHEM_AUTH_BYPASS="true"
python run.py api
\`\`\`

**Q5: Why does the actual data count differ from the docs?**
The docs mention 18 bundled formulas / 78 materials; the actual system may differ after imports (verified 20 / 85). Always trust the live `graph-stats` result.

**Q6: kb-search / kb-upload errors?**
The backend semantic KB requires an embedding provider; without it, search returns empty and upload fails. Local knowledge cards need no embedding and work offline.

**Q7: Registered formulas disappear after restart?**
Without Neo4j, the backend runs in local data mode; write persistence depends on backend storage config and may be lost on restart.

## Usage

**Q8: Garbled Chinese on Windows?**
The client outputs UTF-8 natively and works directly in PowerShell — no extra setup.

**Q9: What if data is missing?**
The skill explicitly says the data is not in the system; the AI assistant may supplement from web / vector DB / MCP with cited sources — it never fabricates.

**Q10: Is the compliance screening authoritative?**
No. It uses the built-in rule base (GB/GB-T, EU/EN, RoHS, etc.) with approximate limits — **research-stage reference, not an official compliance determination**.

## Maintenance

**Q11: How to update the skill?**
Codex: re-copy `skills/chemagent`; Hermes: `hermes skills update chemagent` (clear `%LOCALAPPDATA%\hermes\skills\.hub\quarantine\chemagent` first to avoid installing a cached old version).

**Q12: How to add knowledge cards?**
With user confirmation, append "research cards" to `references/knowledge/`; every card must cite source and date, never fabricate; append-only, never delete existing content.

---
[Home](Home) · [Formula Import](Formula-Import-EN)
