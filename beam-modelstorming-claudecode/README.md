# BEAM✲ Modelstorming — Claude Code Installation

## Option A: Project-level (recommended)

Copy `CLAUDE.md` into your project root, or append its contents to your existing `CLAUDE.md`:

```bash
# In your project root:
cp CLAUDE.md ./CLAUDE.md

# Or if you already have a CLAUDE.md:
cat CLAUDE.md >> ./CLAUDE.md
```

The skill will activate for any `claude` session run from that project directory.

## Option B: Global (all projects)

Append to your global Claude Code memory:

```bash
cat CLAUDE.md >> ~/.claude/CLAUDE.md
```

## Option C: .claude/ subdirectory

```bash
mkdir -p .claude
cp CLAUDE.md .claude/CLAUDE.md
```

## Usage

Once installed, just tell Claude Code:

```
Run a BEAM session for our shipment process
```
```
BEAMセッションをやりたい — 受注イベント
```
```
Design a star schema for invoice data from QAD
```

Claude Code will run the full session and write output files to `./beam-output/`.

## Output files

After each session:
```
beam-output/
├── beam_[event].md       ← Full BEAM table + star schema
├── ddl_[event].sql       ← CREATE TABLE DDL (SQL Server / Fabric Warehouse)
├── dax_[event].dax       ← Starter DAX measures
└── beam_summary.md       ← One-page summary
```
