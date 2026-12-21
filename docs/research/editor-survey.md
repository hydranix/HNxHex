# Hex-editor competitive survey

Compiled 2026-12-20. 'Checked' = search-result summary on that date (not a full page fetch). Everything else is from prior knowledge, unverified. Matrix and steal list: `.hnx-work/parts/02-research.md`.

## HxD

- Version checked: 2.5.0.0 (2021-02-11), web-checked 2026-12-20
- Licence/price: Freeware
- Platforms: Windows
- Key features: Disk/RAM/file editing, memory-mapped huge files, data inspector, statistics, checksums, regex/hex/int/float search with wildcards, data folding, shredder, split/concat. Primary UI inspiration. Windows-only; no new release since 2021 per sources.
- Notable UX: see 2.2 in the plan draft.
- Source: https://mh-nexus.de/en/hxd/changelog.php

## 010 Editor

- Version checked: 17.0 announced (date per site: Oct 2026; release-notes page lags at 16.0.4, Mar 2026), web-checked 2026-12-20
- Licence/price: Commercial
- Platforms: Win/macOS/Linux
- Key features: Binary Templates (C-like), auto-apply by extension/magic, scripts, debugger for templates/scripts, tree-sitter syntax (v15), compare, histograms, drive/process editing, auto-recovery (17.0). Template archive has 80+ formats.
- Notable UX: see 2.2 in the plan draft.
- Source: https://www.sweetscape.com/010editor/release_notes.html

## ImHex

- Version checked: 1.38.1 (Dec 2025), web-checked 2026-12-20; date inconsistent
- Licence/price: GPLv2
- Platforms: Win/macOS/Linux
- Key features: Pattern Language, node-based data processor (loop node 1.36), visualizers, diffing, YARA, entropy, plugin API, virtual FS via patterns, themes, tutorials. Dear ImGui UI.
- Notable UX: see 2.2 in the plan draft.
- Source: https://github.com/WerWolv/ImHex/releases

## Hex Fiend

- Version checked: 2.18.1 (Mar-Apr 2025), web-checked 2026-12-20
- Licence/price: BSD
- Platforms: macOS
- Key features: Insert/delete/rearrange, low memory, binary diff with insertions, data inspector, Tcl templates (2.11 section selection, eof length), byte themes (2.18), embeddable framework.
- Notable UX: see 2.2 in the plan draft.
- Source: https://hexfiend.github.io/HexFiend/ReleaseNotes.html

## Okteta

- Version checked: 0.26.27 (May 2026), web-checked 2026-12-20
- Licence/price: GPL/LGPL
- Platforms: Linux/KDE/Win
- Key features: Structures tool (XML+JS), multiple views, column configuration. Qt6 port still pending as of Aug 2025 release.
- Notable UX: see 2.2 in the plan draft.
- Source: https://mail.kde.org/pipermail/kde-announce-apps/2026-May/005918.html

## WinHex / X-Ways

- Version checked: Version not confirmed (X-Ways Forensics 21.6 referenced 2025); prior knowledge
- Licence/price: Commercial
- Platforms: Windows
- Key features: Disk imaging/cloning, RAM editing, AES, checksums/hashes, search/replace, compare, templates, forensic workflow. Pricing sources conflicting; unverified.
- Notable UX: see 2.2 in the plan draft.
- Source: https://www.x-ways.net/winhex/

## REHex

- Version checked: 0.64.0 (~Apr 2026, date uncertain), web-checked 2026-12-20
- Licence/price: GPLv2
- Platforms: Win/Linux/macOS/BSD
- Key features: Comments/highlights, inline disassembly, bitmap preview, bit editor, non-byte-aligned edits (0.62), auto-reload (0.61), non-modal jump (0.63), Wayland docking (0.63.3), Intel HEX, Lua, templates. Files >1 TB.
- Notable UX: see 2.2 in the plan draft.
- Source: https://www.github.com/solemnwarning/rehex/releases

## wxHexEditor

- Version checked: 0.24 beta; no news since 2014-2015 in sources, web-checked 2026-12-20
- Licence/price: GPLv2
- Platforms: Linux/Win/macOS
- Key features: Disk/partition/sector editing, Linux process memory R/W, huge devices. Appears unmaintained.
- Notable UX: see 2.2 in the plan draft.
- Source: https://sourceforge.net/p/wxhexeditor/news

## Hexinator / Synalyze It!

