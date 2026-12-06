# mdview rendering record — passages moved out of `crates/mdview/AGENTS.md`

On-demand reads. `crates/mdview/AGENTS.md` keeps the rule and a pointer; the longer text lives here. Sibling records: `mdview-spec-record.md` (measurements), `list-pipeline.md`, `wiki-link-record.md`, `colour.md`, `ambiguous-width.md`.

## Two deferred findings that are current, retained behaviour

Both are user-approved deferrals (`plans/marked-terminal-replacement.md`, WP-6 amendment); a package that wants either starts from the numbers in `mdview-spec-record.md` and brings its own granted parity class.

- **The `extractCodeRanges` narrowing** (start on the next line when the opening marker has non-whitespace before it, etc.) is implemented, measured and **deliberately not applied**: it moves no rendered byte but narrows gate coverage (85 files would newly fail `--check` colourless, 164 forced), is ANSI-blind (triples under colour), and raises `overIndent`/`orphans`, which no parity class covers.
- **`rewriteTaskState` and its sentinel are retained**: GFM's tasklist regex only matches ` `, `x`, `X`, so the pre-pass is the only thing rendering every other Obsidian custom state as a glyph. `renderTaskState` covers the two positions the pre-pass cannot reach (blockquote and ordered-list task items) by mutating the item's first inline text token.

## The task-state pre-pass: why the repair was declined

The user withheld the class-C exception to delete the pre-pass; no behaviour changed. Full measurement: `mdview-spec-record.md`. What a future attempt must know (measured on the TypeScript baseline):

- **P1 — it corrupts 84 lines of verbatim *fenced* code in 2 files** (GFM `[ ]` rewritten to `○`, `classC=2` colourless); the cause is `preprocessBody`'s fence toggle disagreeing with marked about an unbalanced ` ``` `. The "teach the pre-pass about indented code" follow-up is **retired** (it would repair none of the 84). No gate in `verify` can see it.
- **P2 — the position the pre-pass cannot reach is empty in the corpus** (no blockquoted task item, no non-GFM state in an ordered list); `tests/lists.test.ts`'s "deferred residue" test grades a population the corpus does not contain.
- **P3 — removing the pre-pass breaks two files and `renderTaskState` cannot repair them:** `- [ ] 1. Alpha initialized` lexes, once marked strips `[ ] `, as a **nested ordered list**, so every item renumbers to `1.`; the damage is at lex time. `tests/fixtures/task-ordered-text.md` pins today's output; a package that deletes the pre-pass owns it and owes a repair for the nested lex.

**Rust status (drift flagged in the 2026-12-06 AGENTS pass, not re-measured):** `crates/mdview/src/lex/mod.rs` ("Task items (D-B)") reproduces the retired text pre-pass at token level as a per-line substitution on the lexer view, and its header says code blocks are verbatim ("D-B's fence repair") and that blockquote/ordered-list task items become real task items. So P1's fenced-code corruption is apparently repaired in the Rust lexer; verify before relying on P1-P3 above.

## Colourless gates: the layout half is closed

**The layout half is closed** (WP-3 of `plans/colour-policy.md`: `charDiff` 31 → 0, colour-off render byte-identical in 140/140 combos; the colourless render is the frozen baseline and every repair makes the *stripped colour-on* render equal it). The five instances of the mechanism — `fixNestedLists`, the empty-line filter, `wrapAnsi` (escape-only run), `isHardBoundary`, and the marker-shape guards / `substituteBullets` — and the repair are in `mdview-spec-record.md`. `stripAnsi` is a derivation of `ansi.rs`'s scanner (SGR, OSC-8, DCS, malformed) and `wrapAnsi` consumes the span sequence at both split paths, so no sequence can be cut or measured as text.

## Following wiki-links: locked decisions

Full text: `plans/follow-wiki-links.md`, "Decisions locked".

