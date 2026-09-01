# ChemAgent Skill Wiki

ChemAgent Skill is an agent skill package for the self-hosted **ChemAgent chemical R&D system** — **the agent handles understanding & reasoning, the backend handles data & rules**. No backend LLM required; offline, login-free, and ready to use.

Supported platforms: **Codex** (skill / plugin), **Hermes**, **OpenClaw / ClawHub**.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Installation](#2-installation)
3. [Quick Start](#3-quick-start)
4. [Client Commands](#4-client-commands)
5. [Knowledge Base](#5-knowledge-base)
6. [Install & On-Use Self-Check](#6-install--on-use-self-check)
7. [Compliance Notes](#7-compliance-notes)
8. [FAQ](#8-faq)

---

## 1. Introduction

Turns "chemical R&D Q&A" into a reusable agent skill: formula search, raw-material lookup, Chinese GB/GB-T standard index, GB/EU compliance screening, a local knowledge base, and formula import — all through a single client script built with only the Python standard library.

Design principles:

- **Reasoning lives in the agent**: analysis, comparison, and report writing are done by the AI assistant; the backend only returns structured data
- **Data stays local**: data comes from the local ChemAgent API and the static knowledge cards in `references/knowledge/`
- **Extensible by design**: web search, vector databases, MCP, and other external capabilities are provided by the AI assistant itself
- **Never fabricate**: when data is missing from the system, say so explicitly — never invent formulas, materials, or limit values

## 2. Installation

### Codex (as a skill)

```powershell
Copy-Item -Recurse skills/chemagent $HOME\.codex\skills\chemagent
```

### Codex (as a plugin)

Clone the repo — `.codex-plugin/plugin.json` declares `skills/` as the skill directory.

### Hermes

```powershell
Copy-Item -Recurse platforms/hermes/chemagent $env:LOCALAPPDATA\hermes\skills\chemagent
```

Or install directly from GitHub:

```bash
hermes skills install https://github.com/fungsky/chemagent-skill/raw/main/platforms/hermes/chemagent/SKILL.md --name chemagent
```

### OpenClaw / ClawHub

```bash
cp -r platforms/openclaw/chemagent ~/.openclaw/skills/chemagent
```

Can also be packaged and published to [ClawHub](https://clawhub.ai) (`skill.json` is included).

## 3. Quick Start

### 1. Start the backend (ChemAgent main project directory)

```powershell
$env:CHEM_AUTH_BYPASS="true"
python run.py api     # backend at http://localhost:8000
python run.py ui      # (optional) Web UI
```

No Docker required. When Neo4j is not configured, the backend automatically falls back to local data mode (bundled sample formulas / materials), so all read-only features work out of the box.

### 2. Verify

```bash
python scripts/chemagent_client.py health
python scripts/chemagent_client.py graph-stats
```

## 4. Client Commands

```bash
# Formulas
python scripts/chemagent_client.py search-formulas "weather-resistant" --category coatings
python scripts/chemagent_client.py formula FC-001
python scripts/chemagent_client.py similar FC-001 --top-k 5

# Materials
python scripts/chemagent_client.py search-materials "silica" --function filler
python scripts/chemagent_client.py materials-detail "气相二氧化硅"   # fuzzy fallback on exact miss

# Standards & compliance
python scripts/chemagent_client.py standards
python scripts/chemagent_client.py compliance-check --file f.json --domains construction

# Knowledge base & import
python scripts/chemagent_client.py kb-stats
python scripts/chemagent_client.py kb-search "spherical silica applications"  # requires embedding
python scripts/chemagent_client.py kb-upload doc.md                          # requires embedding
python scripts/chemagent_client.py import-formula f.json                     # register/batch import
```

Full command list: `python scripts/chemagent_client.py --help`. Custom endpoint: `--api-base` or the `CHEMAGENT_API_BASE` environment variable.

## 5. Knowledge Base

- **Local cards (default)**: Markdown research cards under `references/knowledge/`, read directly by the skill — no embedding, works offline
- **Backend semantic KB (optional)**: once embedding is configured, use `kb-upload` / `kb-search` for semantic retrieval
- **Lookup order**: ChemAgent API → local cards → if still missing, the AI assistant supplements from web / vector DB / MCP and cites sources

Current local cards:

| Card | Content |
|---|---|
| `球形硅粉.md` | Applications, manufacturing (flame spheroidization / fumed silica), difference from Aerosil A200 |
| `溶胶-凝胶法球形二氧化硅微球.md` | Sol-gel route, Stöber method, product specs |
| `球形硅粉中试工艺.md` | 100–500 L pilot-scale process, D50 180–380 nm |

## 6. Install & On-Use Self-Check

The skill includes a "Self-Check" section: after installation the AI assistant runs a one-time check (structure / client / backend); on every use it runs a quick check (health / files in place / env overrides). Repair attempts are limited to ≤2, and every action is logged as "symptom → action → result".

Red lines: never modify backend data, never start/stop services without user consent, never fabricate when repair fails.

## 7. Compliance Notes

- Compliance screening uses the built-in rule base (GB/GB-T, EU/EN, RoHS, etc.); limits are approximate conversions and are **research-stage references, not official compliance determinations**
- Without Neo4j, the backend runs in local data mode; writes (formula registration, document upload) depend on backend storage config and may be lost on restart
- The local API may hold confidential company data — never forward results to third-party services

## 8. FAQ

**Q1: health check fails / connection refused?**
Check whether port 8000 is listening and whether `CHEMAGENT_API_BASE` is overridden; follow the skill's self-check flow, or start the backend manually with `python run.py api`.

**Q2: Why does the actual data count differ from the docs?**
The skill docs mention 18 bundled formulas / 78 materials as built-in samples; the actual system may differ after imports (verified 20 / 85). Always trust the live `graph-stats` result.

**Q3: kb-search / kb-upload errors?**
The backend semantic KB requires an embedding provider; without it, search returns empty and upload fails. Local knowledge cards need no embedding and always work.

**Q4: Garbled Chinese on Windows?**
The client outputs UTF-8 natively, works directly in PowerShell — no extra setup needed.

**Q5: How to register a new formula?**
Prepare the formula file in the required format (JSON / 4-sheet Excel) and run `import-formula f.json`; duplicate IDs are skipped automatically.

**Q6: What if data is missing?**
The skill explicitly says the data is not in the system, and the AI assistant may supplement from web / vector DB / MCP with cited sources — it never fabricates.

## Related Links

- [Repository](https://github.com/fungsky/chemagent-skill)
- [README (中文)](https://github.com/fungsky/chemagent-skill/blob/main/README.md)
- [README (English)](https://github.com/fungsky/chemagent-skill/blob/main/README.en.md)
- [LICENSE (Apache-2.0)](https://github.com/fungsky/chemagent-skill/blob/main/LICENSE)
