# homebrew-tap

Personal Homebrew Tap for FEmacs and related CLI tools.

## Formulas

### `elisp` (`v0.0.1`)

Standalone, zero-C-dependency, No-GIL Elisp-compatible CLI and interactive REPL (`elisp eval '(+ 20 22)'`):

```sh
brew install liuchong/tap/elisp
```

### `femacs` (`v0.0.1`)

macOS Fe editor CLI launchers (`femacs` and `fe`; requires a built/installed `Fe.app` or `Femacs.app`):

```sh
brew install liuchong/tap/femacs
```

Or add the tap once and install either package:

```sh
brew tap liuchong/tap
brew install elisp
brew install femacs
```

## Supported Targets

- macOS Apple Silicon (`aarch64-apple-darwin`) and Intel (`x86_64-apple-darwin`)
- Linux `aarch64` (`aarch64-unknown-linux-gnu`) and `x86_64` (`x86_64-unknown-linux-gnu`)

Project site: https://femacs.com/ · Repository: https://github.com/liuchong/femacs
