# Juan’s Homebrew Tap

Install Juan’s command-line tools with Homebrew.

[![Formula updates](https://github.com/juan294/homebrew-tap/actions/workflows/update.yml/badge.svg)](https://github.com/juan294/homebrew-tap/actions/workflows/update.yml)

The tap follows each tool’s published npm releases. Its formulae supply their own Node runtime, so you can use Homebrew for installation and upgrades.

<a href="https://chapa.thecreativetoken.com/u/juan294"><img src="https://chapa.thecreativetoken.com/u/juan294/badge.svg" alt="Juan González’s Chapa impact badge" width="100%" /></a>

## Get started

Choose the command for the tool you want:

```sh
brew install juan294/tap/gh-glance
brew install juan294/tap/sutura
brew install juan294/tap/summon
```

[gh-glance](https://github.com/juan294/gh-glance) and [Sutura](https://github.com/juan294/sutura) support macOS and Linux. [Summon](https://github.com/juan294/summon) requires macOS. Upgrade with `brew update` and `brew upgrade`.

If you installed a tool with npm, remove that copy first to avoid running two versions. The [tap guide](docs/tap-guide.md) has the migration steps and explains how formula updates work.
