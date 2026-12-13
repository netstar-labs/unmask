<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="unmask -- Confusable skeletons, zero external deps."/></picture>
</p>

<p align="center">
  <a href="#the-load-bearing-rule"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-load-bearing-rule.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-load-bearing-rule-light.svg"/><img src="./brand/readme/nav-load-bearing-rule.svg" alt="Load-Bearing Rule"/></picture></a>&nbsp;
  <a href="#where-it-fits"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-where-it-fits.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-where-it-fits-light.svg"/><img src="./brand/readme/nav-where-it-fits.svg" alt="Where It Fits"/></picture></a>&nbsp;
  <a href="#documentation"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-documentation.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-documentation-light.svg"/><img src="./brand/readme/nav-documentation.svg" alt="Documentation"/></picture></a>&nbsp;
  <a href="#layout"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-layout-light.svg"/><img src="./brand/readme/nav-layout.svg" alt="Layout"/></picture></a>&nbsp;
  <a href="#regenerating-on-a-new-unicode-release"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-regenerate.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-regenerate-light.svg"/><img src="./brand/readme/nav-regenerate.svg" alt="Regenerate"/></picture></a>
</p>

<p align="center">
  <a href="#the-load-bearing-rule"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-whole-mixed-script-homographs.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-whole-mixed-script-homographs-light.svg"/><img src="./brand/readme/card-whole-mixed-script-homographs.svg" width="48.8%" alt="Whole &amp; Mixed-Script Homographs"/></picture></a>&nbsp;
  <a href="#where-it-fits"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-generated-unicode-17-0-tables.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-generated-unicode-17-0-tables-light.svg"/><img src="./brand/readme/card-generated-unicode-17-0-tables.svg" width="48.8%" alt="Generated Unicode 17.0 Tables"/></picture></a>
</p>

---
<!-- markframe:end -->

Homograph / confusable detection for Go via the **UTS-39 skeleton** — reduce a
label to a canonical form under which every visual look-alike collides, then JOIN
it against your brand list. Pure Go, **zero external dependencies**; tables
generated from the Unicode data files.

```go
unmask.Confusable("pаypаl", "paypal")  // true  — Cyrillic а reads as Latin a
unmask.Confusable("g00gle", "google")  // true  — skeleton is case-folded (0 ⇄ O)
unmask.Skeleton("g00gle")              // "google"   (digit 0 ⇄ O, lower-cased)
unmask.Skeleton("amazon")              // "arnazon"  (m ⇄ rn, a multi-rune confusable)
unmask.MixedScript("pаypаl")           // true  — Latin + Cyrillic (strongest single signal)
unmask.Analyze("pаypal")               // {Skeleton:"paypal", Scripts:[Cyrillic Latin], MixedScript:true}
```

<!-- markframe:block:sec-rule:start -->
<a id="the-load-bearing-rule"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-rule.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-rule-light.svg"/><img src="./brand/readme/section-sec-rule.svg" width="100%" alt="01 -- The Load-Bearing Rule"/></picture>
</p>
<!-- markframe:block:sec-rule:end -->

**The skeleton is many-to-one and NEVER a lookup key.** `раypal.com` (Cyrillic)
skeletonises to the same string as the real `paypal.com`; using `skeleton ==
skeleton` as a block rule would flag the *legitimate* brand because someone
registered its homograph. Detection is a JOIN with a case-fold-aware guard —
`Confusable(candidate, brand)` — against the target list that is the actual
product; the guard is case-insensitive because DNS names are ("PayPal.com" and
"paypal.com" are one identity, not two).

`MixedScript` is the second, independent signal (a Latin label with one Cyrillic
character is suspicious with no target list). A **whole-script** confusable — an
all-Cyrillic label that reads as Latin — is *not* mixed-script and is caught only
by the skeleton; ship both.

<!-- markframe:block:sec-fits:start -->
<a id="where-it-fits"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-fits.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-fits-light.svg"/><img src="./brand/readme/section-sec-fits.svg" width="100%" alt="02 -- Where It Fits"/></picture>
</p>
<!-- markframe:block:sec-fits:end -->

unmask is the **UTS-39** (confusables) half of a host-canonicalization
toolkit; a separate UTS-46 tool is the **A-label / lookup key** half. Opposite
disciplines by design:

