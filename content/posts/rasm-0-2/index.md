+++
title = "rasm 0.2.0 Preview"
date = 2026-12-03
draft = false
tags = ["reversing", "rust", "tools"]
summary = "rasm 0.2.0 brings a redesigned Qt workspace, guarded switch jump-table recovery, and safer project saves for the Linux x86-64 ELF disassembler."
+++

rasm 0.2.0 is out. The first preview could open an x86-64 ELF and recover its functions. This release makes the common workflow easier. You can follow a reference in the listing, rename a function, and reopen the same project with the edits in place. [GitHub release](https://github.com/hed1ad/rasm/releases/tag/v0.2.0) · [The 0.1 write-up]({{< relref "/posts/rasm" >}})

![rasm 0.2.0 showing a sample binary in the redesigned Qt workspace](workspace.png)

## A workspace built around the listing

The old version spread functions, strings, and imports across several docks. Now they share one sidebar, with the listing in the center and the history panel available on demand. Addresses take only as much space as the mapped image needs. Scrolling forward reuses the rows already on screen and fetches the new ones at the bottom.

Edits run through a background queue. Reopening a project waits for earlier edits to reach SQLite before loading the journal again. The history panel reads a committed copy, so a slow write cannot hold up the panel through the store lock. Projects created with 0.1 use the same file format.

## Recovering switch targets

In 0.1, the analyzer could decode gaps inside a known function range, including code beyond an indirect jump. That filled in the listing when unwind metadata gave us the range, but it gave us no control-flow edges for the switch cases and left gaps in functions whose size was unknown.

Version 0.2 looks for a bounds check followed by a recognized x86-64 jump-table dispatch. It supports tables of absolute addresses and tables of signed offsets relative to the table. The recovered destinations become control-flow edges and cross-references, and recursive descent follows them. If a known branch bypasses the bounds check, the jump stays indirect. This release covers guarded patterns, with other dispatch forms still shown as indirect jumps.

## Analysis and release checks

Byte and function-definition edits start a new background analysis. Before publishing, the scheduler checks that its results still match the current analysis inputs. Analysis also has a work budget for function bodies, and wide-string scanning avoids re-reading the same long run at each offset.

All 15 strict golden tests passed. GitHub Actions built and tested the Rust workspace and Qt interface on Arch and Debian 13. In five local Release runs on `libc.so.6`, the maximum event-loop gap per run was 27–33 ms, and scrolling with redraw took at most 13 ms. Those numbers describe that offscreen benchmark on one machine. [Release-candidate CI](https://github.com/hed1ad/rasm/actions/runs/47154848185)

## Try it

The release is a preview for trusted x86-64 ELF files. It builds from source with Rust 1.89 or later, Qt 6.8 or later, CMake, and Ninja.

```bash
git clone --branch v0.2.0 https://github.com/hed1ad/rasm.git
cd rasm
cargo build --locked --release -p dasm-cli
cmake -S ui -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
target/release/dasm analyze /usr/bin/ls
build/dasm-gui /usr/bin/ls
```

[Source and release notes](https://github.com/hed1ad/rasm/releases/tag/v0.2.0)
