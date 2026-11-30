---
name: decision-records-maintainer-skill
description: Maintain the decision-records repository itself - add or edit worked examples in locales/en-us, translate a locale, regenerate the root index and English variants, change the SvelteKit website, run the locale audit and site checks, commit/push/publish the site subtree, or review a contributor PR. Use when changing this repo's own docs, structure, or site (not when using the repo's templates to write someone else's decision record - see decision-records-skill for that).
---

# Decision-records maintainer skill

For work on the `decision-records` repo itself. It is spec-driven: a guide,
tutorial, template, checklists, help, and worked examples (English source in
`locales/en-us`), translated into many locales, plus a SvelteKit website and
two skills. If the task is "help me write a decision record", use
`decision-records-skill` instead.

## Read first

1. `AGENTS.md` (root) - map, rules, pre-commit list. Canonical guidance; there is no `CLAUDE.md`.
2. `spec/README.md` (also `spec/index.md`) is the single source of truth: `repository.md` (layout, counts, delivery, verification), `content.md`, `locales.md`, `website.md`, `agents.md`, `decision-record.md` (condensed DR spec), `locale-specific-search-picker/`. If anything disagrees with the spec, fix it to match (or change the spec first).
3. `AGENTS/*.md` task guides (see `AGENTS/README.md`): `translate-locale`, `add-example`, `update-website`, `publish`, `review`.
4. `decision-records.github.io/AGENTS.md` - website rules. `CONTRIBUTING.md` - contributor view.

Counts (sections, pages, examples, locales) live in the spec and `static/llms.json`; verify with `ls` rather than trusting prose.

## Layout

```
README.md                      English overview; locales/en-us/index.md is generated from it
spec/  AGENTS/  AGENTS.md      specification, task guides, agent rules
locales/en-us/                 source of truth: guide/ template/ tutorial/ examples/<slug>/ checklist/ help/
locales/en-001 en-gb en-gb-oxendict cy-001   GENERATED English variants - never hand-edit
locales/<code>/                translations; directory names translated too
scripts/audit-locales.py  build-root-index.py  build-english-variants.py
skills/                        decision-records-skill, decision-records-maintainer-skill
decision-records.github.io/    SvelteKit site, published by git subtree
```

## Rules

- Edit English in `locales/en-us` first, then translate; never the reverse. Translate locales one at a time (no parallel subagents).
- Every content directory has `index.md` plus `README.md` as a **symlink** (`ln -s index.md README.md`); edit `index.md` only.
- `locales/en-us/index.md` is generated: edit root `README.md`, then run `python3 scripts/build-root-index.py`, then `python3 scripts/build-english-variants.py`.
- Never hand-edit `.locale-peer-id` (new pages: `openssl rand -hex 16 > .locale-peer-id` once, in en-us), `decision-records.github.io/src/content/`, `src/lib/locale-*.json`, `static/llms.*`, sitemaps - regenerate with `pnpm run content`.
- Keep product names, code, URLs untranslated. Keep `AGENTS.md` under 40,000 bytes.
- When counts change, update spec, regenerated llms files, and both skills together.

## Adding an example (`AGENTS/add-example.md`)

1. `locales/en-us/examples/<slug>/index.md`: title in present tense; bullets Status (`request for comments`), Date, Decision-maker(s), Owner; a `Summary:` saying it is a work in progress; then the nine comprehensive-template sections (Issue, Assumptions, Constraints, Options considered, Argument, Decision = "Not yet decided" plus how to decide, Implications, Related decisions, Related notes with "Learn more"). No staff counts, currencies, prices; only verified links.
2. `ln -s index.md README.md`, fresh `.locale-peer-id`.
3. Add a list item in `locales/en-us/examples/index.md` (and the root `README.md` list if notable); update counts in `spec/index.md`, `spec/repository.md`, `spec/content.md`, `AGENTS.md`; add unusual terms to `cSpell.words` in `.vscode/settings.json`.
4. `python3 scripts/build-root-index.py && python3 scripts/build-english-variants.py && python3 scripts/audit-locales.py`, then `pnpm run content` in the site.

## Root README header

`README.md` opens with an HTML comment block (`browser`, `tracker`, `version`, `updated`, `contact`, `options`). On a material edit bump `version` (semver) and set `updated` to the current UTC ISO-8601 time; leave the rest alone.

## Checks (CI runs these on every push and PR: `.github/workflows/ci.yml`)

```sh
python3 scripts/audit-locales.py          # must exit 0
cd decision-records.github.io
pnpm install
pnpm run content                          # must leave no uncommitted changes
pnpm test && pnpm run check
pnpm run build && pnpm run verify && pnpm run a11y
```

## Commit, push, publish (`AGENTS/publish.md`, `spec/repository.md`)

- SSH-signed commits, present-tense imperative titles, trailer `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`; stage specific paths only.
- `origin` fetches from GitHub and pushes to GitHub, GitLab, and Codeberg; `git push origin main` updates all three.
- If the site directory changed, publish the subtree (`spec/website.md`): `git subtree push --prefix=decision-records.github.io site-origin main`, where `site-origin` is `git@github.com:decision-records/decision-records.github.io.git`.
- Never force-push or rewrite history unasked; "hold off" overrides auto-delivery. Do not claim the site redeployed unless checked.

## Pitfalls

- Older versions of this skill listed a "known gap" (missing `#lightweight-template` and `#choosing-which-template-to-use` anchors) and empty `topics/` placeholders. Both are stale: `template/index.md` now defines both headings and there is no `topics/` directory. Re-check with `grep -rn 'template/index.md#' locales/en-us`.
- The working tree is shared with other sessions and often has uncommitted site-content changes (for example deletions under `decision-records.github.io/src/content/`); inspect `git status` before staging.
- Hand-editing an English variant locale or the generated `en-us/index.md` is overwritten on the next build.
- Contact info in `CONTRIBUTING.md` and `CITATION.cff` should stay consistent; do not add a third address.
