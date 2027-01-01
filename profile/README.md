<p align="center">
  <img src="https://raw.githubusercontent.com/skiffyard/.github/main/profile/skiffyard.svg" width="128" height="128" alt="Skiffyard">
</p>

# Skiffyard - small community decks for Jennifer

Skiffyard is a home for small **decks** - libraries for the
[Jennifer](https://github.com/jennifer-language/jennifer) language - that are
well made but serve a narrower audience. It is the sister organisation of
[Deckyard](https://github.com/deckyard), and like Deckyard it is **not part of
the Jennifer project**.

A skiff is a small, light boat, and Skiffyard is the smaller yard beside
Deckyard, where smaller decks are looked after. A deck here meets the same
technical requirements as a Deckyard deck; what it does not need yet is a large
user base:

- a named maintainer who uses what the deck wraps;
- a test suite that runs in CI without accounts or network, and checks of the
  requests a client sends, not only of the answers it parses;
- documentation that CI checks against the code, with every export in a
  cheatsheet;
- strict input validation, typed errors and a size cap and deadline on
  everything read from outside;
- the shared Deckyard CI layer, so a fix to how decks are built and checked
  reaches every deck at once.

## Where a deck belongs

| Tier | Scope | What it holds | How a deck gets there |
|---|---|---|---|
| 1 | core | the interpreter, its built-in libraries and bundled modules, maintained by the Jennifer project | - |
| 2 | [`@deckyard`](https://github.com/deckyard) | major community decks, each with its own maintainers | the requirements, a recent user base and a vote of the Deckyard maintainers |
| 3 | `@skiffyard` | smaller community decks: the same technical bar, a narrower audience | the requirements and a review by one maintainer |
| 4 | `@<user>` | anyone's decks, under the author's name | `jvc publish` |

A deck here that gathers users can be promoted to Deckyard, and a Deckyard deck
whose users are gone comes here.

## Decks

| # | Deck | What it does |
|--:|---|---|
| 1 | [`@skiffyard/clispinner`](https://github.com/skiffyard/deck-clispinner) | Terminal progress spinners in many styles, each colourable and at its own speed |
| 2 | [`@skiffyard/d64`](https://github.com/skiffyard/deck-d64) | Read, write, create and format Commodore 1541 D64 disk images |
| 3 | [`@skiffyard/download`](https://github.com/skiffyard/deck-download) | HTTP(S) downloads that resume, retry and fall back to mirrors, checked by sha256 or an Ed25519 signature |
| 4 | [`@skiffyard/genotf`](https://github.com/skiffyard/deck-genotf) | Genotyping file formats of the Applied Biosystems fragment-analysis software: Genotyper, GeneScan and GeneMapper documents, exported tables, OSIRIS reports |
| 5 | [`@skiffyard/gpiosysfs`](https://github.com/skiffyard/deck-gpiosysfs) | Raspberry Pi GPIO over sysfs (`/sys/class/gpio`), a drop-in for the gpio module Jennifer 0.29.0 removed |
| 6 | [`@skiffyard/hoymiles`](https://github.com/skiffyard/deck-hoymiles) | Hoymiles DTUs and HMS-W inverters over their local port: live data and performance mode, plain or AES-GCM encrypted |
| 7 | [`@skiffyard/javaser`](https://github.com/skiffyard/deck-javaser) | Java Object Serialization streams (.ser) as a navigable object graph, without running Java code |
| 8 | [`@skiffyard/mitoleaf`](https://github.com/skiffyard/deck-mitoleaf) | The mitoLEAF mitochondrial phylogeny: haplogroup tree and nearest-haplogroup lookup |
| 9 | [`@skiffyard/pagination`](https://github.com/skiffyard/deck-pagination) | Pagination for web pages: page arithmetic, the pager as data, and accessible HTML in four styles |
| 10 | [`@skiffyard/pdftools`](https://github.com/skiffyard/deck-pdftools) | Reading and changing existing PDFs through qpdf and poppler: info, merge, split, rotate, encrypt, text, render |
| 11 | [`@skiffyard/slurm`](https://github.com/skiffyard/deck-slurm) | Slurm jobs on the login node or over ssh: job specs, submit, status, wait, cancel, workspaces |
| 12 | [`@skiffyard/spotify`](https://github.com/skiffyard/deck-spotify) | A Web API client for Spotify: catalog, library, playlists and player control |
| 13 | [`@skiffyard/steam`](https://github.com/skiffyard/deck-steam) | A friendly layer over Valve's Steam Web API |
| 14 | [`@skiffyard/strider`](https://github.com/skiffyard/deck-strider-frequency-converter) | STRidER allele-frequency tables into a `forensicgenetics` frequency database |
| 15 | [`@skiffyard/tesseract`](https://github.com/skiffyard/deck-tesseract) | OCR through the Tesseract command line: text, words with boxes, hOCR, ALTO, searchable PDF |
| 16 | [`@skiffyard/texttransform`](https://github.com/skiffyard/deck-texttransform) | Text transformations in printf's modifier style: case conversions, slicing, truncation |
| 17 | [`@skiffyard/tmdb`](https://github.com/skiffyard/deck-tmdb) | A typed client for The Movie Database |
| 18 | [`@skiffyard/virtualboxws`](https://github.com/skiffyard/deck-virtualboxws) | Oracle VirtualBox 7 through its SOAP web service: machines, power, snapshots, clones, appliances, guest properties |
| 19 | [`@skiffyard/zmachine`](https://github.com/skiffyard/deck-zmachine) | A Z-machine interpreter: plays Infocom and Inform games, with Quetzal saves |

## Using a deck

Decks are installed with [jvc](https://jvc.jennifer-lang.dev/), Jennifer's
package manager:

```sh
jvc add @skiffyard/name
```

```jennifer
import "@skiffyard/name/" as name;
```

## Publishing your own deck

You do not need Skiffyard to release a deck. Put it in a public GitHub
repository, claim the scope matching your GitHub username (or one of your
organisations), tag the release with the manifest's version and publish it to
the [registry](https://registry.jennifer-lang.dev) with jvc:

```sh
jvc login
jvc claim yourname
git tag 0.1.0 && git push origin 0.1.0
jvc publish
```

`jvc publish` runs the same local quality gate (lint, tests, docblocks) and
publishes the tagged commit. A deck that meets the requirements above can then
join Skiffyard after one maintainer's review.

## Getting involved

Every deck welcomes co-maintainers. Fixes, tests and documentation are welcome
everywhere.
[CONTRIBUTING.md](https://github.com/skiffyard/.github/blob/main/CONTRIBUTING.md)
explains how a deck joins Skiffyard, how it moves on to Deckyard, and what
happens to a deck that loses its maintainer.

Report a security problem privately through the deck's **Security** tab, not as
a public issue.

## Trademarks

Third-party product and company names on this page and in the decks may be
trademarks of their respective owners;
[docs/trademarks.md](https://github.com/jennifer-language/jennifer/blob/main/docs/trademarks.md)
lists the ones the Jennifer docs name. Skiffyard is an independent project,
not affiliated with, sponsored or endorsed by any of them.
