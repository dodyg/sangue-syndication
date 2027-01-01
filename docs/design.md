# Design and research notes

This file records how the design of `sangue-syndication` was chosen: the
research questions, what was compared, and the decisions behind the code in the
repository root. User-facing documentation is in [README.md](../README.md).

## Research approach

Three read-only research scouts worked in parallel before implementation:

1. **Blood and sangue-xml integration** — package layout and local dependency
   mechanism in Blood 0.0.25, model-layer idioms (structs, `Option`, `Vec`,
   views, builders, errors with `fails`), available `std.time` date helpers
   (RFC 3339 parse/format, civil formatting) and `std.text`/`std.url`
   helpers, and Blood pitfalls relevant to a tree-walking parser and writer.
2. **RSS 2.0, Atom (RFC 4287), and Rocket.Syndication** — the element sets,
   required/optional rules and text/date/person/link/content constructs of both
   specifications, the unified model and parser/writer behavior of
   [Rocket.Syndication](https://github.com/dodyg/rocket.syndication), and what
   to mirror versus drop.
3. **Safety, security, and performance** — the limits and guarantees of
   `sangue-xml` (options, error codes, encoding detection, DOCTYPE/DTD
   behavior), parser-hardening best practices, writer escaping obligations and
   string-building costs in Blood.

Findings were then folded into the design below. The implementation is
verified against Blood 0.0.29: `blood check`, `blood lint` (advice-only),
`blood test` (104 tests) and `blood bench` are green, and none of the 0.0.29
migration rules (`crypto.awslc`/`tls`/`ui` renames, `@sealed`, per-package
lints) apply here. The 0.0.29 advice-level lints that name this package's
public forwarding wrappers (`parse`, `parse_bytes`, `write`), the
`Options.default()`/`WriteOptions.default()` helpers, and the vendored
`sangue-xml` are kept as advice: those shapes match `sangue-xml`'s public API
and `blood lint` exits 0 for advice-only output. `sangue-xml` was vendored as
a git submodule under `vendor/sangue-xml` and declared as a workspace member:
Blood 0.0.25 resolves `.Path` dependencies only between workspace members and
`blood pkg add` from a Git URL fails on Windows in this toolchain, so a
submodule (pinned to `feat/xml-parser`, commit `3dcb224`) is the reliable
local dependency.

## What Rocket.Syndication gets right, and what was not mirrored

Mirrored in spirit:

- One unified `Feed`/`FeedItem` model that normalizes RSS and Atom while
  keeping per-format side data and common extensions (Dublin Core,
  `content:encoded`, Media RSS, iTunes).
- Lenient parsing by default; strict checks as an option.
- Writer emits only the namespace declarations the output uses.
- DOCTYPE is rejected (Rocket 0.2.0 / XmlEssentials behavior), UTF-16/UTF-8
  handling, `xml:base`/`xml:lang` are exposed.

Deliberately not mirrored:

- HTTP client, caching, authentication, retry/Polly, DI, logging, async
  streams — this library is pure parse/write (`caps: []`).
- Namespace-agnostic, case-insensitive RSS field lookup (it can grab foreign
  `dc:title`/`foo:link`). RSS core elements are matched in the channel's
  namespace (normally none); Atom elements in `http://www.w3.org/2005/Atom`.
- Random ids (`Guid.NewGuid()`) and `UtcNow` fallbacks: parse leaves missing
  ids as `.None`; write never invents values.
- Lossy merges: `content ?? summary`, `content:encoded ?? description`,
  channel `pubDate`/lastBuildDate merging, `managingEditor`/`webMaster`
  folded into authors. Keep them separate: `Feed.published`/`Feed.updated`,
  `Item.summary`/`Item.content`, `RssFeedData.managing_editor`/etc.
- System.Uri absolute-only handling: URIs/IRIs and `xml:base` are stored raw;
  `std.url.resolve` resolves relative references.
- Loss of XML error positions: our `Error` keeps the `sangue.xml` code,
  offset, line and column.
- Atom text construct `type` was ignored in Rocket; here `TextKind` records
  `Text`/`Html`/`Xhtml` and the XHTML `div` wrapper is stripped/re-added so
  round trips are exact.

## Package and layer structure

`sangue_syndication`, namespace `sangue.syndication`, `caps: []`, pure
Blood, one dependency (`sangue_xml`). Files follow the `sangue-xml` precedent:

| File | Responsibility |
|---|---|
| `model.blood` | `Feed`, `Item`, leaf types and builders |
| `parse.blood` | Entry points, DOCTYPE prolog scan, XML error mapping, format dispatch |
| `rss_parse.blood`, `atom_parse.blood`, `extensions.blood` | Extractors |
| `write.blood`, `rss_write.blood`, `atom_write.blood` | Writers |
| `xhtml.blood` | XHTML fragment serializer with namespace history |
| `xml_in.blood`, `xml_out.blood` | Reading helpers/constants; escaping and element helpers |
| `date.blood` | RFC 822/1123 dates (Atom uses `std.time` RFC 3339) |
| `error.blood`, `options.blood` | Error taxonomy and options |

`sangue.xml.Document` is immutable and has no public constructor, so the
writers build XML strings directly with escaping helpers rather than a DOM.

## Parsing decisions

- **Input:** `parse_bytes` is primary (encodings detected by sangue-xml:
  UTF-8, UTF-16 LE/BE, US-ASCII, ISO-8859-1). `parse(src)` passes UTF-8 text as
  bytes; the README documents the ISO-8859-1 double-encoding caveat.
- **DOCTYPE:** rejected in a pre-parse prolog scan (`reject_doctype: true`)
  that handles UTF-8/ASCII/ISO-8859-1 and UTF-16 LE/BE with or without BOM and
  skips comments/PIs. Rationale: matches Rocket/XmlEssentials, avoids an
  algorithmic-complexity gap found in sangue-xml's internal DTD `ATTLIST`
  default processing (`apply_defaults` iterates all declarations of an element
  per start tag), and blocks entity-expansion attacks at the door.
  `max_entity_declarations: 0` adds a second barrier when DOCTYPE is allowed.
- **External entities:** `.Forbid` in the XML options plus a post-parse
  `skipped_entity_count() == 0` check → `.ExternalEntity`. No I/O exists
  (`caps: []`).
- **Limits:** XML profile: 8 MiB input, depth 128, 200k nodes, 64 attributes,
  256-byte names, 1 MiB tokens, entity depth 8, no declarations, 20x
  amplification, 16 MiB expansion cap. Depth 128 (rather than Rocket's 64)
  leaves room for messy real-world XHTML inside Atom `type="xhtml"`. Layer
  limits: `max_items` 1000 (failure `.LimitExceeded { limit: .Items }`, not
  silent truncation) and `max_field_bytes` 1 MiB for assembled fields and
  serialized XHTML (a token limit alone does not bound concatenated text runs).
- **Error taxonomy:** `Error { code, offset, line, column, message }` +
  `Show`, following sangue-xml. `ErrorCode` separates `Xml`, `Encoding`,
  `ExternalEntity`, `DtdForbidden`, `NotAFeed`, `UnsupportedVersion`,
  `MissingElement`, `InvalidAttribute` and `LimitExceeded { limit }`;
  XML limit kinds are mapped one-to-one, `EntityBudgetExceeded` maps to
  `EntityExpansion`.
- **Lenient vs strict:** lenient never fails on missing optional data or bad
  dates (they become `.None`); structural failures (`<rss>` without
  `<channel>`, wrong root, DOCTYPE, limits, malformed XML) always fail.
  `strict: true` adds RSS (`version="2.0"`, channel title/link/description,
  item title-or-description, complete `enclosure`/`source` attributes,
  complete `image`, valid dates) and Atom (feed/entry `id`, `title`,
  `updated`; feed author unless every entry has one; entry content or
  alternate link; summary with out-of-line content; person `name`; link
  `href`; category `term`; one `content`; xhtml `div`; valid RFC 3339
  dates).
- **Navigation:** walk with `first_child`/`next_sibling` in one pass per
  element (no `doc.elements()`/`doc.find`/`doc.children()` inside loops),
  match local names first and only fetch namespace URIs when needed.
- **Text constructs:** `type="xhtml"` is serialized back to a fragment with
  `xhtml.blood`, which keeps a namespace-binding history so the fragment can
  be re-parsed standalone and re-serialized identically (including foreign
  prefixes/attributes). RSS `description` maps to `TextKind.Html`;
  `content:encoded` to `Item.content` with `media_type: "html"`.
- **Dates:** `date.blood` parses RFC 822/1123 with common real-world variants
  (optional weekday, 1-2 digit day, 2-digit year, missing seconds, named US
  zones, `UTC`/`UT`/`Z`, `±hhmm`/`±hh:mm`/`±hh`) into a
  `std.time.Timestamp`, bounds-checked against `i64` nanoseconds. Atom uses
  `std.time.parse_rfc3339`; `std.time.format_rfc3339` and
  `std.time.push_civil`/RFC 822 formatting write back in UTC.
- **Extensions:** `content:encoded`, `dc:*` (ordered, repeated terms kept),
  Media RSS (`media:content`/`thumbnail`/`group`), iTunes (author,
  subtitle, summary, image, duration parsing `H:MM:SS`/`M:SS`/seconds,
  explicit values, owner, nested categories, keywords, episode/season/type,
  block/complete) and `atom:link` in RSS.

## Writing decisions

- Deterministic compact output; declaration `<?xml version="1.0" encoding="UTF-8"?>`
  on by default (`WriteOptions.declaration`).
- RSS root emits only used prefixes (`atom`, `dc`, `content`, `itunes`,
  `media`); channel-level `atom:link` is written as `<atom:link .../>`.
- Atom text constructs: `Text` → plain element; `Html` → `type="html"`
  with escaped character data; `Xhtml` → `type="xhtml"` with the fragment
  inside `<div xmlns="http://www.w3.org/1999/xhtml">`. Same for `content`
  plus `src` (empty element) and other MIME types (escaped text).
- Escaping: text escapes `& < >` and writes CR as `&#13;`; attributes
  escape `& < > "` plus tab/LF/CR as character references. XML-forbidden
  characters are dropped (never emitted), so model strings cannot produce
  ill-formed XML. `]]>` is harmless because every `>` is escaped. No CDATA
  is emitted.
- Model strings are never used as element names; `dc:NAME` is emitted only
  when `NAME` passes `is_element_name`.
- Missing Atom `updated` falls back to `published`; nothing else is invented.

## Testing and benchmarks

- Unit tests (in `*_tests.blood`): date parser/formatter (8), XML escaping
  helpers, RSS parsing (11+), Atom parsing (14+), writers and round trips
  (RSS, Atom, RSS↔Atom, exact output, escaping/injection, options), security
  and limits (16): entity bombs, external entities, UTF-16 DOCTYPE, DOCTYPE in
  comments/PIs, depth boundary 128/129, token/input/items/field limits,
  encodings (UTF-8 BOM, ISO-8859-1, Shift_JIS, invalid UTF-8), XML error code
  mapping, unknown roots/versions, strict RSS and Atom checks.
- `blood bench -k bench_` on the development machine (-O3, Blood 0.0.29),
  generated 1000-item RSS 2.0 feed (~400 KB) and 1000-entry Atom 1.0 feed:
  parse RSS ≈ 17-23 ms, parse Atom ≈ 12-20 ms, write RSS ≈ 1.3-1.8 ms, write
  Atom ≈ 1.0-1.7 ms per iteration (medians vary with machine load). Extraction
  cost is a small fraction of the XML parse cost (sangue-xml parses a 400 KB
  document in roughly 10-12 ms).

## Known limitations

- Non-validating; no DTD validity, XML 1.1, XSD/XPath/XInclude/C14N; DOCTYPE
  rejected by default; no external entity/DTD loading.
- Encodings limited to what sangue-xml decodes (UTF-8, UTF-16 LE/BE, US-ASCII,
  ISO-8859-1); no windows-1252/Shift_JIS transcoding.
- HTML named entities (e.g. `&nbsp;`) are not XML entities and fail unless a
  DTD (which is rejected by default) declares them.
- Unknown foreign markup is not preserved; text constructs and content use the
  model above; RSS item-level non-enclosure links and Atom output of
  `media:*`/`itunes:*` are not emitted.
- Inline element markup inside non-text/html/xhtml Atom content is parsed to a
  fragment but written back as escaped text.
- `TextKind.Xhtml` and XHTML `Content` values are written as raw markup and
  must be well-formed XHTML (true for parsed values; callers constructing
  models by hand must escape untrusted text themselves or use `Text`/`Html`).
- No HTTP fetching, HTML feed discovery, caching or HTML-to-text helpers.
- Upstream `sangue-xml` is pre-1.0 and the submodule pins a development
  branch commit; bump the submodule when it tags a release.
