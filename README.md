# Short technical writing

A skill for AI coding agents that rewrites code comments, PR descriptions, changesets, and technical docs into Simplified Technical English (ASD-STE100) and cuts their word count by a measured target percentage. It runs two separate passes so sentences are rewritten cleanly before anything is cut.

![Short technical writing preview](docs/screenshots/preview.png)

## Two-pass workflow

1. Measure baseline words across the target scope (defaulting to added or changed comment lines in `git diff "$BASE"...HEAD`, excluding lockfiles and generated snapshots).
2. Pass 1 (rewrite): rewrite every line in scope into Simplified Technical English while ignoring length:
   - One idea per sentence, active voice, present tense, maximum ~20 words per sentence.
   - One meaning per word (avoid rotating synonyms for the same concept).
   - No metaphors, idioms, rhetorical questions, or em dashes.
   - Keep articles and exact technical terms (`fail closed`, `409`, `upsert`, identifier names).
   - Strip personal or customer data (phone numbers, emails, names, tokens, IDs) and replace with shape descriptions.
3. Pass 2 (cut to target): default target is 50% fewer words, or any explicit `--target=<N>`. Cut structurally in order:
   - Delete comments that restate the code.
   - Drop the second sentence when the first already states the reason.
   - Collapse multi-line blocks.
   - Tighten remaining wording last, iterating two or three rounds and re-measuring each time.
4. Self-check and verify: confirm every surviving line names a concrete subject and change, stays within the repo's formatter line width (`.prettierrc`, `.editorconfig`, ruff/black), and passes lint, typecheck, and affected tests.

## Guardrails

- Open and read the surrounding code before rewriting comments so wrong or stale claims are corrected rather than shortened.
- Prefer renaming a vague identifier over keeping a compensating comment.
- Preserve lint-required justification comments, license headers, codegen banners, `@ts-expect-error` / `eslint-disable` directives, JSDoc types read by tooling, YAML frontmatter, and CI/bot HTML markers (such as `<!-- CURSOR_SUMMARY -->`).
- Never invent a word-count cut on already lean prose; report the natural floor when deleting more would remove facts the reader needs.

## Supported targets

| Target | Notes |
|---|---|
| Diff comments | Default scope; counts words on added/changed `//`, `#`, and `*` lines against the merge base |
| Single file | Rewrites and trims comments or prose in one file |
| PR description | Fetches body with `gh pr view`, preserves bot-generated blocks verbatim, measures only the human half, and updates with `gh pr edit` after approval |
| Changesets | Keeps frontmatter and markers intact; aligns phrasing with code comments and PR description |
| Long specs | Collapses repetitive enumerated tables while keeping truth tables, contracts, thresholds, and owners intact |

## Install

### Claude Code

```bash
mkdir -p ~/.claude/skills/short-technical-writing
cp SKILL.md ~/.claude/skills/short-technical-writing/SKILL.md
```

### Other AI agents

[`SKILL.md`](SKILL.md) is plain Markdown. Point your agent at it or include it in system instructions.

## Usage

```text
/short-technical-writing                 # comments added or changed in the current diff
/short-technical-writing <path>          # one file
/short-technical-writing pr <number>     # a PR description
/short-technical-writing --target=30     # cut 30% instead of the 50% default
/short-technical-writing --help          # print usage guide
```

Reports finish with measured counts (`BEFORE`, `AFTER`, and `CUT` percentages for both words and lines).

## Files

- [`SKILL.md`](SKILL.md): ASD-STE100 rules, Pass 1/Pass 2 procedure, bulk-edit safety snippet, verification checks, and worked examples
- [`docs/screenshots/preview.png`](docs/screenshots/preview.png): measured cut metrics, two-pass summary, and before/after rewrites
