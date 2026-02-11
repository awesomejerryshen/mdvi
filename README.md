# mdvi

> **This repository is a fork/clone of the original mdvi project**
>
> **Original Project:** https://github.com/taf2/mdvi
>
> **Original Author:** taf2 (https://github.com/taf2)
>
> **Original License:** MIT

---

This repository contains a copy of the excellent `mdvi` terminal markdown viewer, cloned for study and reference purposes. All credit for the original work goes to the original author.

## About mdvi

`mdvi` is a terminal markdown viewer with Vim-style navigation.

It renders markdown into a polished full-screen TUI with fast keyboard navigation, clear typography, and predictable behavior for large files.

<img width="1595" height="582" alt="Screenshot 2026-02-10 at 4 58 34 PM" src="https://github.com/user-attachments/assets/1b2da7a1-b5fb-4169-9d10-bcd97a07ae45" />

## Features

- Full-screen terminal viewer (`crossterm` + `ratatui`)
- Vim-style navigation controls
- Visible cursor and `line:column` cursor position in the status bar
- High-quality markdown rendering via `pulldown-cmark`
- Support for:
  - headings
  - lists and task lists
  - blockquotes
  - inline markdown images (`![alt](...)`) and HTML `<img ...>` tags
  - syntax-highlighted fenced code blocks and inline code
  - links, tables, footnotes, emphasis/strong/strikethrough
- Configurable image backend via `--image-protocol` (`auto`, `halfblocks`, `sixel`, `kitty`, `iterm2`)
- Live reload (`r`) when the file changes on disk
- Start at specific line (`--line`)
- Works with standard terminal keys (arrows, page up/down, home/end)

Notes:
- Local, `file://`, and remote `http://` / `https://` image sources are supported.
- On macOS, terminal-native image protocols can trigger an "Allow Terminal-Initiated Display?" prompt.
  Use `--image-protocol halfblocks` if you want image rendering without that dialog.
- Fenced code blocks with language tags (for example, a block tagged `rust`) render with syntax highlighting.

## Install

### Homebrew (tap)

```bash
brew tap taf2/tap
brew install mdvi
```

### From source

```bash
cargo install --path .
```

### Run without install

```bash
cargo run -- README.md
```

## Usage

```bash
mdvi [OPTIONS] <PATH>
```

Examples:

```bash
mdvi docs/spec.md
mdvi --line 120 CHANGELOG.md
mdvi --image-protocol halfblocks README.md
```

## Navigation

- `j` / `Down`: scroll down one line
- `k` / `Up`: scroll up one line
- `Ctrl-d`: half-page down
- `Ctrl-u`: half-page up
- `PageDown`: full-page down
- `PageUp`: full-page up
- `Ctrl-f`: full-page down (Vim-style)
- `Ctrl-b`: full-page up (Vim-style)
- `g` / `Home`: jump to top
- `G` / `End`: jump to bottom
- `r`: reload file from disk
- `/`: start search
- `n`: next search match
- `N`: previous search match
- `?`: toggle help line
- `q`: quit

## Why Rust?

Rust is a strong fit for a serious CLI viewer:

- precise terminal control
- excellent performance for large files
- single static binary distribution
- mature ecosystem for TUI and markdown parsing

## Development

```bash
cargo test
cargo fmt
cargo clippy -- -D warnings
```

## License

This project is distributed under the same MIT license as the original project.

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
