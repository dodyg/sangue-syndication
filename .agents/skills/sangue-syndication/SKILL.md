---
name: sangue-syndication
description: Parse and write RSS 2.0 and Atom 1.0 (RFC 4287) feeds in Blood with the pure-Blood sangue-syndication library (unified Feed model, hardened parse limits, strict mode, XHTML content, Dublin Core/Media RSS/iTunes extensions, typed positioned errors). Use when a Blood task needs feed parsing or generation, RSS/Atom format questions, or when adding sangue_syndication as a dependency.
---

# sangue-syndication

Use `sangue_syndication` (namespace `sangue.syndication`) to parse RSS 2.0
and Atom 1.0 (RFC 4287) feeds into one model and write them back. It is pure
Blood: `caps: []`, no FFI, no I/O, and it parses XML with the vendored
`sangue_xml` workspace member (`vendor/sangue-xml`). Public entry points are
`parse`, `parse_bytes`, `parse_with`, `parse_bytes_with`, `write`, `write_rss`,
`write_atom`, and `write_with`.

**Quick facts:** lenient by default (missing data and bad dates become
`.None`), `strict: true` enforces RFC 4287 / RSS 2.0 requirements; DOCTYPE is
rejected before XML parsing; external entities are forbidden; limits are
ordinary `Error` values, never traps. Full API cheat sheet:
[`references/api.md`](references/api.md).

## Add the dependency

The library lives at the repository root (`package.blood`, `caps: []`). It
depends on `sangue_xml`, which must be a workspace member too. In a workspace
that includes this checkout and `vendor/sangue-xml`:

```blood
// workspace.blood
Workspace { members: [".", "vendor/sangue-xml", "my-app"] }
```

```blood
// package.blood of the consumer
Package {
    name: "my-app"
    deps: [Dep { name: "sangue_syndication" }]
}
```

Keep `caps` off the library; parsing and writing are pure. Only a program that
reads files or stdin needs `.Fs` / `.Stdio` / `.Env`.

## Quick recipes

### Parse bytes (primary path) and handle errors

```blood
fn titles(bytes: [u8]) -> str {
    try {
        let feed: sangue.syndication.Feed = sangue.syndication.parse_bytes(bytes)?
        let out: str = ""
        for item in feed.items {
            if item.title is .Some(t) {
                out.push(t.value)
                out.push("\n")
            }
        }
        out
    } catch {
        e => "invalid feed: $e"        // Error implements Show: "line L, column C: message"
    }
}
```

`parse_bytes` handles UTF-8, UTF-16 LE/BE (with or without BOM), US-ASCII and
ISO-8859-1, strips a BOM and normalizes line endings. `parse(src)` treats text
as UTF-8: a document declaring `ISO-8859-1` or `UTF-16` must go through
`parse_bytes`.

### Inspect the unified model

```blood
let feed: sangue.syndication.Feed = sangue.syndication.parse(xml)?
let is_atom: bool = feed.format is .Atom
let title: Option<str> = if feed.title is .Some(t) { .Some(t.value.clone()) } else { .None }
let link: Option<str> = feed.link
let items: u64 = feed.items.len()
let first = feed.items[0]
// Atom id / RSS guid:
let id: Option<str> = first.id
// RSS description or Atom summary (Text { value, kind }):
if first.summary is .Some(s) {
    let kind: sangue.syndication.TextKind = s.kind      // Text, Html or Xhtml
}
// Atom content or RSS content:encoded:
let content: Option<sangue.syndication.Content> = first.content
// RSS-only and Atom-only data:
let version: Option<str> = if feed.rss is .Some(r) { r.version.clone() } else { .None }
let atom_id: Option<str> = if feed.atom is .Some(a) { a.id.clone() } else { .None }
```

### Write RSS 2.0 or Atom 1.0

```blood
fn to_atom(xml: str) -> str fails { sangue.syndication.Error } {
    let feed: sangue.syndication.Feed = sangue.syndication.parse(xml)?
    sangue.syndication.write_atom(feed)
}

let rss: str = sangue.syndication.write_rss(feed)     // or write(feed): feed.format
let both: str = sangue.syndication.write_with(feed, sangue.syndication.WriteOptions {
    format: .Some(.Atom)
    declaration: false
})
```

