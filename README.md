# Long-Term Fact Store

SQLite-backed persistent knowledge base for AI agents. Store, search, and manage facts with metadata tags, categories, and automatic usage tracking — unlimited storage that survives across sessions.

## Why?

AI agent memory systems are typically limited to a few KB of injected context per turn. This fact store provides **unlimited persistent storage** for reference data that doesn't need to be in every conversation but must be available on demand.

**Agent Memory →** rules, preferences, persona (every turn, costs tokens)  
**Fact Store →** device configs, known bugs, procedures, reference data (searched on demand, zero cost until used)

## Features

- 🔍 **Full-text search** with LIKE matching on fact text, tags, and category
- 🏷️ **Metadata tags** (JSON array) and categories for organization
- 📊 **Usage tracking** — every search automatically updates `last_used` and `use_count`
- 🧹 **Auto-cleanup** — remove stale facts older than N days
- 📋 **JSON output** — `--json` flag on all commands for scripting
- 🗄️ **Zero dependencies** — Python 3.8+ with built-in `sqlite3`
- 🔧 **Configurable path** — `FACT_STORE_DB` env var to override default location

## Quick Start

```bash
# Copy the script
cp scripts/fact_store.py ~/.hermes/scripts/fact_store.py
chmod +x ~/.hermes/scripts/fact_store.py

# Database is auto-created on first use. Or initialize manually:
sqlite3 ~/.hermes/facts.db < templates/schema.sql

# Start adding facts
python3 ~/.hermes/scripts/fact_store.py add "RPi5 has passwordless sudo" --tags rpi sudo --category system
python3 ~/.hermes/scripts/fact_store.py search "sudo"
python3 ~/.hermes/scripts/fact_store.py stats
```

## Commands

| Command | Description |
|---------|-------------|
| `add "fact" --tags t1 t2 --category cat` | Add a new fact |
| `search "query" [--category cat] [--limit N]` | Search facts (auto-updates usage) |
| `list [--category cat] [--limit N] [--order col]` | List facts |
| `delete <ID>` | Delete a fact |
| `update <ID> [--fact ...] [--tags ...]` | Update a fact |
| `cleanup --days 730` | Remove facts not used in N days |
| `stats [--json]` | Show database statistics |

All commands support `--json` for machine-readable output.

## Schema

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment ID |
| fact | TEXT | The fact/knowledge string |
| meta_tags | TEXT (JSON) | Searchable tags |
| category | TEXT | Grouping (e.g., "devices", "system") |
| date_created | TEXT (ISO 8601) | When added |
| last_used | TEXT (ISO 8601) | Last search access |
| use_count | INTEGER | Times returned in search |

## Auto-Cleanup

```bash
# Via Hermes cron (recommended):
hermes cron create "every 10d" --name "fact-store-cleanup" \
  --script "python3 ~/.hermes/scripts/fact_store.py cleanup --days 730" \
  --no-agent

# Via system crontab:
# 0 3 */10 * * python3 ~/.hermes/scripts/fact_store.py cleanup --days 730
```

## License

MIT