- Version checked: Hexinator 1.12; Synalyze It! Pro 1.32 (third-party listings), web-checked 2026-12-20
- Licence/price: Paid (Pro ~ $99.99 Mac; Hexinator from ~$19.99 unverified)
- Platforms: Hexinator Win/Linux; Synalyze Mac
- Key features: Grammar-driven structure parsing, visual grammar editor, scripting, entropy/stats; grammar repo on GitHub (synalysis/Grammars).
- Notable UX: see 2.2 in the plan draft.
- Source: https://synalysis.net

## GHex

- Version checked: 50.1 (Debian listing, unconfirmed), web-checked 2026-12-20
- Licence/price: GPLv2
- Platforms: Linux (GTK4/libadwaita)
- Key features: Simple GNOME hex editor, GTK4 since 42.0, find/replace, bookmarks-lite. Baseline.
- Notable UX: see 2.2 in the plan draft.
- Source: https://github.com/GNOME/ghex

## Hex Workshop

- Version checked: Prior knowledge, unverified (Softpedia lists 6.8.x)
- Licence/price: Commercial
- Platforms: Windows
- Key features: Structure viewer, data visualizer, checksums, compare, import/export formats.
- Notable UX: see 2.2 in the plan draft.
- Source: https://www.hexworkshop.com

## Kaitai Struct + WebIDE

- Version checked: 0.11 (2025-09-07), web-checked 2026-12-20
- Licence/price: GPL compiler / MIT runtimes
- Platforms: Cross-platform
- Key features: YAML .ksy format description language, code generators, WebIDE with live tree and partial tree on error, circular imports. Devel IDE tracks 0.12-SNAPSHOT.
- Notable UX: see 2.2 in the plan draft.
- Source: https://kaitai.io/news/2025/09/07/kaitai-struct-v0.11-released.html

## binwalk

- Version checked: v3 (Rust rewrite; 3.1.0 crate), web-checked 2026-12-20
- Licence/price: MIT
- Platforms: Linux
- Key features: Signature scan, -e extraction, -M recursive, -E entropy plot.
- Notable UX: see 2.2 in the plan draft.
- Source: https://github.com/ReFirmLabs/binwalk

## Detect It Easy

- Version checked: 3.21 (Kali listing; unconfirmed), web-checked 2026-12-20
- Licence/price: MIT
- Platforms: Win/Linux/macOS
- Key features: Script-based signatures, entropy, hashes, strings, diec CLI.
- Notable UX: see 2.2 in the plan draft.
- Source: https://github.com/horsicq/detect-it-easy

## Unverified (prior knowledge only)

### Hiew

- Inline disassembler, PE/ELF navigation, keyboard-first TUI.
- Checked: from prior knowledge, unverified.

### Bless

- GTK# editor, abandoned; baseline.
- Checked: from prior knowledge, unverified.

### Frhed

- Windows, GPL, simple; baseline.
- Checked: from prior knowledge, unverified.

### HexEdit (Expert Software)

- Windows MFC editor, templates, compare.
- Checked: from prior knowledge, unverified.

### Hexplorer

- Windows, structure-aware, abandoned.
- Checked: from prior knowledge, unverified.

### UltraEdit hex mode

- Commercial text editor with hex mode; pitfalls: limited inspector.
- Checked: from prior knowledge, unverified.

### Veles

- Visualizations (digram, trigram), abandoned (Codilime).
- Checked: from prior knowledge, unverified.

### binvis.io

- Web Hilbert-curve / entropy visualization.
- Checked: from prior knowledge, unverified.

### Cantor Dust

- Visual binary analysis, Hilbert layout.
- Checked: from prior knowledge, unverified.

### hexyl

- Rust CLI hex viewer, byte-class colours.
- Checked: from prior knowledge, unverified.

### xxd

- Vim helper dump/reverse.
- Checked: from prior knowledge, unverified.

### hexedit

- ncurses editor.
- Checked: from prior knowledge, unverified.

### radare2 / Cutter

- Visual mode, hex+disasm, graph.
- Checked: from prior knowledge, unverified.

### file/libmagic

- Magic database format.
- Checked: from prior knowledge, unverified.

### TrID

- Signature-based identification by extension probabilities.
- Checked: from prior knowledge, unverified.

### Active@ Disk Editor

- Disk templates, partition views.
- Checked: from prior knowledge, unverified.

### DMDE

- Disk editor, FS recovery.
- Checked: from prior knowledge, unverified.

### iBored

- macOS disk editor with templates.
- Checked: from prior knowledge, unverified.

