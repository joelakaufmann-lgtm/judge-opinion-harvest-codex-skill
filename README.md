# Judge Opinion Harvest Codex Skill

`judge-opinion-harvest` is a Codex skill for compiling a defensible corpus of one judge's opinions and orders by combining PACER Court Search case-list exports with Lexis+ judge-filtered legal research.

The skill is designed for judicial profiling, advocacy preparation, and downstream creation of judge-specific Codex skills. It supports both full harvests and topic-scoped harvests, and it produces a structured Markdown report with source queries, citations, ruling indicators, standards cited, pattern observations, and gap analysis.

## Install

Clone this repository, then copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R judge-opinion-harvest ~/.codex/skills/
```

Restart Codex after installing so the skill metadata can be loaded.

## Usage

Invoke the skill explicitly:

```text
Use $judge-opinion-harvest to compile a corpus of Judge Anne R. Traum's opinions from PACER Court Search and Lexis.
```

The skill is intended for single-judge opinion harvesting, judge-record profiling, and topic-scoped searches across a judge's authored rulings. It is not meant for one-off case lookup.

## Repository Layout

- `judge-opinion-harvest/SKILL.md` - skill trigger metadata and workflow.
- `judge-opinion-harvest/agents/openai.yaml` - Codex UI metadata.
- `judge-opinion-harvest/references/` - PACER, Lexis, and report-format instructions loaded as needed by Codex.

## Important Limits

This skill depends on source material the user retrieves from PACER and Lexis+. It does not enter credentials, bypass paywalls, or certify completeness. Lexis indexing is incomplete, PACER exports may miss sealed or reassigned matters, and snippet-derived ruling indicators must be verified against the underlying orders before use in a filing.

## License

MIT License. See `LICENSE`.
