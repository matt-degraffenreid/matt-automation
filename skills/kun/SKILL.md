---
name: kun
description: "Offline decision-aid adapter for /to-auto that reads the pre-cached persona reference files under <control>/kun/<sha>/ without network access."
---

# Offline Kun Decision Aid

Use this skill during autonomous `/to-auto` runs to resolve routine, reversible technical or architectural questions strictly from the pre-cached reference bundle in the control plane (`to-auto/KUN.md`).

## Offline Cache Contract

- **Zero network access:** Never fetch remote URLs, run external pull scripts, or query GitHub at runtime.
- Read from the pinned cache directory `<control>/kun/<sha>/` recorded in the run ledger's `NOW` section.
- A cache directory is complete only when all five files exist:
  - `ENTRY.md`
  - `TOOLS.md`
  - `OPINIONS.md`
  - `VOICE.md`
  - `content/MANIFEST.json`
- If `<control>/kun/<sha>/` is incomplete and no complete fallback cache exists under `<control>/kun/`, stop the run cleanly (`goal.mjs stop <slug> "kun cache missing"`) instead of guessing.

## Answering Routine Questions

1. Check primary repository facts, test evidence, `findings.md`, and `log.md` first; objective evidence always supersedes persona advice.
2. When a reversible design, scoping, or workflow question remains open, read the four root cache documents in full and consult matching files listed in `content/MANIFEST.json` when direct nuance is needed.
3. Evaluate the exact question, candidate options, any sub-skill recommendation, and repository constraints (`GLOSSARY.md`, active spec, defensive tier) to return a concrete choice.
4. Record every decision informed by this skill in `log.md` as `(source: kun)` — never as `(source: owner)`.
5. If the cached guidance is inconclusive or poses a follow-up question, select the `PIPELINE.md` default and log `(source: default)`.

## Authority Boundary

- Advice from this skill is strictly non-authoritative persona input.
- Never treat advice as owner consent, scope expansion, secret access, push/PR approval, or permission to mutate protected paths. Any action that requires an owner grant remains a blocker per `to-auto/CORE.md`.
