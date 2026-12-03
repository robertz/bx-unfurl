# Contributing

Issues and pull requests are welcome at <https://github.com/robertz/bx-unfurl>.

## Setup

BoxLang 1.19+ (Java 21) and CommandBox.

```bash
box install
bash scripts/test.sh
```

`scripts/test.sh` runs the specs twice, plain and with bx-compat-cfml loaded, which changes how BoxLang treats nulls. A change has to pass both. The specs point pages and providers at a server they start on a local port instead of the real sites.

## Changes

- Tabs in BoxLang, four spaces in JSON and YAML (`.editorconfig`).
- A spec in `tests/specs` for anything that changes what `unfurl()` or `unfurlHtml()` returns or refuses.
- A line under the next version in `CHANGELOG.md`. `scripts/release.sh` uses that section as the release notes, so keep the `**x.y.z**` heading format.
- A new key in the card, a new setting or a new error type goes in the README's tables too.

## Providers

One class per site in `models/providers`, extending `Provider.bx`, added to `CLASSES` in `models/Unfurler.bx` and to the `providers` setting in `ModuleConfig.bx`, and given an `endpoints` entry so `ProvidersSpec.bx` can point it at a local server. Fetch with the `fetcher` that `card()` is handed, like the others; a provider never opens its own connection.

## Java dependencies

Jars in `libs/` are committed. To change one, edit the version in `scripts/fetch-libs.sh`, run it (it checks each jar against Maven Central's SHA-1) and commit the result.

## Security problems

Not in a public issue: see [SECURITY.md](SECURITY.md).
