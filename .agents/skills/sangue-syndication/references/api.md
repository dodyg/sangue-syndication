# sangue-syndication API reference

Namespace: `sangue.syndication`. Package: `sangue_syndication` (repository
root), `caps: []`, version `0.1.0`, dependency `sangue_xml` (workspace member
`vendor/sangue-xml`). There are no imports: write `sangue.syndication.parse(...)`
and use the types with their full name.

## Entry points

```blood
pub fn parse(src: str) -> Feed fails { Error }
pub fn parse_bytes(bytes: [u8]) -> Feed fails { Error }
pub fn parse_with(src: str, options: Options) -> Feed fails { Error }
pub fn parse_bytes_with(bytes: [u8], options: Options) -> Feed fails { Error }
pub fn write(feed: Feed) -> str
pub fn write_rss(feed: Feed) -> str
pub fn write_atom(feed: Feed) -> str
pub fn write_with(feed: Feed, options: WriteOptions) -> str
pub fn Options.default() -> Options
pub fn WriteOptions.default() -> WriteOptions

/// RSS 2.0 / RFC 822 / RFC 1123 dates
pub fn parse_rfc822(s: str) -> Option<std.time.Timestamp>
pub fn format_rfc822(t: std.time.Timestamp) -> str
```

- `parse` / `parse_with` treat `src` as UTF-8 text (its bytes go to the XML
  parser). Pass documents that declare ISO-8859-1 or UTF-16 to
  `parse_bytes` / `parse_bytes_with` instead.
- `parse_bytes` detects UTF-8, UTF-16 LE/BE (with or without BOM), US-ASCII
  and ISO-8859-1, strips a BOM, normalizes CRLF/CR to LF.
- `parse*` fail with `Error`; `write*` cannot fail.
- `write(feed)` uses `feed.format`; `write_with` uses `options.format` when
  `.Some(format)` and `feed.format` otherwise.

### Namespace constants

```blood
pub const NS_ATOM: str = "http://www.w3.org/2005/Atom"
pub const NS_ATOM_03: str = "http://purl.org/atom/ns#"
pub const NS_XHTML: str = "http://www.w3.org/1999/xhtml"
pub const NS_XML: str = "http://www.w3.org/XML/1998/namespace"
pub const NS_DC: str = "http://purl.org/dc/elements/1.1/"
pub const NS_CONTENT: str = "http://purl.org/rss/1.0/modules/content/"
pub const NS_MEDIA: str = "http://search.yahoo.com/mrss/"
pub const NS_ITUNES: str = "http://www.itunes.com/dtds/podcast-1.0.dtd"
```

## Options

`Options` is a `Copy` struct with defaults; use `Options {}` or override with
`Options { field: value, ..Options.default() }`.

| Field | Type | Default |
|---|---|---:|
| `xml` | `sangue.xml.Options` | hardened profile below |
| `max_items` | `u32` | `1_000` |
| `max_field_bytes` | `u32` | `1_048_576` |
| `reject_doctype` | `bool` | `true` |
| `strict` | `bool` | `false` |

Default `xml` profile: `max_input_bytes: 8_388_608`, `max_depth: 128`,
`max_nodes: 200_000`, `max_attributes_per_element: 64`, `max_name_bytes: 256`,
`max_token_bytes: 1_048_576`, `max_entity_depth: 8`,
`max_entity_declarations: 0`, `entity_activation_bytes: 262_144`,
`entity_max_amplification: 20`, `max_entity_expansion_bytes: 16_777_216`,
`external_entities: .Forbid`.

`WriteOptions` (`Copy`): `format: Option<Format> = .None`,
`declaration: bool = true`.

## Errors

```blood
@derive(Eq)
pub struct Error {
    pub code: ErrorCode
    pub offset: u64     // 0-based byte offset in the normalized document text
    pub line: u64       // 1-based
    pub column: u64     // 1-based Unicode scalar column
    pub message: str
}
// impl std.Show: "line L, column C: message"
```

```blood
@derive(Copy, Eq, Show)
pub enum ErrorCode {
    Encoding { xml: sangue.xml.ErrorCode }   // InvalidUtf8, UnsupportedEncoding, InvalidChar, ...
    Xml { xml: sangue.xml.ErrorCode }        // MismatchedTag, UndeclaredEntity, ...
    ExternalEntity                          // external/unresolved entity reference
    DtdForbidden                            // DOCTYPE while reject_doctype is on
    NotAFeed                                // root is not <rss> / Atom <feed> / <entry>
    UnsupportedVersion                      // Atom 0.3 or RSS 1.0 (RDF)
    MissingElement                          // structure or strict required element
    InvalidAttribute                        // strict required attribute / invalid date ...
    LimitExceeded { limit: LimitKind }
}

@repr(u8) @derive(Copy, Eq, Show)
pub enum LimitKind {
    InputBytes Depth Nodes Attributes NameBytes TokenBytes
    EntityDepth EntityDeclarations EntityExpansion
    Items FieldBytes
}
```