<!-- markframe:block:unmask-split-table:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/table-unmask-split-table.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/table-unmask-split-table-light.svg"/><img src="./brand/readme/table-unmask-split-table.svg" width="100%" alt="TABLE 1 — UTS-46 LOOKUP KEYS VS UTS-39 CONFUSABLE SKELETONS"/></picture>
</p>

<details>
<summary>Copy as Markdown</summary>

| Property | UTS-46 Tool (idna) | unmask (UTS-39) |
| :--- | :--- | :--- |
| `produces` | A-label lookup key | skeleton (clustering index) |
| `is a key?` | yes | never — JOIN index only |
| `tables` | vendored, pinned | generated, updated freely |

<sub>TABLE 1 — UTS-46 LOOKUP KEYS VS UTS-39 CONFUSABLE SKELETONS</sub>

</details>
<!-- markframe:block:unmask-split-table:end -->

Feed unmask the **U-label** (the pre-punycode Unicode host — from normie's
`Display` or `idna.ToUnicode`), **normalised to NFC** (`idna.ToUnicode` already
does this). Case need not be normalised — the skeleton is case-folded.
`MixedScript` is a **raw** signal: it fires on any 2+ scripts, including legitimate
multilingual labels (Han + Hiragana), so weight it with a target list rather than
treating it as a standalone verdict.

<!-- markframe:block:sec-docs:start -->
<a id="documentation"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-docs.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-docs-light.svg"/><img src="./brand/readme/section-sec-docs.svg" width="100%" alt="03 -- Documentation"/></picture>
</p>
<!-- markframe:block:sec-docs:end -->

- **Start here** — [docs/introduction.md](docs/introduction.md) ·
  [docs/executive-summary.md](docs/executive-summary.md)
- **Deep dive** — [docs/architecture.md](docs/architecture.md)
- **Operations** — [docs/userguide.md](docs/userguide.md)
- **Examples** — [example/README.md](example/README.md)

<!-- markframe:block:sec-layout:start -->
<a id="layout"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-layout-light.svg"/><img src="./brand/readme/section-sec-layout.svg" width="100%" alt="04 -- Layout"/></picture>
</p>
<!-- markframe:block:sec-layout:end -->

| File | Purpose |
|---|---|
| [unmask.go](unmask.go) | `Skeleton`, `Confusable`, `Scripts`, `MixedScript`, `Analyze`, `Map`, `Unicode` |
| [tables.go](tables.go) | generated confusable map + script ranges (Unicode 17.0.0) |
| [internal/gen/](internal/gen/main.go) | the generator — `go run ./internal/gen` (re-fetches + regenerates) |
| [doc.go](doc.go) | package doc — the JOIN rule and the UTS-46/UTS-39 split |
| [app/unmask/](app/unmask/main.go) | the CLI — `skeleton` · `check` · `version` |
| [docs/](docs/) | the introduction / executive-summary / architecture / userguide quartet |

<!-- markframe:block:sec-regen:start -->
<a id="regenerating-on-a-new-unicode-release"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-regen.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-regen-light.svg"/><img src="./brand/readme/section-sec-regen.svg" width="100%" alt="05 -- Regenerating on a New Unicode Release"/></picture>
</p>
<!-- markframe:block:sec-regen:end -->

```sh
go run ./internal/gen -v 16.0.0   # fetch + regenerate tables.go, then commit
```

Because the skeleton is a clustering key (never a stored lookup key), the tables
update freely every Unicode release with no migration — the opposite of `idna`'s
pinned mapping.

## Scope (v1)

The skeleton applies the confusables.txt MA mapping and lower-cases. Full UTS-39
additionally folds NFD around it (combining-mark canonical equivalence; supply NFC
input as a stand-in) and defines a five-level restriction status (which would stop
`MixedScript` over-firing on legitimate multilingual labels) —
restriction status from the augmented script sets; both are deferred — the MA
mapping alone covers the dominant domain-label homographs and `MixedScript`
delivers the primary script signal.

Go module `github.com/netstar-labs/unmask`. Standard library only. Build with
`GOWORK=off`.

## License

Licensed under the Apache License, Version 2.0 — see [LICENSE](LICENSE).

## Third-party notice

`tables.go` is generated (`internal/gen`) from Unicode's `confusables.txt` and
`Scripts.txt` data files. Those files are licensed under the [Unicode
License, Version 3](UNICODE-LICENSE.txt), not this project's Apache license;
that notice must accompany any copy of `tables.go` or its generated content.

---

<div align="center">

<sub>Visual modules rendered with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
