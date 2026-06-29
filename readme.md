# Central AI Skills Registry

SkillSync is the local registry and curation pipeline inside this repository for discovering, evaluating, and installing AI skill repositories into a normalized workspace.

## Structure
- `agents/`: canonical automation logic, including the `SkillSyncAgent`, plus utility scripts
- `skills/`: installed skills organized by category:
  - `ai-agents/`: AI agent frameworks and plugin skills
  - `ai-coding/`: Coding assistant skills and AI-powered dev tools
  - `ai-research/`: AI research skills (general, not domain-specific scientific)
  - `automation/`: Notification, integration, and IoT automation skills
  - `awesome-lists/`: Curated skill collection bundles
  - `data-pipelines/`: CSV, data validation, deduplication, and report skills (csv-pipeline, data-validation, duplicate-detection, portfolio-memory, report-pipeline)
  - `education/`: Tutoring and educational skills
  - `engineering-platform/`: UI/UX and platform engineering skills
  - `engineering-testing/`: Test automation skills
  - `finance-accounting/`: CFO, accounting, and financial tools (openaccountants, cfo-finance-ops)
  - `productivity/`: Career tools, writing, and general productivity (ai-toolkit, career-ops, humanizer, token-optimization)
  - `_system/`: Internal system tooling (plugin creators, installers, uninstall-agent)
- `prompts/`: shared prompt templates
- `rules/`: externalized selection policy and manifest schema
- `state/`: canonical manifest and selection report
- `logs/`: sync audit logs

## Commands

Install dependencies:
```powershell
pip install requests
```

Run a dry-run discovery and scoring pass:
```powershell
python skill_sync.py
```

Install accepted skills:
```powershell
python skill_sync.py --apply
```

Migrate manifest paths to category subdirectories:
```powershell
python skill_sync.py --migrate
```

Infer manifest paths from disk structure (fix mismatches):
```powershell
python skill_sync.py --migrate-disk
```

Run tests:
```powershell
python -m unittest discover -s tests -p "test_*.py"
```

## Canonical State
- `state/manifest.json` is the source of truth for installed entries.
- `state/selection.csv` is the audit report for accepted, rejected, and skipped candidates.
- `state/invalid_targets.json` tracks stale or invalid repository URLs so future runs skip them unless `--refresh` is used.
- Root-level `manifest.json` and `selection.csv` are intentionally not used.

## Skill Installation
Skills are automatically installed into category subdirectories based on their matched domain tags:
- `ml` / `ai` → `ai-coding/`
- `agents` → `ai-agents/`
- `devops` / `testing` → `engineering-testing/` or `engineering-platform/`
- `finance` → `finance-accounting/`
- `education` → `education/`
- `data` / `csv` → `data-pipelines/`
- `productivity` → `productivity/` (default fallback)

## Excluded Categories
The following are permanently excluded and must not be re-installed without explicit user request:
- **Non-English skills** (e.g. ru-text) — English-only registry
- **Apple / macOS / iOS platform skills** (e.g. claude-apple-bridges, app-store-connect-cli-skills)
- **Sophisticated scientific research** (e.g. scientific-agent-skills — cancer genomics, molecular dynamics)
- **n8n workflow automation** (excluded by user preference)
- **Security / cybersecurity** (AV incompatibility)
- **Music, video, marketing, SEO, ASO** domains

See the Excluded Categories section below and the review notes in `reviews/` for the current policy list.

## Maintenance Notes
- `state/invalid_targets.json` caches dead or blocked URLs. Auto-skipped on future runs unless `--refresh` is used. `Anthropic-Cybersecurity-Skills` is permanently blocked without a `url` key so refresh cannot resurrect it.
- `SkillSyncAgent` runs `_prune_stale_entries()` at startup to remove manifest entries whose `installed_path` no longer exists on disk.
- On Windows, git clones use `shutil.copytree`/`copy2` with `chmod` pre-pass instead of `shutil.move` to handle cross-drive copies and AV-locked read-only files.
- Trashed skills are preserved in `_trash/YYYYMMDD/` with original relative paths.


