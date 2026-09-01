# Formula Registration & Batch Import Guide

🌐 [中文](Formula-Import) | **English**

> Register new formulas into ChemAgent, or batch-import existing ones.

## Supported Formats

- **JSON**: single object or array
- **Excel (4-sheet)**: formula list / components / process / performance

## JSON Template

\`\`\`json
{
  "code": "SP-001",
  "name": "Spherical silica pilot formula",
  "category": "Filler",
  "description": "100-500 L pilot sample, target D50 180-380 nm",
  "items": [
    { "material": { "name": "Spherical silica", "cas_number": "60676-86-0" }, "weight_percent": 40.0 },
    { "material": { "name": "Epoxy resin", "cas_number": "" }, "weight_percent": 55.0 },
    { "material": { "name": "Hardener" }, "weight_percent": 5.0 }
  ]
}
\`\`\`

Field reference:

| Field | Required | Description |
|---|---|---|
| `code` | ✅ | Formula code (unique; duplicates are skipped) |
| `name` | ✅ | Formula name |
| `category` | optional | e.g. Coatings / Adhesives / Fillers |
| `description` | optional | Purpose, process, performance notes |
| `items` | ✅ | Component list |
| `items[].material.name` | ✅ | Material name (match system names for best results) |
| `items[].material.cas_number` | optional | CAS number |
| `items[].weight_percent` | ✅ | Weight percent (%) |

## Import

\`\`\`bash
python scripts/chemagent_client.py import-formula f.json
\`\`\`

- Single object or array both work; duplicate codes are skipped automatically
- Verify with `search-formulas` or `formula <code>` after import

## Notes

- Without Neo4j, write persistence depends on backend storage config and may be lost on restart
- Check material names with `search-materials` first so "contains" relations link correctly
- Run `compliance-check` after registration when screening is needed

---
[Home](Home) · [FAQ](FAQ-EN)