`sangue.xml.Error` mapping: encoding/`Char` codes → `.Encoding { xml }`;
`LimitExceeded { limit }` → `.LimitExceeded` with the same limit;
`EntityBudgetExceeded` → `.LimitExceeded { limit: .EntityExpansion }`;
`ExternalEntityForbidden`/`ExternalEntityInAttribute` → `.ExternalEntity`;
everything else → `.Xml { xml }`. `DtdForbidden` and `ExternalEntity` raised by
our layer before/after XML parse use offset 0 / line 1 / column 1.

Lenient failures: `Xml`, `Encoding`, `ExternalEntity`, `DtdForbidden`,
`NotAFeed`, `UnsupportedVersion`, `MissingElement` for an RSS `<rss>` with no
`<channel>`, and `LimitExceeded`. `strict: true` adds:

- RSS: `version="2.0"` (`InvalidAttribute`), channel `title`/`link`/
  `description` (`MissingElement`), item `title` or `description`
  (`MissingElement`), `<enclosure>` `url`+`length`+`type`,
  `<source url>`, image `url`+`title`+`link` (`MissingElement`/`InvalidAttribute`),
  parseable dates (`InvalidAttribute`).
- Atom: feed and entry `id`, `title`, `updated` (`MissingElement`); feed
  `author` unless every entry has one or a `source` author; entry `content` or
  an alternate `link`; `summary` required with out-of-line `content`;
  person `name`; link `href`; category `term`; at most one `content`; valid
  RFC 3339 dates; `type="xhtml"` requires one XHTML `div`; text construct
  `type` must be `text`, `html` or `xhtml`.

## Model

`Format { Rss, Atom }`, `TextKind { Text, Html, Xhtml }` (`@repr(u8)`,
`@derive(Copy, Eq, Show)`).

