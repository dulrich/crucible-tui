# crates/mdview/src module map

Moved out of the root `AGENTS.md` (read on demand). One line per module — the *why* is `crates/mdview/AGENTS.md` and the module's own header, which names the `TS_BASELINE` `src/*.ts` it ports.

```text
crates/mdview/src/
  main.rs           thin entrypoint; lib.rs dispatches `__parity` or the CLI
  cli.rs            arg parsing, width resolution, the view path, --check, --licenses
  pager.rs          less -R, stdout fallback, BrokenPipe as quiet success
  config.rs         XDG config load, color/hyperlinks directives, highlight-as write
  fsutil.rs         the shared atomic file writer and home lookup
  probe.rs          the East Asian Ambiguous probe and its cache
  render.rs         render entry: frontmatter, lex, context, visitors, walk, post-pass
  lex/              comrak tree -> marked-shaped tokens; token.rs (in src/) is the schema
  walk.rs           the owned token walk
  context.rs        the immutable per-render layout context
  list_layout.rs    the list/text layout state machine
  lists.rs          list composition, numbering, task states, de-drift, bullets
  blocks.rs         code, hr, html, paragraph, heading, blockquote
  inline.rs         inline visitors, the emoji pass, the colon sentinel
  table.rs          the wide-table allocator and emitter (table/tests*.rs)
  wikilink.rs       wiki-link styling and OSC-8 following; wikiresolve.rs resolves slugs
  frontmatter/      YAML split, core-schema parse, JS value model, metadata block
  style.rs          the committed SGR table and emitter; colour.rs the one policy decision
  ansi.rs           the sequence grammar and the OSC-8 emitter
  highlight.rs      syntect colorizer; lang.rs fence aliases; hljs_map.rs (generated)
  width.rs          the string-width port (width/tables.rs generated); text.rs, wrap.rs
  glyphs.rs         the Unicode/ASCII tier
  list_lines.rs     rendered-line primitives; overflow.rs the width gate
  emoji_data.rs     generated shortcode map
  parity.rs         the hidden `mdview __parity` JSONL servers the instruments drive
crates/mdview/tests/  integration tests: witnesses, golden replay (golden/), protocol
crates/mdview/notices/  vendored licence notices gen-licenses copies (see its README.md)
crates/mdview/syntaxes/ vendored grammars compiled in by build.rs
scripts/measure/    measurement-only modules: detectors, list-lines, overflow, the ansi scanner, the width Measure, the frontmatter split, manifest resolution
```
