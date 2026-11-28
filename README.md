# homebrew-tap

Official Homebrew Tap for **FEmacs** and the standalone **Elisp** Lisp runtime (`v0.0.1`).

## Install

```sh
brew install liuchong/tap/femacs
```

Or add the tap explicitly:

```sh
brew tap liuchong/tap
brew install femacs
```

Installs three binaries:

- `elisp` — Standalone, zero-C-dependency, No-GIL Elisp-compatible CLI & interactive TTY REPL (`elisp eval '(+ 20 22)'`).
- `femacs` / `fe` — macOS Fe editor CLI launchers (require a built/installed `Fe.app` or `Femacs.app`).

## Supported Targets

- macOS Apple Silicon (`aarch64-apple-darwin`) and Intel (`x86_64-apple-darwin`)
- Linux `aarch64` (`aarch64-unknown-linux-gnu`) and `x86_64` (`x86_64-unknown-linux-gnu`)

See https://femacs.com/ and https://github.com/liuchong/femacs for source code, documentation, and Cargo / npm / shell installers.