```blood
@derive(Eq, Show) pub struct Text { pub value: str, pub kind: TextKind }

@derive(Eq, Show) pub struct Content {
    pub media_type: str   // "text" | "html" | "xhtml" | MIME type; "" means text
    pub value: str        // inline text, HTML text, or XHTML fragment (inner div content)
    pub src: Option<str>  // Atom out-of-line content; value is "" when set
}

@derive(Eq, Show) pub struct Person { pub name: Option<str>, pub email: Option<str>, pub uri: Option<str> }
@derive(Eq, Show) pub struct Category { pub term: str, pub scheme: Option<str>, pub label: Option<str> }

@derive(Eq, Show) pub struct Link {
    pub href: str
    pub rel: Option<str>        // None = Atom default "alternate"
    pub mime_type: Option<str>
    pub hreflang: Option<str>
    pub title: Option<str>
    pub length: Option<u64>
}

@derive(Eq, Show) pub struct Enclosure { pub url: str, pub mime_type: Option<str>, pub length: Option<u64> }

@derive(Eq, Show) pub struct Image {
    pub url: str
    pub title: Option<str>
    pub link: Option<str>
    pub width: Option<u32>
    pub height: Option<u32>
    pub description: Option<str>
}

@derive(Eq, Show) pub struct Generator { pub name: str, pub uri: Option<str>, pub version: Option<str> }

@derive(Eq, Show) pub struct Cloud {
    pub domain: Option<str>
    pub port: Option<u32>
    pub path: Option<str>
    pub register_procedure: Option<str>
    pub protocol: Option<str>
}

@derive(Eq, Show) pub struct TextInput {
    pub title: Option<str>
    pub description: Option<str>
    pub name: Option<str>
    pub link: Option<str>
}

@derive(Eq, Show) pub struct DcTerm { pub name: str, pub value: str }   // e.g. name "creator"

@derive(Eq, Show) pub struct MediaContent {
    pub url: Option<str>
    pub mime_type: Option<str>
    pub medium: Option<str>
    pub width: Option<u32>
    pub height: Option<u32>
    pub duration: Option<u32>
    pub thumbnail_url: Option<str>
    pub title: Option<str>
    pub description: Option<str>
}

@derive(Eq, Show) pub struct ITunesOwner { pub name: Option<str>, pub email: Option<str> }
@derive(Eq, Show) pub struct ITunesCategory { pub text: str, pub children: Vec<ITunesCategory> }

@derive(Eq, Show) pub struct ITunes {
    pub author: Option<str>
    pub subtitle: Option<str>
    pub summary: Option<str>
    pub image_url: Option<str>
    pub duration_secs: Option<u32>
    pub explicit: Option<bool>
    pub owner: Option<ITunesOwner>
    pub categories: Vec<ITunesCategory>
    pub keywords: Vec<str>
    pub episode: Option<u32>
    pub season: Option<u32>
    pub episode_type: Option<str>
    pub block: Option<bool>
    pub complete: Option<bool>
}

@derive(Eq, Show) pub struct RssSource { pub name: str, pub url: Option<str> }

@derive(Eq, Show) pub struct RssFeedData {
    pub version: Option<str>
    pub managing_editor: Option<str>
    pub web_master: Option<str>
    pub docs: Option<str>
    pub cloud: Option<Cloud>
    pub ttl: Option<u32>
    pub rating: Option<str>
    pub text_input: Option<TextInput>
    pub skip_hours: Vec<u8>
    pub skip_days: Vec<str>
}

@derive(Eq, Show) pub struct RssItemData {
    pub guid_is_permalink: Option<bool>   // None when the attribute is absent
    pub comments: Option<str>
    pub source: Option<RssSource>
}

@derive(Eq, Show) pub struct AtomFeedData {
    pub id: Option<str>
    pub generator: Option<Generator>
    pub icon: Option<str>
    pub base: Option<str>                  // feed xml:base
}

@derive(Eq, Show) pub struct AtomSource {
    pub id: Option<str>
    pub title: Option<Text>
    pub updated: Option<std.time.Timestamp>
    pub links: Vec<Link>
    pub authors: Vec<Person>
    pub contributors: Vec<Person>
    pub categories: Vec<Category>
    pub rights: Option<Text>
    pub subtitle: Option<Text>
    pub generator: Option<Generator>
    pub icon: Option<str>
    pub logo: Option<str>
}

@derive(Eq, Show) pub struct AtomEntryData {
    pub base: Option<str>
    pub lang: Option<str>
    pub rights: Option<Text>
    pub source: Option<AtomSource>
}

@derive(Eq, Show) pub struct Item {
    pub id: Option<str>                      // RSS guid text / Atom id
    pub title: Option<Text>
    pub link: Option<str>                    // RSS link / first Atom alternate
    pub summary: Option<Text>                // RSS description (Html) / Atom summary
    pub content: Option<Content>             // Atom content / RSS content:encoded (html)
    pub published: Option<std.time.Timestamp> // RSS pubDate / Atom published
    pub updated: Option<std.time.Timestamp>   // Atom updated
    pub authors: Vec<Person>
    pub contributors: Vec<Person>
    pub categories: Vec<Category>
    pub enclosures: Vec<Enclosure>
    pub links: Vec<Link>
    pub media: Vec<MediaContent>
    pub rss: Option<RssItemData>
    pub atom: Option<AtomEntryData>
    pub dublin_core: Vec<DcTerm>
    pub itunes: Option<ITunes>
}

@derive(Eq, Show) pub struct Feed {
    pub format: Format
    pub title: Option<Text>                  // RSS channel title / Atom feed title
    pub description: Option<Text>            // RSS channel description (Html) / Atom subtitle
    pub link: Option<str>                    // RSS channel link / first Atom alternate
    pub updated: Option<std.time.Timestamp>  // RSS lastBuildDate / Atom feed updated
    pub published: Option<std.time.Timestamp> // RSS channel pubDate
    pub language: Option<str>                // RSS language / Atom feed xml:lang
    pub copyright: Option<Text>              // RSS copyright / Atom rights
    pub image: Option<Image>                 // RSS image / Atom logo (url)
    pub generator: Option<Generator>
    pub authors: Vec<Person>
    pub contributors: Vec<Person>
    pub categories: Vec<Category>
    pub links: Vec<Link>                     // Atom link* / RSS channel atom:link*
    pub items: Vec<Item>
    pub rss: Option<RssFeedData>
    pub atom: Option<AtomFeedData>
    pub dublin_core: Vec<DcTerm>
    pub itunes: Option<ITunes>
}
```

## Parsing behavior

