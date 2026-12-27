# blood-cross-references

A [Blood](https://github.com/anomalyco/blood) library and command-line tool that looks up the
cross references the **Treasury of Scripture Knowledge** (TSK, about 1880, public domain) lists
for a Bible verse. Give it "John 3:16" and it returns the related references, grouped by TSK
entry, in TSK order.

It works with references only. It does not fetch, display, search or ship Bible text, it is not
a Bible API client, and it makes no network calls. The bundled data holds verse numbers and
nothing else.

> **Blood is pre-alpha.** The language and its standard library change between releases, with
> no compatibility promises before 1.0. This project pins and is tested with **Blood 0.0.24**.

```console
$ xref "John 3:16"
John 3:16: 17 cross references (Treasury of Scripture Knowledge)
  1: Luke 2:14; Romans 5:8; 2 Corinthians 5:19-21; Titus 3:4; 1 John 4:9; 1 John 4:10; 1 John 4:19
  2: John 1:14; John 1:18; Genesis 22:12; Mark 12:6; Romans 5:10; Romans 8:32
  3: John 3:15; Matthew 9:13; 1 Timothy 1:15; 1 Timothy 1:16
```

The numbers on the left are TSK's entry numbers. In the printed TSK, each entry hangs off a word
or phrase of the verse; those catchwords quote the verse, so this project leaves them out.

## Build

You need Blood 0.0.24 and Clang 16 or newer (Linux x86-64, Linux arm64 or macOS 15+ arm64).

```sh
curl -fsSLO "https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh"
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

git clone https://github.com/coreyhaines31/blood-cross-references
cd blood-cross-references
blood pkg fetch
blood test
blood build -o ./xref
```

`package.blood` pins `toolchain: "0.0.24"`. A newer `blood` switches to the pinned version and
asks before downloading it; set `BLOOD_TOOLCHAIN=X.Y.Z` to override the pin.

## Command line

```console
$ xref --limit 10 "Ps 23:1"
Psalms 23:1: 10 cross references (Treasury of Scripture Knowledge)
  3: Psalms 79:13; Psalms 80:1; Isaiah 40:11; Jeremiah 23:3; Jeremiah 23:4; Ezekiel 34:11; Ezekiel 34:12; Ezekiel 34:23; Ezekiel 34:24; Micah 5:2

$ xref --flat --osis -n 3 1 Jn 4:8
1John.2.4
1John.2.9
1John.3.6

$ xref --json --limit 2 "Gen 1:1"
{"query":"Gen 1:1","verse":{"display":"Genesis 1:1","osis":"Gen.1.1","book":1,"chapter":1,"verse":1},"source":"Treasury of Scripture Knowledge","count":2,"entries":[{"entry":2,"references":[{"display":"Proverbs 8:22-24","osis":"Prov.8.22-Prov.8.24","book":20,"chapter":8,"verse":22,"end_chapter":8,"end_verse":24},{"display":"Proverbs 16:4","osis":"Prov.16.4","book":20,"chapter":16,"verse":4,"end_chapter":16,"end_verse":4}]}]}
```

| Option | Effect |
|---|---|
| `--json` | Print one JSON object. On an error, also print `{"error":{"code":...,"message":...}}`. |
| `-n N`, `--limit N` | Print at most N references, counted in TSK order across entries. |
| `--flat` | Print one reference per line, without entry numbers. |
| `--osis` | Print OSIS references (`Rom.5.8`) instead of names. |
| `--data PATH` | Read the data from PATH, gzip-compressed or plain. |
| `-h`, `--help` / `-V`, `--version` | Print help or the version. |

References can be written as `John 3:16`, `Jn 3.16`, `John.3.16`, `1 John 4:8`, `I John 4:8`,
`First John 4:8`, `Ps. 23:1`, `Song of Songs 2:1`, or as a unique start of a book name
(`Deuter 6:4`). In one-chapter books a bare number is the verse: `Jude 3`. Quotes are optional.

Each reference appears once, where TSK first lists it; repeats in later entries are dropped, and
an entry left empty disappears. A comma list in TSK (`Ps 33:6,9`) becomes separate references;
ranges (`Prov 8:22-24`) stay ranges.

**Exit status:** 0 when references were found; 1 when the reference is valid but TSK lists
nothing for it (which includes verses that do not exist, such as Psalm 23:7); 2 for bad input
(unknown book, chapter out of range, ranges, bad options); 3 when the data file is missing or
damaged.

**Finding the data:** `--data PATH`, else the `XREF_DATA` environment variable, else
`data/tsk.tsv.gz` in the current directory, beside the `xref` binary, or one directory above it.
Running the binary from the repository root, or keeping it next to a `data/` directory, needs no
setup.

## Library

Add the package to your `package.blood`. The package also contains the `xref` command, so a
dependency must grant the capabilities that command uses; the library functions themselves only
read the data file.

```blood
Dep {
    name: "xref"
    source: .Git { url: "https://github.com/coreyhaines31/blood-cross-references", branch: "main" }
    caps: [.Env, .Fs, .Process, .Stdio]
}
```

Run `blood pkg lock`, copy `data/tsk.tsv.gz` (and `data/NOTICE.md`) into your project, then:

```blood
namespace app

pub fn main() -> u8 needs { std.sys.Fs, std.sys.Stdio } {
    try {
        let idx = xref.Index.load("data/tsk.tsv.gz")?
        let verse = xref.Verse.parse("John 3:16")?
        for entry in idx.lookup(verse, .Some(5))? {
            for r in entry.references {
                std.sys.Stdio.write_out("${entry.entry}\t${r.display()}\t${r.osis()}\n")?
            }
        }
        0
    } catch {
        xref.BadReference { reason, .. } => { std.sys.Stdio.eprintln(reason); 2 },
        xref.BadData { reason, .. } => { std.sys.Stdio.eprintln(reason); 3 },
        std.sys.IoError { .. } => 3,
    }
}
```

The API, all in namespace `xref`:

- `Verse.parse(text) -> Verse fails { BadReference }` parses one verse. `Verse` has `book` (1 to
  66), `chapter` and `verse`, with `display()` ("John 3:16") and `osis()` ("John.3.16").
- `Index.load(path)` reads the data file (`needs { std.sys.Fs }`). `Index.from_bytes(bytes)` and
  `Index.from_text(text)` build an index from data you already hold, with no host access.
- `idx.lookup(verse, limit) -> Vec<Entry>` returns entries with each reference once, in TSK order,
  at most `limit` references when `limit` is `.Some(n)`. `idx.entries(verse)` returns the entries
  exactly as the data lists them. `idx.contains(verse)`, `idx.verse_count()` and
  `idx.entry_count()` describe the data.
- `Entry` has `entry` (TSK's sort order) and `references: Vec<Reference>`. `Reference` has `book`,
  `chapter`, `verse`, `end_chapter` and `end_verse`, with `display()` ("Leviticus 12:1-13:59"),
  `osis()` and `is_range()`.
- `dedupe(entries, limit)`, `flatten(entries)` and `reference_count(entries)` work on entry lists.
- `find_book(name)`, `book_name(book)`, `book_osis(book)`, `chapter_count(book)` and `is_book(book)`
  cover the 66-book table.

## Data source and license

`data/tsk.tsv.gz` (1.2 MB) is built from `tskxref.txt` in
[ariseshinestudio/TSK](https://github.com/ariseshinestudio/TSK), whose repository description
says "Treasury of Scripture Knowledge (original) ... License: Public Domain". The CrossWire SWORD
module of the same work states `DistributionLicense=Public Domain`. The data keeps its
public-domain status; the MIT license below covers the code only.

[`data/NOTICE.md`](data/NOTICE.md) records the source file and its checksum, how and when the
license was verified, and every change made to the data. In short:
[`tools/prepare_tsk.py`](tools/prepare_tsk.py) drops the catchword column (quoted Bible words),
writes references as numbers, splits comma lists, fixes 14 oddly written source references, and
drops 60 tokens that cannot be resolved. The result is 63,681 entries on 29,055 verses, with
378,691 references. To rebuild it, download `tskxref.txt` and run
`python3 tools/prepare_tsk.py tskxref.txt data/tsk.tsv.gz`; the output is byte-for-byte the same.

## Limits of v1

- One verse per query. Ranges (`John 3:16-18`) and whole chapters are refused.
- KJV verse numbering and the 66-book Protestant canon only; TSK has no deuterocanonical
  entries. References in other numbering systems need converting first.
- Book names are English. Verses past the end of a chapter are not detected as invalid; they
  simply have no entries (exit status 1).
- Results show TSK's entry numbers but not the catchwords that label them in print.
- No reverse lookup ("which verses point to Romans 5:8").
- The data is read from a file at run time; it is not embedded in the binary.

## Development

`blood test` runs the unit tests and the tests against the bundled data, all offline.
`sh tools/smoke.sh ./xref` checks a built binary's output and exit statuses. CI
(`.github/workflows/ci.yml`) installs the pinned toolchain and runs `blood pkg fetch`,
`blood check`, `blood test`, `blood build` and the smoke test.

## License

MIT, copyright (c) 2026 Corey Haines. See [LICENSE](LICENSE). The bundled TSK data is public
domain; see [data/NOTICE.md](data/NOTICE.md).

## Related

[Scholion Bible](https://scholionbible.com) is a free study Bible.

## Other Blood church libraries

- [blood-versification](https://github.com/coreyhaines31/blood-versification): a versification mapper that converts Bible references between numbering systems
- [blood-strongs](https://github.com/coreyhaines31/blood-strongs): looks up public-domain Strong's Hebrew and Greek dictionary entries by number
- [blood-lectionary](https://github.com/coreyhaines31/blood-lectionary): returns the appointed readings for a date from the 1871 revision of the 1662 Book of Common Prayer Table of Lessons, as references
- [blood-liturgical-calendar](https://github.com/coreyhaines31/blood-liturgical-calendar): computes Western church-year dates and seasons for a given year