Output is deterministic and compact, declares only the namespaces it uses,
escapes all text/attribute values, and drops characters XML 1.0 forbids.
`TextKind.Xhtml` and `Content { media_type: "xhtml" }` values are the inner
content of the XHTML `div` and are written as **raw markup**: they must be
well-formed XHTML (true for parsed values; callers building models by hand
must use `TextKind.Text`/`Html` for untrusted text).

### Strict mode and custom limits

```blood
// Strict: enforce RSS 2.0 / RFC 4287 required elements, attributes and dates.
let strict: sangue.syndication.Options = sangue.syndication.Options {
    strict: true
    ..sangue.syndication.Options.default()
}
let feed: sangue.syndication.Feed = sangue.syndication.parse_bytes_with(bytes, strict)?

// Trusted producer: allow DOCTYPE and more items.
let relaxed: sangue.syndication.Options = sangue.syndication.Options {
    reject_doctype: false
    max_items: 5_000u32
    ..sangue.syndication.Options.default()
}
```

`Options` fields (all have defaults; `Options.default()`): `xml:
sangue.xml.Options`, `max_items: u32 = 1_000`, `max_field_bytes: u32 =
1_048_576`, `reject_doctype: bool = true`, `strict: bool = false`.
`WriteOptions`: `format: Option<Format> = .None`, `declaration: bool = true`.

### Dates

Feed dates are `std.time.Timestamp` instants (UTC nanoseconds).

```blood
// RSS RFC 822/1123 (accepts GMT/UT/UTC/Z, US zones, +hhmm/+hh:mm/+hh, 2-digit year):
let when: Option<std.time.Timestamp> = sangue.syndication.parse_rfc822("Sat, 07 Sep 2002 00:00:01 GMT")
let text: str = sangue.syndication.format_rfc822(ts)   // "Sat, 07 Sep 2002 00:00:01 GMT"
// Atom RFC 3339:
let t: std.time.Timestamp = std.time.parse_rfc3339("2026-01-02T03:04:05Z")?
let s: str = std.time.format_rfc3339(t)
```

## Model map

`Feed { format, title, description, link, updated, published, language,
copyright, image, generator, authors, contributors, categories, links,
items, rss, atom, dublin_core, itunes }`;
`Item { id, title, link, summary, content, published, updated, authors,
contributors, categories, enclosures, links, media, rss, atom, dublin_core,
itunes }`.

- `Text { value, kind }` with `TextKind { Text, Html, Xhtml }`.
- `Content { media_type, value, src }` — Atom `content` (or RSS
  `content:encoded` with `media_type: "html"`).
- `Person { name, email, uri }`, `Category { term, scheme, label }`,
  `Link { href, rel, mime_type, hreflang, title, length }`,
  `Enclosure { url, mime_type, length }`,
  `Image { url, title, link, width, height, description }`,
  `Generator { name, uri, version }`, `Cloud`, `TextInput`, `DcTerm { name,
  value }`, `MediaContent`, `ITunes`, `ITunesOwner`, `ITunesCategory`.
- Side data: `RssFeedData` (version, managingEditor, webMaster, docs, cloud,
  ttl, rating, textInput, skipHours, skipDays), `RssItemData`
  (guidIsPermaLink, comments, source), `AtomFeedData` (id, generator, icon,
  base), `AtomEntryData` (base, lang, rights, source), `AtomSource`.

Mapping rules worth remembering:

- RSS `description` → `Item.summary` with kind `Html`; `content:encoded` →
  `Item.content` (`media_type: "html"`). Atom `type="text"|"html"|"xhtml"` →
  `TextKind.Text|Html|Xhtml`; xhtml holds the inner content of the `div`.
- Atom link `rel` is raw (`.None` = `alternate`); `rel="enclosure"` links are
  also pushed to `enclosures`. RSS `guid isPermaLink` is `.None` when absent.
- RSS `domain` ↔ `Category.scheme`; RSS `author` parses `email (Name)` or
  `Name <email>`.
- `xml:base`/`xml:lang` are kept (`Feed.language`, `AtomFeedData.base`,
  `AtomEntryData.base/lang`); URLs stay raw — resolve with
  `std.url.resolve(base, reference)`.
- Extensions: `content:encoded`, `dc:*` (ordered `DcTerm`s, repeats kept),
  `media:content`/`thumbnail`/`group`, iTunes elements, and `atom:link` in
  RSS. Unknown foreign markup is ignored and not preserved.
- A standalone Atom `<entry>` document parses as a `Feed` with one item.

## Errors

