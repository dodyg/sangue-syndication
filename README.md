# sangue-syndication

A pure-Blood RSS 2.0 and Atom 1.0 (RFC 4287) parser and writer.

`sangue-syndication` turns RSS 2.0 and Atom 1.0 feeds into one `Feed` model,
writes that model back as either format, and fails with typed, positioned
errors instead of trapping. It is pure Blood — `caps: []`, no FFI, no I/O, no
external packages — and it parses XML with
[sangue-xml](https://github.com/dodyg/sangue-xml), vendored as a workspace
member under `vendor/sangue-xml` (git submodule).

- **One model for both formats:** a unified `Feed`/`Item` with format side
  data (`RssFeedData`, `AtomFeedData`, ...) so RSS and Atom round-trip
  without loss, plus Dublin Core, `content:encoded`, Media RSS, iTunes and
  `atom:link` in RSS.
- **Safe by default:** hardened limits for untrusted feeds, DOCTYPE rejected
  before XML parsing, external entities forbidden, typed `Error` values with
  line/column positions.
- **Lenient or strict:** missing optional data becomes `.None`; `strict: true`
  enforces RSS 2.0 and RFC 4287 required elements, attributes and dates.
- **Deterministic writers:** escaped, sanitized, compact XML with only the
  namespace declarations the output uses; no invented ids or timestamps.
- **Ready for agents:** packaged skill at
  [`.agents/skills/sangue-syndication/SKILL.md`](.agents/skills/sangue-syndication/SKILL.md)
  with a full API cheat sheet in `references/api.md`.

## Package

| | |
|---|---|
| Package | `sangue_syndication` (repository root, `package.blood`) |
| Namespace | `sangue.syndication` (no imports; call with full names) |
| Version | `0.1.0` |
| Toolchain | Blood 0.0.28 (`blood check`, `lint`, `test`, `bench` green) |
| Capabilities | `caps: []` — no FFI, no host services, no I/O |
| Dependency | `sangue_xml` — workspace member `vendor/sangue-xml` (git submodule, branch `feat/xml-parser`) |
| Public entry points | `parse`, `parse_bytes`, `parse_with`, `parse_bytes_with`, `write`, `write_rss`, `write_atom`, `write_with`, `parse_rfc822`, `format_rfc822` |
| Types | `Feed`, `Item`, `Text`, `Content`, `Person`, `Category`, `Link`, `Enclosure`, `Image`, `Generator`, `Cloud`, `TextInput`, `DcTerm`, `MediaContent`, `ITunes`, `ITunesOwner`, `ITunesCategory`, `RssSource`, `RssFeedData`, `RssItemData`, `AtomFeedData`, `AtomSource`, `AtomEntryData`, `Format`, `TextKind`, `Options`, `WriteOptions`, `Error`, `ErrorCode`, `LimitKind` |
| Tests | `blood test` — 104 tests in `*_tests.blood` |
| Benchmarks | `blood bench -k bench_` — `bench_tests.blood` (generated 1000-item feeds) |
| Agent skill | `.agents/skills/sangue-syndication/SKILL.md` + `references/api.md` |
| Design notes | [docs/design.md](docs/design.md) |
| License | MIT ([LICENSE](LICENSE)) |

## Add the library

The library depends on `sangue_xml`, which must be a workspace member too. In
a workspace that includes this checkout and its vendored `sangue-xml`:

```blood
// workspace.blood (workspace root)
Workspace { members: [".", "vendor/sangue-xml", "my-app"] }
```

```blood
// package.blood of the consumer
Package {
    name: "my-app"
    deps: [Dep { name: "sangue_syndication" }]
}
```

The XML parser's own API and options are documented in
[`vendor/sangue-xml/README.md`](vendor/sangue-xml/README.md). A Git-tag
dependency (`blood pkg add github:dodyg/sangue-syndication@v0.1.0`) can only
be used once the repository is tagged and its submodule is included in the
checkout.

## Quick start

Blood has no imports: call the API with its full name.

```blood
fn summarize(bytes: [u8]) -> str {
    try {
        let feed: sangue.syndication.Feed = sangue.syndication.parse_bytes(bytes)?
        let title: str = if feed.title is .Some(t) { t.value } else { "(no title)" }
        "${title}: ${feed.items.len()} items"
    } catch {
        e => "invalid feed: $e"
    }
}
```

Parse from text or bytes, and write back:

```blood
fn convert(xml_text: str) -> str fails { sangue.syndication.Error } {
    let feed: sangue.syndication.Feed = sangue.syndication.parse(xml_text)?
    sangue.syndication.write_atom(feed)      // or write_rss(feed), or write(feed)
}
```

```blood
let rss: str = sangue.syndication.write_rss(feed)
let atom: str = sangue.syndication.write_atom(feed)
let same_format: str = sangue.syndication.write(feed)   // uses feed.format
```

`parse_bytes` is the primary entry point for files, network responses and
stdin: it detects UTF-8, UTF-16 LE/BE (with or without a BOM), US-ASCII and
ISO-8859-1, strips a UTF-8 BOM, and normalizes CRLF/CR to LF. `parse` treats
the text as UTF-8; pass a document that declares another encoding
(ISO-8859-1, UTF-16) to `parse_bytes` instead — a `str` whose declaration
says `ISO-8859-1` is reinterpreted byte-for-byte by the XML parser.

### Options

```blood
// Default: lenient parsing with hardened limits.
let feed: sangue.syndication.Feed = sangue.syndication.parse_bytes(bytes)?

// Strict: enforce RSS 2.0 / RFC 4287 required elements, attributes and dates.
let strict: sangue.syndication.Options = sangue.syndication.Options {
    strict: true
    ..sangue.syndication.Options.default()
}
let checked: sangue.syndication.Feed = sangue.syndication.parse_bytes_with(bytes, strict)?

// Trusted producer only: allow DOCTYPE and a larger item cap.
let relaxed: sangue.syndication.Options = sangue.syndication.Options {
    reject_doctype: false
    max_items: 5_000u32
    ..sangue.syndication.Options.default()
}
```

`Options` is a `Copy` struct; every field has a default (`Options.default()`
or `Options {}`):

| Field | Type | Default | Meaning |
|---|---|---:|---|
| `xml` | `sangue.xml.Options` | hardened profile below | Limits handed to the XML parser |
| `max_items` | `u32` | 1,000 | Maximum items (RSS) or entries (Atom) per feed |
| `max_field_bytes` | `u32` | 1 MiB | Maximum size of one assembled field or XHTML fragment |
| `reject_doctype` | `bool` | `true` | Reject a `<!DOCTYPE` in the prolog before XML parsing |
| `strict` | `bool` | `false` | Enforce required elements, attributes and valid dates |

The default `xml` profile is meant for untrusted feeds: 8 MiB input, nesting
depth 128, 200,000 nodes, 64 attributes per element, 256-byte names, 1 MiB
tokens, no custom entity declarations, entity amplification capped at 20x,
and `external_entities: .Forbid`.

`WriteOptions` (also `Copy`, all fields defaulted):

| Field | Type | Default | Meaning |
|---|---|---:|---|
| `format` | `Option<Format>` | `.None` | Feed format to write; `.None` writes `feed.format` |
| `declaration` | `bool` | `true` | Emit `<?xml version="1.0" encoding="UTF-8"?>` |

```blood
let out: str = sangue.syndication.write_with(feed, sangue.syndication.WriteOptions { format: .Some(.Atom) })
let bare: str = sangue.syndication.write_with(feed, sangue.syndication.WriteOptions { declaration: false })
```

## Errors

`parse*` fail with `sangue.syndication.Error`:

```blood
struct Error {
    code: ErrorCode
    offset: u64     // 0-based byte offset in the normalized text
    line: u64       // 1-based
    column: u64     // 1-based Unicode scalar column
    message: str
}
```

`Error` implements `std.Show`, so `"$e"` prints `line L, column C: message`.
`ErrorCode` tells the classes apart:

| Code | Meaning |
|---|---|
| `Xml { xml }` | XML well-formedness / namespace error from `sangue.xml` (`xml` is its `ErrorCode`) |
| `Encoding { xml }` | Encoding or XML `Char` failure (`InvalidUtf8`, `UnsupportedEncoding`, `InvalidChar`, ...) |
| `ExternalEntity` | External entity or unresolved `SkippedEntity` reference |
| `DtdForbidden` | A DOCTYPE appeared while `reject_doctype` is on (position 0/1/1) |
| `NotAFeed` | Root is neither `<rss>` nor an Atom 1.0 `<feed>` / `<entry>` |
| `UnsupportedVersion` | RSS 1.0 (RDF) or Atom 0.3 |
| `MissingElement` | A structurally required element is missing (always), or a `strict` requirement failed |
| `InvalidAttribute` | Required attribute missing or malformed value under `strict` |
| `LimitExceeded { limit }` | A limit was exceeded: XML limits (`InputBytes`, `Depth`, `Nodes`, `Attributes`, `NameBytes`, `TokenBytes`, `EntityDepth`, `EntityDeclarations`, `EntityExpansion`) or ours (`Items`, `FieldBytes`) |

In the default lenient mode, only malformed XML, hostile input (DOCTYPE,
external entities, limits), a wrong/unsupported root, or an RSS `<rss>` with
no `<channel>` fail; missing optional data and unparseable dates become
`.None`.

## The model

One `Feed` holds both formats; common fields are normalized and
format-specific data lives in side structures so a round trip loses nothing:

- `Feed`: `format` (`Rss`/`Atom`), `title: Option<Text>`,
  `description: Option<Text>` (RSS channel description, Atom subtitle),
  `link` (RSS channel link, first Atom `alternate`), `updated`, `published`,
  `language`, `copyright: Option<Text>`, `image`, `generator`, `authors`,
  `contributors`, `categories`, `links`, `items`, `rss: Option<RssFeedData>`,
  `atom: Option<AtomFeedData>`, `dublin_core: Vec<DcTerm>`,
  `itunes: Option<ITunes>`.
- `Item`: `id`, `title`, `link`, `summary`, `content`, `published`, `updated`,
  `authors`, `contributors`, `categories`, `enclosures`, `links`, `media`,
  `rss: Option<RssItemData>`, `atom: Option<AtomEntryData>`, `dublin_core`,
  `itunes`.
- Leaf types: `Text { value, kind }` with `TextKind { Text, Html, Xhtml }`,
  `Content { media_type, value, src }`, `Person { name, email, uri }`,
  `Category { term, scheme, label }`, `Link`, `Enclosure`, `Image`,
  `Generator`, `Cloud`, `TextInput`, `DcTerm`, `MediaContent`, `ITunes`,
  `ITunesOwner`, `ITunesCategory`, `RssSource`.
- Side data: `RssFeedData` (version, managingEditor, webMaster, docs, cloud,
  ttl, rating, textInput, skipHours, skipDays), `RssItemData`
  (guidIsPermaLink, comments, source), `AtomFeedData` (id, generator, icon,
  base), `AtomEntryData` (base, lang, rights, source), `AtomSource`.
- Dates are `std.time.Timestamp` instants (UTC nanoseconds since 1970). RSS
  dates parse as RFC 822 / RFC 1123 with the usual extensions (optional
  weekday, 1- or 2-digit day, 2-digit year, missing seconds, `GMT`/`UT`/`UTC`/`Z`,
  US zones, numeric offsets) via `sangue.syndication.parse_rfc822`;
  `sangue.syndication.format_rfc822` writes `Sat, 07 Sep 2002 00:00:01 GMT`.
  Atom dates use `std.time.parse_rfc3339` / `std.time.format_rfc3339`.

### Format mapping

- RSS `description` → `Item.summary` with `TextKind.Html`. RSS
  `content:encoded` → `Item.content` (`media_type: "html"`).
- Atom text constructs (`title`, `subtitle`, `summary`, `rights`):
  `type="text"` (default) → `TextKind.Text`, `type="html"` → `TextKind.Html`,
  `type="xhtml"` → `TextKind.Xhtml` holding the **inner content of the XHTML
  `div`** (the wrapper is stripped on parse and re-added on write).
- Atom `content`: `text`, `html`, `xhtml` (again the inner `div` content), an
  out-of-line `src` (`value` empty, `src` set), or another MIME type (inline
  character data; inline element markup is kept as a serialized fragment with
  namespaces, and is written back as escaped text — see Limitations).
- Atom `link` `rel` is stored raw (`.None` means the Atom default,
  `alternate`); `rel="enclosure"` links are also mapped into `enclosures`.
- `guid isPermaLink` is `.None` when the attribute is absent (its RSS default
  is true), `.Some(true/false)` when written.
- RSS categories map `domain` ↔ `scheme`; RSS `author` values are split into
  `email` and `name` from `email (Name)` or `Name <email>`.
- `xml:base` and `xml:lang` are preserved on the feed/entry
  (`AtomFeedData.base`, `Feed.language`, `AtomEntryData.base/lang`); link and
  content URLs are kept raw. Resolve relative URLs yourself with
  `std.url.resolve(base, reference)`.
- Extensions: `content:encoded`, Dublin Core (`dc:*`, kept as ordered
  `DcTerm` values with repeats), Media RSS (`media:content`,
  `media:thumbnail`, `media:group`), iTunes podcast elements, and `atom:link`
  inside RSS (written as `atom:link` again). Unknown/foreign markup is ignored
  for core fields and is not preserved.
- An Atom Entry Document (root `<entry>`) parses as a `Feed` with one item.
- Lenient parsing keeps the first occurrence of a repeated single-valued
  element; duplicate checks only run under `strict`.

## Writing

`write(feed)`, `write_rss(feed)`, `write_atom(feed)` and
`write_with(feed, options)` return a string. Output is deterministic (no
timestamps or random ids are invented), compact (no indentation), and emits
only the namespace declarations the output uses: `xmlns:atom`, `xmlns:dc`,
`xmlns:content`, `xmlns:itunes`, `xmlns:media` on an RSS root, and `xmlns` plus
`xmlns:dc` on an Atom root.

- Missing Atom `updated` falls back to `published`; missing `id`/`title` are
  simply omitted. The writer does not invent required values — use `strict`
  parsing/tests or validate before writing if the output must be complete.
- Text is escaped (`&`, `<`, `>`, CR as `&#13;`) and attribute values escape
  `&`, `<`, `>`, `"`, tab, LF and CR. Characters XML 1.0 forbids (control
  characters below U+0020 other than tab/LF/CR, U+FFFE/U+FFFF) are dropped.
- Atom `type="html"` and RSS descriptions/`content:encoded` are written as
  escaped character data (never as raw markup).
- Atom `type="xhtml"` text constructs and `content` are written inside
  `<div xmlns="http://www.w3.org/1999/xhtml">...</div>`. Their `value` must
  already be a well-formed XHTML fragment: when you build a model by hand, do
  not put untrusted text there — use `TextKind.Text` or `TextKind.Html`.
- `dc:NAME` elements are emitted only when `NAME` is a plain XML name
  (letters, digits, `_`, `-`, `.`, not starting with a digit); other names are
  skipped so model data never becomes markup.
- RSS output omits `Item.links`; Atom output does not emit `media:*` or
  `itunes:*` elements. Cross-format output maps the unified fields and keeps
  the extensions that belong to that format.

## Safety and security

The defaults are a hardened profile for untrusted feed input.

- **DOCTYPE is rejected before XML parsing** (`reject_doctype: true`). The
  prolog pre-scan understands UTF-8/ASCII/ISO-8859-1 and UTF-16 LE/BE (with or
  without BOM), and skips comments and processing instructions, so a DOCTYPE
  mentioned in a comment is not a false positive. A `<!DOCTYPE html>` page
  fails as `DtdForbidden`. This also sidesteps an algorithmic-complexity gap
  in `sangue-xml`'s internal DTD `ATTLIST` default processing.
- **Entity declarations are refused** by default (`max_entity_declarations: 0`)
  when `reject_doctype: false` allows an internal subset.
- **External entities are forbidden** (`.Forbid`), and any `SkippedEntity`
  node that appears anyway fails as `.ExternalEntity`. No external resource is
  ever fetched.
- **Bounds:** input bytes, depth (128), nodes (200,000), attributes per
  element (64), name bytes (256), token bytes (1 MiB), entity depth and
  expansion budgets, plus our `max_items` and `max_field_bytes`. Limit
  violations are ordinary `Error` values, never traps.
- **Writer sanitization:** see Writing above; text can never inject elements
  or attributes.

Hostile inputs covered by the tests include entity bombs, external entity
references, DOCTYPEs in UTF-16, comments/PIs containing DOCTYPE, deep nesting
(boundary 128/129), oversized tokens/inputs/fields, huge item counts,
unsupported encodings, invalid UTF-8, unknown roots and format versions, and
malformed XML.

## Limitations and non-goals

- Non-validating: no DTD validity checking, no XML 1.1, no XSD/XPath/XInclude.
  By default DOCTYPE is rejected altogether.
- Encodings: UTF-8, UTF-16 LE/BE, US-ASCII, ISO-8859-1. Other declared
  encodings (windows-1252, Shift_JIS, ...) fail with `UnsupportedEncoding`.
  UTF-32 is not supported.
- No HTML entity decoding: `&nbsp;` and other HTML named entities are not XML
  entities and fail as `UndeclaredEntity` unless declared in an allowed DTD.
- No HTTP fetching, HTML feed discovery, caching, authentication or
  HTML-to-plain-text conversion. This is a pure parse/write library.
- Foreign markup inside feeds and inside Atom `content` of non-XML MIME types
  is not preserved beyond what the model records; Atom `type="xhtml"`
  fragments are preserved as XHTML markup.
- Inline element markup inside a non-text/html/xhtml Atom `content` is parsed
  to a serialized fragment but written back as escaped text (documented above).
- Values stored for `TextKind.Xhtml` and XHTML `Content` are emitted as raw
  markup, so they must be well-formed XHTML (they are when they came from
  `parse`).
- RSS item-level `atom:link`/`links` other than `enclosure` are not emitted in
  RSS output; Atom output does not emit `media:*` or `itunes:*` elements.
- Element text content is preserved as written (no trimming); attribute values
  are preserved, and simple fields where surrounding space is not meaningful
  (`id`, `link`, dates, categories, person fields) are trimmed.

## Tests, benchmarks, and verification

```powershell
blood check
blood lint
blood test
blood bench -k bench_
```

- `*_tests.blood` covers the date parser/formatter, XML escaping helpers, RSS
  and Atom parsing (metadata, items/entries, text constructs, XHTML
  namespaces, extensions), writers and round trips (RSS, Atom, RSS↔Atom, exact
  output, escaping/injection, options), strict mode, encodings, limits, and
  hostile input: **104 tests**.
- Run `blood test parse.blood` (or another source file) to run only this
  package's sibling tests; plain `blood test` in the workspace also runs the
  vendored `sangue-xml` tests.
- `bench_tests.blood` benchmarks a generated 1000-item RSS 2.0 feed (~400 KB)
  and a 1000-entry Atom 1.0 feed: roughly 10-25 ms to parse and 1.3-2 ms to
  write per iteration (`-O3`; medians vary with machine load).

## Repository layout

| File | Purpose |
|---|---|
| `model.blood` | Unified `Feed`/`Item` model and builders |
| `parse.blood` | Public parse entry points, prolog DOCTYPE scan, XML error mapping, format dispatch |
| `rss_parse.blood` | RSS 2.0 extractor |
| `atom_parse.blood` | Atom 1.0 extractor |
| `extensions.blood` | iTunes and Media RSS parsing |
| `write.blood` | Public write entry points and shared writer helpers |
| `rss_write.blood` | RSS 2.0 writer |
| `atom_write.blood` | Atom 1.0 writer and shared XML writers |
| `xhtml.blood` | XHTML fragment serializer with namespace scopes |
| `xml_in.blood` | Namespace constants and XML reading helpers |
| `xml_out.blood` | Text/attribute escaping and element helpers |
| `date.blood` | RFC 822 / RFC 1123 date parsing and formatting |
| `error.blood`, `options.blood` | `Error`, `ErrorCode`, `LimitKind`, `Options`, `WriteOptions` |
| `vendor/sangue-xml` | `sangue_xml` workspace member (git submodule) |
| `.agents/skills/sangue-syndication/` | Agent skill: `SKILL.md` and `references/api.md` |
| `docs/design.md` | Research notes, compared approaches, and design decisions |
| `AGENTS.md` | Short guide for coding agents working in this repository |

## License

MIT. See [LICENSE](LICENSE).
