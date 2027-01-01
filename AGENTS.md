# Agent guide: sangue-syndication

`sangue_syndication` is a pure-Blood RSS 2.0 and Atom 1.0 (RFC 4287) parser
and writer. Library package at the repository root (`caps: []`, no FFI, no
I/O); namespace `sangue.syndication`.

- Workspace member: `vendor/sangue-xml` (git submodule, package `sangue_xml`,
  namespace `sangue.xml`). The root `package.blood` (version `0.1.0`, `caps:
  []`, dependency `sangue_xml`) depends on it by name.
- Agent skill: `.agents/skills/sangue-syndication/SKILL.md` with
  `references/api.md` (complete API cheat sheet). Copy the skill folder to
  `$HOME\.agents\skills\` to make it available to agents in other projects.
- Public API: `parse`, `parse_bytes`, `parse_with`, `parse_bytes_with`,
  `write`, `write_rss`, `write_atom`, `write_with`, `parse_rfc822`,
  `format_rfc822`; model types in `model.blood`; `Options`, `WriteOptions`;
  `Error`, `ErrorCode`, `LimitKind`; namespace constants `NS_*` in
  `xml_in.blood`.
- Layers: `parse.blood` (entry, prolog DOCTYPE scan, error mapping, dispatch),
  `rss_parse.blood`, `atom_parse.blood`, `extensions.blood` (iTunes, Media
  RSS), `rss_write.blood`, `atom_write.blood`, `write.blood`, `xhtml.blood`
  (XHTML fragment serializer), `xml_in.blood`, `xml_out.blood` (escaping),
  `date.blood` (RFC 822/1123).

## Commands

Run from the repository root (Blood 0.0.29+):

```powershell
blood check
blood lint
blood test
blood bench -k bench_
```

## Invariants

- Keep the package at `caps: []`; parsing and writing are pure. Only tests and
  benchmarks build strings in memory.
- XML comes from `sangue.xml` (`parse_bytes_with`); the writers build XML
  strings themselves with the helpers in `xml_out.blood` because
  `sangue.xml.Document` cannot be constructed by callers.
- Untrusted-input defaults live in `options.blood`: reject DOCTYPE in the
  prolog (UTF-16-aware pre-scan), forbid external entities, zero custom entity
  declarations, depth 128, 1 MiB tokens/fields, 1000 items. Do not relax them.
- All failures are `Error` values; never trap or `assert` on feed input.
- Model strings must never become element or attribute names, except `dc:*`
  where `is_element_name` gates emission. Text and attributes always go through
  `push_text` / `push_attr` (which drop invalid XML 1.0 characters).
- `TextKind.Xhtml` values and `Content { media_type: "xhtml" }` values are the
  inner content of the XHTML `div` and are written as raw markup; parsing
  produces them with namespaces resolved, so they are well-formed.
- Walk the `sangue.xml.Document` with `first_child`/`next_sibling` (never
  `doc.elements()` / `doc.find` in loops); match local names before fetching
  long namespace URIs.
- Keep `README.md` user-facing; research and decisions belong in
  `docs/design.md`.
- Update tests when parsing/writing behavior changes; keep `blood check`,
  `blood lint`, and `blood test` green.
- `LICENSE` is MIT; keep it intact.

## Notes

- `blood test` in a workspace runs the vendored `sangue-xml` tests too; use
  `blood test parse.blood` (or another source file) to run only this package's
  sibling tests.
- The `vendor/sangue-xml` submodule pins branch `feat/xml-parser`
  (commit `3dcb224`) until sangue-xml cuts a release tag.