- **D1 — the root is Obsidian-style**: the nearest ancestor of the viewed file holding `.obsidian` or `.git` (file or directory — a worktree's `.git` is a file); else the file's own directory.
- **D2 — resolution order**: exact path relative to root, then a unique basename anywhere under it, then a deterministic tiebreak (fewest path segments, then lexicographically smallest) — exact-case first, then the whole ladder case-insensitively. A slug that is absolute or carries a `..` segment never resolves.
- **D3 — unresolved is unchanged**: no link, no marker, byte-identical to before.
- **D4 — prose only.** Paragraphs, list items, headings and blockquotes link; **table cells do not** (the flattener renders a styled span with no OSC-8, because the cell splitter would have to split sequences). Follow-up work, not a defect.
- **D5 — the existing hyperlink axis governs.** `ctx.hyperlinks` is the only gate, so `--plain`, `--hyperlinks=never`, a pipe and `--check` are unaffected by construction; no new flag, env var or config key.
- **D6 — the renderer reads no filesystem and no process state** (see the seam in `crates/mdview/AGENTS.md`).
- **D7 — a child link owns the destination.** `link` has **no nesting contract** (an inner open replaces the active destination and its close does not restore the outer), so if the rendered label already contains an OSC-8 open (the literal `ESC ] 8 ; ;`, which finds a tmux-enveloped child too) the wrap is suppressed and the resolver is not consulted.

## Command-line surface: config and resolver detail

- `color` in the config is `auto`/`always`/`never` and is **a directive rather than a boolean**, unlike the `emoji` key beside it (a user may want to write down "I know this key exists and I want the default"); it is the fifth slot in the precedence table in `colour.md`. `hyperlinks` is read the same way through `parse_colour_directive` and is its own independent axis with its own slot.
- **The fence-language resolver is a value, built once, with no process state behind it.** `run_view` (`cli.rs`) builds `FenceLanguageResolver::new` (`lang.rs`) from `config.highlight_as` after `load_config`, which merges the user's map over the built-ins, **freezes** it and closes over it; it rides the `LayoutContext` as `resolve_fence_language`. Calling the factory again yields an independent resolver. Callers with no user aliases (`scripts/sweep.ts`, `scripts/render-diff.ts`, tests that render directly) get the defaulted built-ins-only resolver. History: `mdview-spec-record.md`, code-review finding F4.
- Writes by `highlight-as` are atomic (temp file + `rename`), touch only `highlightAs[fence]`, and round-trip the *raw* JSON object (never the typed `MdviewConfig`, which would drop unknown keys); the output is `serde_json::to_string_pretty` plus a trailing newline, keys in file order (`preserve_order`) — JS `JSON.stringify` key order and number spelling are not reproduced.

## Rendering policy: the full text of the shortened bullets

- **Fenced code is never rewritten** — "never" is unqualified, and a fence nested inside another block keeps testing it: three passes rewrote one (in a list item, then again, then in a blockquote), **all shipped fully green**, because the exemption that makes fences safe from width gates also makes them invisible to them.
- **The highlighting path is dead under every test and gate, by the colour decision** (`highlightCode`/`highlight_code`, `blocks.rs`): every non-TTY run with nothing forced (`bun test`, `--check`, both sweeps, CI) and the format-preserving `formats` level (`--color=never`, `colour.md` Decision 3) take the raw-code branch. Exercising the styled path requires a `full` policy (an injected `{ sgr: "full" }` suffices, no subprocess); a gate that passes because the code under it never ran is the same trap as the fence exemption. In the TypeScript baseline the `try`/`catch` around highlight.js was live (unknown language: `console.error` and then a throw); in Rust the highlighter is syntect and `highlight_to_ansi` never throws, so that branch is unreachable (`blocks.rs`).
- **Unknown fence languages degrade silently**: `lang.rs` maps aliases, then falls back to `plaintext`; the original motivation was highlight.js's `Could not find the language 'x'` on stderr (once per fence; 280 `dataviewjs` fences in the vault).
- **The viewer never narrates parser internals to stderr.** TypeScript baseline: `yaml` reported recoverable oddities through `process.emitWarning` (Obsidian templates trigger it: `created: {{today}}`) and `formatMetaBlock` passed `logLevel: "error"` — **not `"silent"`**, which would let `title: [unterminated` come back silently guessed instead of failing and being shown raw. The Rust frontmatter parser (`frontmatter/mod.rs`, yaml-rust2 events) reports a parse failure as the `! could not parse frontmatter:` diagnostic plus the raw echo; keep that behaviour.
- **Known limitation, table in a list:** a markdown table nested *inside* a list item is re-wrapped as prose and its box drawing is mangled (the table renderer has no knowledge of later passes). Zero instances in the corpus; unfixed by choice.
- **`bun.lock` is tracked** (a published application ships the lockfile it was tested against); `.gitignore` is assembled from the in-house scaffolding skill's chunk files, with repo-local entries under `# --- project-specific ---`. Pinning direct dependencies does not reach the transitive tree.

## The `emoji` re-decision: the audit method

The 2026-07-28 rejection used 392 prose shortcodes across 59 files, but that test was a throwaway subagent invocation nothing in the repo could re-run, and its 59 files were reachable **only** through symlink-following the corpus was never meant to do (a corpus-*membership* bug, since fixed by explicit roots; the plan that named it is no longer under `plans/`). The test is committed as `scripts/emoji-audit.ts`: render each candidate token twice, `emoji` on vs off, and keep only tokens whose rendered bytes *differ* — a behavioural test, never a `node-emoji` lookup. Fence-aware (the `code` renderer never applies `transform`) and table-aware (`renderTable` never dispatches inline tokens), both verified per token against the real renderer. Result over the corrected corpus (~44.7k files, unsampled, no symlink-following): zero authored prose shortcodes in the user's own documents; the only hits are 10 tokens in 2 files inside vendored third-party clones. The "~468 KB binary saving" was asserted, never measured, and is noise (tens of bytes on a ~102 MB binary).

## Following wiki-links: seam and byte-stability (moved text)

**The seam is one optional context field.** `LayoutContext.resolve_wiki_link: (slug, fragment?) -> Option<String>` sits beside `resolve_fence_language`. `render` (`render.rs`) fills it from `RenderOptions.path` (set by `cli.rs`) only when `policy.hyperlinks` is true. `wikiresolve.rs` owns everything that touches a directory (root discovery, index, resolution order, URI) as a pure function of an injected `{ exists, list }` pair, so the renderer reads no filesystem and no process state (D6). Discovery is **lazy**: root and index are built on the first call.

Locked decisions D1-D7 (root = nearest ancestor holding `.obsidian` or `.git`, else the file's directory; exact path, then unique basename, then deterministic tiebreak; unresolved is byte-identical; prose only — **table cells do not link**; `ctx.hyperlinks` is the only gate; a child OSC-8 link in the label suppresses the wrap): `docs/agents/mdview-rendering-record.md`, "Following wiki-links: locked decisions", and the plan's "Decisions locked".

**Every gate stays byte-stable** because the resolver is optional and neither `scripts/corpus.ts` nor `scripts/colour-axis.ts` passes one (both render with hyperlinks off). The CLI witness must therefore force a **pseudo-TTY**: the non-TTY hyperlink ceiling (`colour.rs`) outranks `--hyperlinks=always`, so a piped run can never show an OSC-8 byte. The measured vault premise is in `docs/agents/mdview-spec-record.md`.