`Error { code, offset, line, column, message }` with `Show`
(`"$e"` → `line L, column C: message`). `ErrorCode`:
`Xml { xml }`, `Encoding { xml }`, `ExternalEntity`, `DtdForbidden`,
`NotAFeed`, `UnsupportedVersion`, `MissingElement`, `InvalidAttribute`,
`LimitExceeded { limit }`. `LimitKind`: `InputBytes`, `Depth`, `Nodes`,
`Attributes`, `NameBytes`, `TokenBytes`, `EntityDepth`,
`EntityDeclarations`, `EntityExpansion`, `Items`, `FieldBytes`.

Lenient parsing only fails on malformed XML, hostile input (DOCTYPE, external
entities, limits), wrong/unsupported root, or an RSS `<rss>` without
`<channel>`. `strict: true` adds RSS (`version="2.0"`, channel
title/link/description, item title-or-description, complete
`enclosure`/`source`/`image`, valid dates) and Atom (feed/entry `id`, `title`,
`updated`, feed author rule, entry content-or-alternate link, summary with
out-of-line content, person `name`, link `href`, category `term`, one
`content`, xhtml `div`, valid RFC 3339 dates) checks.

## Security defaults

`Options.default()` hands `sangue.xml` a hardened profile: 8 MiB input, depth
128, 200,000 nodes, 64 attributes per element, 256-byte names, 1 MiB tokens,
no custom entity declarations (`max_entity_declarations: 0`), entity
amplification 20x, `external_entities: .Forbid`. On top of that our layer:
`reject_doctype: true` scans the prolog before parsing (UTF-8/ASCII/ISO-8859-1
and UTF-16 LE/BE with or without BOM; skips comments and PIs); any
`SkippedEntity` fails as `.ExternalEntity`; `max_items` and `max_field_bytes`
bound item count and assembled fields/XHTML. Do not relax these defaults for
untrusted feeds.

## Do / don't

- Do use `parse_bytes` for network/file bytes; use `parse` only for UTF-8 text.
- Do handle `Error` (or `?`/`try/catch`); match on `ErrorCode` for programmatic
  decisions and show `Error` for positions.
- Do emit `dc:name` only via the model (`write_*` validates the name); never
  build XML by hand from feed strings.
- Do resolve relative links yourself with the stored `xml:base`.
- Don't feed model strings into `TextKind.Xhtml` or `media_type: "xhtml"`
  unless they are well-formed XHTML markup.
- Don't expect DTD validity checking, HTML entity decoding (`&nbsp;` fails),
  windows-1252/Shift_JIS decoding, foreign markup preservation, HTTP fetching,
  HTML feed discovery, media/iTunes output in Atom, or RSS item-level links
  other than enclosures in RSS output.
- Don't use `blood test` (workspace scope) expecting only this package's
  tests: it runs the vendored `sangue-xml` tests too. Run `blood test
  parse.blood` (or another source file) for sibling tests only.

## Working in the sangue-syndication repository

Run from the repository root (Blood 0.0.28+):

```powershell
blood check
blood lint
blood test
blood bench -k bench_
```

- Layers: `parse.blood` (entry, prologue DOCTYPE scan, XML error mapping,
  format dispatch), `rss_parse.blood`, `atom_parse.blood`, `extensions.blood`,
  `write.blood`, `rss_write.blood`, `atom_write.blood`, `xhtml.blood` (XHTML
  fragment serializer with namespace history), `xml_in.blood`, `xml_out.blood`,
  `date.blood`, `model.blood`, `error.blood`, `options.blood`.
- Tests: `date_tests.blood`, `xml_out_tests.blood`, `rss_tests.blood`,
  `atom_tests.blood`, `write_tests.blood`, `security_tests.blood`, with shared
  helpers and fixtures (`rss_full`, `rss_minimal`, `rss_extensions`,
  `atom_full`, `atom_minimal`) in `test_support.blood`.
- Benchmarks: `bench_tests.blood` (`bench_parse_rss_1000`,
  `bench_write_rss_1000`, `bench_parse_atom_1000`, `bench_write_atom_1000`).
- Keep the package at `caps: []`; all XML comes from `sangue.xml` and all
  output goes through the escaping helpers in `xml_out.blood`.
- Update `README.md` (user-facing) and `docs/design.md` (research and
  decisions) when behavior changes.

See [`references/api.md`](references/api.md) for every public type and field,
the namespace constants, exact writer output rules, and the test matrix.
