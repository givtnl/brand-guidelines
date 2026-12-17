# AGENTS.md — maintaining this repo

This repository is the Givt brand guidelines plugin. **All brand doc updates are done by agents** in this repo. Follow this file every time—there is no separate manual sync step.

## Document map

| File | Role |
|------|------|
| `BRAND-COMPASS.md` | Editorial source of truth: positioning, audiences, values, pitches, proof points |
| `TONE-OF-VOICE.md` | Editorial source of truth: voice, terminology, registers, copy checklist |
| `DESIGN-RULES.md` | Source of truth: design system rules for colours, typography and components |
| `skills/tone-of-voice/SKILL.md` | Agent workflow for copy and ToV (keep concise) |
| `skills/tone-of-voice/references/guidelines.md` | **Must match** `TONE-OF-VOICE.md` after every ToV change |
| `skills/brand-compass/SKILL.md` | Agent workflow for positioning and messaging |
| `skills/brand-compass/references/compass.md` | **Must match** `BRAND-COMPASS.md` after every compass change |
| `skills/givt-design-rules/SKILL.md` | Agent workflow for UI code (keep concise) |
| `skills/givt-design-rules/references/design-rules.md` | **Must match** `DESIGN-RULES.md` after every design rules change |
| `skills/write-email/SKILL.md` | Email/newsletter workflow |
| `skills/write-email/references/templates.md` | Email templates (skill-owned; update when ToV/email rules change) |
| `skills/write-email/examples.md` | Before/after examples (skill-owned; update when ToV rules change) |
| `.claude-plugin/` | Claude plugin + marketplace manifests |
| `.cursor-plugin/` | Cursor plugin + team marketplace manifests |
| `README.md` | Install and usage for humans |

**Conflict rule:** Brand compass wins over frontend `LANGUAGE.md` files in other repos.

Colors, typography and components are covered by `DESIGN-RULES.md` and the givt-design-rules skill. **Out of scope until assets exist:** logos.

## Mandatory sync mappings

After editing a source file, copy its **full body** into the reference file in the same task. Do not leave the task incomplete.

| Source (edit here first) | Sync target (copy entire file content) |
|--------------------------|----------------------------------------|
| `TONE-OF-VOICE.md` | `skills/tone-of-voice/references/guidelines.md` |
| `BRAND-COMPASS.md` | `skills/brand-compass/references/compass.md` |
| `DESIGN-RULES.md` | `skills/givt-design-rules/references/design-rules.md` |

- Copy **verbatim** from source to target (same headings, tables, lists).
- Do not edit only the reference file—always edit root SoT first, then sync.
- Do not add agent-only commentary inside reference files; put workflow changes in `SKILL.md`.

`write-email` has no root SoT. Update `templates.md` / `examples.md` only when tone rules or email patterns change.

## Update workflow (complete every step)

When changing brand content:

1. **Edit root SoT** — `BRAND-COMPASS.md` or `TONE-OF-VOICE.md`.
2. **Sync reference** — copy full content to the matching `skills/*/references/` file (see table above).
3. **Verify** — confirm reference matches source before finishing (re-read both or compare).
4. **SKILL.md** — update only if rules, checklist, triggers, or workflow changed—not for full-doc edits.
5. **write-email** — if new ToV contradicts templates or examples, update `skills/write-email/references/templates.md` and/or `examples.md`.
6. **Release** — bump `version` in:
   - `.claude-plugin/plugin.json`
   - `.cursor-plugin/plugin.json`
   - `version` on the `givt-brand` entry in both `marketplace.json` files

## Task completion rule

A brand-content task is **not done** until:

- [ ] Root SoT updated
- [ ] Matching `references/` file synced and verified
- [ ] Related `SKILL.md` / email files updated if needed
- [ ] Plugin `version` bumped if shipping a release

## Plugin layout rules

- Skills live in `skills/` at repo root—not inside `.claude-plugin/` or `.cursor-plugin/`.
- Only `plugin.json` and `marketplace.json` go in `.claude-plugin/` and `.cursor-plugin/`.
- Keep `SKILL.md` under ~500 lines; full guidelines live in `references/`.
- Skill file references stay one level deep from each skill’s `SKILL.md`.
- Do not deep-link across skill folders from `SKILL.md` (use skill names instead).

## Do not

- Invent visual identity (colors, type, logos) without real brand assets.
- Put secrets or API keys in the plugin.
- Edit only `skills/*/references/` without updating root SoT.
- Mark a brand update complete without syncing references.

## Plugin identity

- Plugin name: `givt-brand`
- Marketplace name: `givt-brand-marketplace`
- Skills: `tone-of-voice`, `brand-compass`, `write-email`