- **Format dispatch:** root local `rss` (any namespace, core matching uses
  the root's namespace, normally none) → RSS 2.0; root `{http://www.w3.org/2005/Atom}feed`
  or `entry` → Atom 1.0 (standalone `<entry>` gives a `Feed` with one item and
  no feed title/id); Atom 0.3 namespace or root local `RDF` →
  `.UnsupportedVersion`; anything else → `.NotAFeed`.
- **RSS:** channel must be a direct child of `<rss>`. Core elements matched
  in the channel namespace only (extensions never leak into core fields).
  Channel: `title` (Text), `link`, `description` (Html), `language`,
  `copyright` (Text), `managingEditor`, `webMaster`, `pubDate` → `published`,
  `lastBuildDate` → `updated`, `category` (`domain` → scheme), `generator`,
  `docs`, `cloud`, `ttl`, `rating`, `textInput`, `image`, `skipHours`,
  `skipDays`, `item`. Item: `title`, `link`, `description` → `summary`
  (Html), `author` → Person (`email (Name)` or `Name <email>`), `category`,
  `comments`, `enclosure` (kept only with a `url`; lenient keeps partial
  attributes), `guid` → `id` + `guid_is_permalink`, `pubDate` → `published`,
  `source` (`url` attribute). Extensions: Atom `link`, `dc:*`,
  `content:encoded` → `content` (`media_type: "html"`), `itunes:*`,
  `media:*`; `atom:link` in the channel → `Feed.links`.
- **Atom:** namespaced entities only in `NS_ATOM`. Feed and entry: `id`,
  `title`, `subtitle`, `updated`, `published`, `rights`, `summary`,
  `content`, `link`, `author`, `contributor`, `category`, `generator`,
  `icon`, `logo` → `Feed.image.url`, `source`, `entry`. Text constructs:
  `type` defaults to `text`; `html` value is the character data (escaped
  markup in XML decoded to text); `xhtml` value is the serialized inner
  content of the single XHTML `div` (wrapper stripped). Content: `src`
  (empty element, `value: ""`), `text`/`html` character data, `xhtml` inner
  `div` fragment, other MIME types inline (character data, or a serialized
  fragment when element children exist). `rel="enclosure"` links also become
  `Enclosure`s. `xml:base`/`xml:lang` are stored raw (`AtomFeedData.base`,
  `Feed.language`, `AtomEntryData.base/lang`). Feed `link`/item `link` are
  the first link with `rel` absent or `"alternate"`.
- **Lenient rules:** invalid dates → `.None`; missing/empty `link href`,
  category `term`, image `url`, enclosure `url` → skipped; repeated
  single-valued elements → first wins (Atom duplicate `content` only rejected
  under strict); unknown/foreign elements ignored; `*_dublin_core` keeps all
  `dc:*` terms in order, including repeats.
- **Date parsing:** RSS `parse_rfc822` accepts RFC 1123 (`Sat, 07 Sep 2002
  00:00:01 GMT`), numeric zones `+hhmm`/`+hh:mm`/`+hh`, US zones
  `EST EDT CST CDT MST MDT PST PDT`, `UT`/`UTC`/`Z`, optional weekday,
  1-2 digit day, full month names, omitted seconds, 2-digit years (`00-49`
  → 2000-2049, `50-99` → 1950-1999); rejects impossible dates and instants
  outside `std.time.Timestamp` (1677-2262). Atom dates use
  `std.time.parse_rfc3339` (fractional seconds, offsets).
- **Doctype/entities:** `reject_doctype` pre-scans the prolog (single-byte
  UTF-8/ASCII/ISO-8859-1; UTF-16 LE/BE with/without BOM), skipping XML
  declarations/PIs and comments. `<!DOCTYPE` in the prolog fails
  `.DtdForbidden`. Any `SkippedEntity` node fails `.ExternalEntity`.
  With `reject_doctype: false` and raised `max_entity_declarations`, internal
  entities expand normally; external entities still fail (`.Forbid` default).

## Writing behavior

- Output starts with `<?xml version="1.0" encoding="UTF-8"?>` unless
  `declaration: false`. Compact, deterministic, no invented timestamps or ids.
- RSS root: `<rss version="2.0"` plus `xmlns:atom`, `xmlns:dc`,
  `xmlns:content`, `xmlns:itunes`, `xmlns:media` only when used. Channel
  order: title, link, description, language, copyright, managingEditor,
  webMaster, pubDate, lastBuildDate, category*, generator, docs, cloud, ttl,
  textInput, rating, skipHours, skipDays, image, atom:link*, dc*, itunes*,
  item*. Item order: title, link, description, author*, category*, comments,
  enclosure*, guid, pubDate, source, content:encoded, media:*, dc*, itunes*.
  `guid` carries `isPermaLink` only when `RssItemData.guid_is_permalink` is
  `.Some`; `source` carries `url` when present; `author` is `email (Name)`,
  `email`, or `Name`.
- Atom root: `<feed xmlns="http://www.w3.org/2005/Atom"` plus `xmlns:dc`
  when used, `xml:lang` from `Feed.language`, `xml:base` from
  `AtomFeedData.base`. Child order: title, subtitle, id, updated, rights,
  generator, icon, logo, link*, author*, contributor*, category*, dc*,
  entry*. Entry: title, id, updated (`updated` else `published`), published,
  rights, summary, content, link*, author*, contributor*, category*, source,
  dc*; `xml:lang`/`xml:base` from `AtomEntryData`. A link is synthesized from
  `Feed.link`/`Item.link` only when no alternate link is in the link list;
  enclosure links are synthesized from `enclosures` unless an
  `rel="enclosure"` link with the same href exists.
- Text constructs: `Text` → plain element; `Html` → `type="html"` escaped
  text; `Xhtml` → `type="xhtml"` with `<div xmlns="http://www.w3.org/1999/xhtml">`
  around the raw fragment. Content: `src` → `<content [type] src="..."/>`;
  `xhtml` → wrapped fragment as above; otherwise escaped text, `type`
  omitted when `media_type` is `""` or `"text"`.
- Escaping: text escapes `&`, `<`, `>` and CR (`&#13;`); attributes escape
  `&`, `<`, `>`, `"`, tab (`&#9;`), LF (`&#10;`), CR (`&#13;`). Characters
  XML 1.0 forbids (control chars below U+0020 except tab/LF/CR, U+FFFE,
  U+FFFF) are dropped. No CDATA is emitted. `dc:NAME` is emitted only when
  `NAME` is a plain XML name (ASCII letter/`_`, then letters/digits/`_`/`-`/`.`);
  invalid names are skipped.
- RSS output omits `Item.links` and `Item.media` is emitted; Atom output omits
  `media:*` and `itunes:*`. Cross-format output maps unified fields
  (title, description/subtitle, link, dates, authors, categories, content,
  enclosures, id/guid) and keeps extensions that exist in that format.

## Library tests and benchmarks

- `date_tests.blood` (8), `xml_out_tests.blood` (6), `rss_tests.blood` (11),
  `atom_tests.blood` (14), `write_tests.blood` (15), `security_tests.blood`
  (16). Shared fixtures/helpers in `test_support.blood`.
- `bench_tests.blood`: `bench_parse_rss_1000`, `bench_write_rss_1000`,
  `bench_parse_atom_1000`, `bench_write_atom_1000` over generated 1000-item
  feeds (~400 KB).

## Recipes

### Walk items and read extensions

```blood
fn entries_summary(bytes: [u8]) -> str fails { sangue.syndication.Error } {
    let feed: sangue.syndication.Feed = sangue.syndication.parse_bytes(bytes)?
    let out: str = ""
    for item in feed.items {
        if item.title is .Some(t) {
            out.push(t.value)
            out.push("\n")
        }
        if item.content is .Some(c) {
            out.push(c.value)
            out.push("\n")
        }
        for cat in item.categories {
            out.push(cat.term)
            out.push("\n")
        }
        for dc in item.dublin_core {
            out.push(dc.name)
            out.push("=")
            out.push(dc.value)
            out.push("\n")
        }
    }
    out
}
```

### Build a feed and write Atom

```blood
fn build_atom() -> str {
    let feed: sangue.syndication.Feed = sangue.syndication.Feed {
        format: .Atom
        title: .Some(sangue.syndication.Text { value: "My Feed", kind: .Text })
        description: .None
        link: .Some("https://example.com/")
        updated: .Some(std.time.Timestamp { ns: 0 })
        published: .None
        language: .Some("en")
        copyright: .None
        image: .None
        generator: .None
        authors: [sangue.syndication.Person { name: .Some("Ada"), email: .None, uri: .None }]
        contributors: []
        categories: []
        links: []
        items: []
        rss: .None
        atom: .Some(sangue.syndication.AtomFeedData { id: .Some("urn:uuid:feed"), generator: .None, icon: .None, base: .None })
        dublin_core: []
        itunes: .None
    }
    sangue.syndication.write_atom(feed)
}
```

### Resolve relative links with `xml:base`

```blood
let base: str = if feed.atom is .Some(a) {
    if a.base is .Some(b) { b.clone() } else { "" }
} else { "" }
if item.link is .Some(rel) && base != "" {
    let absolute: str = std.url.resolve(base, rel)?.href()
    // use absolute
}
```

(`std.url.resolve(base, reference)` fails `std.Malformed`; `Url.href(u)`
returns the string.)
