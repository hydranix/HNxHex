# HNxHex — Project Plan

**A native Wayland hex editor for Linux: HxD-fast, analysis-aware, extensible by AI agents.**

| | |
|---|---|
| Repository | `github.com/hydranix/HNxHex` (branch `master`) |
| Plan date | 2026-12-20 (facts verified against Arch Linux repositories and upstream pages on this date; see `docs/research/`) |
| Status | Approved-for-implementation draft; application code starts with milestone M0 |
| Target | Arch Linux first (KDE Plasma 6 / KWin primary, GNOME/Mutter, Sway, Hyprland), Wayland-native |
| Stack | C++23 · Qt 6 Widgets (≥ 6.8, reference 6.12 LTS) · KDDockWidgets 2.5 · CMake + Ninja · YAML formats + Lua 5.4 |
| Licence (proposed) | GPL-3.0-or-later (code), CC0-1.0 (in-repo format definitions) |

**How to read this plan.**

- §1–§3 explain *why*.
- §4–§9 specify *what* and *how*.
- §10 is the executable task list for AI coding agents. Every task names its files, dependencies, checks and requirement IDs.
- §11 defines how work lands in the repository.
- §13 maps every requirement to tasks.

Names, paths and interfaces in §4 and §6 are binding for implementers. A task that needs a different name must change the plan first.

Supporting research notes:

- `docs/research/editor-survey.md`: per-editor survey with sources.
- `docs/research/tech-landscape.md`: verified versions, licences and platform facts.

## Contents

1. [Vision and principles](#1-vision-and-principles)
2. [Research summary](#2-research-summary)
3. [Technology decisions](#3-technology-decisions)
4. [Architecture](#4-architecture)
5. [UI specification](#5-ui-specification)
6. [Format and extension system](#6-format-and-extension-system)
7. [Performance plan](#7-performance-plan)
8. [Security](#8-security)
9. [Testing strategy](#9-testing-strategy)
10. [Milestones](#10-milestones)
11. [Repository conventions](#11-repository-conventions)
12. [Risks, mitigations and open questions](#12-risks-mitigations-and-open-questions)
13. [Traceability](#13-traceability)

## 1. Vision and principles

**HNxHex is a native Wayland hex editor for Linux. It is fast and familiar like HxD, and it understands the data it shows.** It opens anything from a 10-byte file to a 4 TB disk or a live process instantly. It edits with HxD's ergonomics. It explains bytes through declarative format definitions that an AI agent can write, test and hot-reload in minutes. It answers the analyst's first question, "what is this blob?", with ranked, evidence-backed verdicts.

**Who it is for:**

- Reverse engineers and firmware analysts who live in a hex view.
- Forensics and data-recovery users working on disks and images.
- Developers debugging file formats and protocols.
- People who use AI agents to extend their tools.

### Principles

1. **Instant at any size.** Open, scroll, search and edit never wait on file size. Nothing ever reads a whole file into memory. Every long operation runs in the background and can be cancelled (§7 budgets are release gates, not aspirations).
2. **HxD-familiar, not HxD-cloned.**
   - Classic layout: menu bar, toolbar with the bytes-per-row combo, tabs, dockable panels, status bar.
   - HxD default shortcuts and dense, honest typography.
   - Modern additions are opt-in and never in the way: minimap, command palette, structure colouring.
3. **Native Linux citizen.**
   - Wayland first, with fractional scaling, IME, portals, xdg-activation and system theme.
   - Never root: privileged access goes through polkit and file-descriptor passing.
   - Read-only by default for devices and memory.
4. **Analysis-aware.** The structure view, classifier, entropy, strings, disassembly and diff are first-class panels that share one cursor and one selection with the hex view.
5. **Extensible by AI agents.**
   - One YAML file per format, close to Kaitai.
   - JSON Schema, a headless CLI with golden tests, and errors that name the field path and offset.
   - Hot reload, so a human sees an agent's work live.
   - Lua only where declarative is not enough.
6. **Safe with hostile input.** Every parser is fuzzed, scripts are sandboxed with hard budgets, image decoding runs out of process, and the helper's attack surface is "validate, authorize, open".
7. **Library first.** A UI-independent C++ core with a thin Qt layer, so the CLI, tests, benchmarks and future front-ends reuse everything.

### Non-goals (1.0)

- **No Windows or macOS builds.** The core stays portable, but platform work is Linux-only.
- **No X11-specific features.** XWayland may work but is not tested or optimised.
- **No full file-system browser or undelete tool.** Filesystem support means structure views (superblocks, inodes, MFT records). File extraction and recovery are left to dedicated tools.
- **No debugger.** Process memory is read/patched as a byte source. Breakpoints, stepping and register views are out of scope.
- **No running of 010 Editor Binary Templates or ImHex patterns.** Kaitai `.ksy` is imported. 010 and ImHex get porting guides only (§6.12).
- **No collaborative/cloud features and no telemetry.**
- **No built-in AI chat.** AI-friendliness means machine-checkable formats, schema, CLI and docs, not an embedded assistant.
- **No node-graph data processor or native plugin ABI in 1.0** (R9.7: spike only, §10 M9).
- **No editing of virtual-disk container contents in place.** Edits to qcow2/VHDX/VMDK virtual disks are saved as raw images in 1.0.

## 2. Research summary

Method: current feature sets were web-checked on 2026-12-20 via search-result summaries (not full page fetches) for HxD, 010 Editor, ImHex, Hex Fiend, Okteta, REHex, wxHexEditor, Hexinator/Synalyze It!, Kaitai Struct, binwalk, Detect It Easy, WinHex and GHex. Everything else (Hiew, Hex Workshop, Bless, Frhed, HexEdit, Hexplorer, UltraEdit, Veles, binvis.io, Cantor Dust, hexyl, xxd, hexedit, radare2/Cutter, libmagic, TrID, Active@ Disk Editor, DMDE, iBored) and most individual matrix cells are **from prior knowledge, unverified**. Treat ◐ cells as approximate; detail and sources in `docs/research/editor-survey.md`.

### 2.1 Feature matrix

| Feature | HxD | 010 Editor | ImHex | Hex Fiend | Okteta | WinHex | REHex | wxHexEditor | Hexinator/Synalyze It! | GHex | Hex Workshop | HNxHex (target) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Huge-file open (no full load) | ✅ | ✅ | ✅ | ✅ | ◐ | ✅ | ✅ | ✅ | ✅ | ◐ | ✅ | ✅ M1 |
| Insert/delete (piece table) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ◐ | ✅ | ✅ | ✅ | ✅ M1 |
| Unlimited undo/redo | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ◐ | ✅ | ✅ | ✅ | ✅ M1 |
| Data inspector | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ M1 |
| Structure template language | ❌ | C-like BT | Pattern Lang | Tcl templates | XML+JS defs | ◐ templates | ◐ Lua/templates | ❌ | Grammar (XML) | ❌ | Struct defs (BFD) | YAML + Lua M3 |
| Template auto-apply by magic/ext | ❌ | ✅ | ✅ | ◐ | ❌ | ❌ | ◐ | ❌ | ✅ | ❌ | ❌ | ✅ M3 |
| Scripting language | ❌ | C-like | ◐ | ❌ | JS (structs) | ◐ | Lua | ❌ | Lua/Python | ❌ | ❌ | Lua 5.4 M3 |
| Kaitai .ksy support | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ import M3 |
| Disk/raw device editing | ✅ | ✅ | ◐ | ◐ | ◐ | ✅ | ◐ | ✅ | ◐ | ❌ | ✅ | ✅ M5 |
| Partition/FS templates | ❌ | ◐ | ◐ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ M5 |
| Process memory editing | ✅ | ✅ | ◐ | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ M6 |
| RAM/kcore/devmem (Linux) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ◐ | ❌ | ❌ | ❌ | ✅ M6 |
| Checksum/hash suite | ✅ | ✅ | ✅ | ◐ | ✅ | ✅ | ◐ | ◐ | ◐ | ❌ | ✅ | ✅ M4 |
| Compare/diff incl. insertions | ◐ | ✅ | ✅ | ✅ | ◐ | ✅ | ◐ | ❌ | ◐ | ❌ | ✅ | ✅ M7 |
| Entropy view | ❌ | ◐ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ M4 |
| Byte histogram/statistics | ✅ | ✅ | ✅ | ❌ | ✅ | ◐ | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ M4 |
| Digram/Hilbert visualisation | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ M7 |
| Bitmap/image view | ❌ | ◐ | ✅ | ❌ | ❌ | ◐ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ M7 |
| Disassembly view | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ M4 |
| YARA | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ M7 |
| Strings extraction | ❌ | ◐ | ✅ | ❌ | ✅ | ◐ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ M4 |
| Bookmarks | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ M2 |
| Range annotations/comments | ❌ | ◐ | ✅ | ❌ | ❌ | ❌ | ✅ | ◐ | ✅ | ❌ | ❌ | ✅ M2 |
| Multiple selection / block selection | ✅ | ✅ | ◐ | ❌ | ✅ | ✅ | ◐ | ◐ | ❌ | ❌ | ✅ | ✅ M2 |
| Copy-as code formats | ✅ | ✅ | ✅ | ◐ | ✅ | ◐ | ◐ | ❌ | ❌ | ❌ | ✅ | ✅ M1/M2 |
| Import/export Intel HEX / S-rec | ✅ | ✅ | ✅ | ❌ | ✅ | ◐ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ M2 |
| Encodings breadth (EBCDIC, UTF…) | ✅ | ✅ | ✅ | ◐ | ✅ | ✅ | ◐ | ◐ | ✅ | ◐ | ✅ | ✅ M1/M2 |
| Byte-class colouring | ❌ | ❌ | ✅ | ◐ | ◐ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ M2 |
| Modified-byte highlight | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ◐ | ✅ | ✅ | ✅ M1 |
| Minimap/overview scrollbar | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ M2 |
| Command palette | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ M2 |
| Rebindable shortcuts | ◐ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ◐ | ✅ M2 |
| Themes / dark mode | ◐ | ✅ | ✅ | ◐ | ✅ | ◐ | ✅ | ◐ | ◐ | ✅ | ◐ | ✅ M1/M9 |
| Native Wayland / Linux | ❌ | ◐ Qt/XWayland | ◐ | ❌ | ◐ | ❌ | ◐ | ◐ | ◐ | ✅ | ❌ | ✅ M0 |
| Plugin API | ❌ | ❌ | ✅ | ❌ | ◐ | ❌ | ◐ | ❌ | ❌ | ❌ | ❌ | ✅ M8 |
| Node-graph data processor | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ◐ M4 transforms |
| CLI/headless parsing | ❌ | ◐ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ M3 |
| Carving / whole-file scan | ❌ | ❌ | ◐ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ M4 |
| External-change detection | ✅ | ✅ | ✅ | ◐ | ◐ | ✅ | ✅ | ◐ | ◐ | ◐ | ✅ | ✅ M2 |
| Licence / price | Freeware | ~$50-130 (unverified) | GPLv2 | BSD | GPL/LGPL | Paid | GPLv2 | GPLv2 | Paid | GPLv2 | Paid | FOSS TBD |

Legend: ✅ yes · ◐ partial/limited · ❌ no. Values from prior knowledge unless stated in the survey note.

### 2.2 UI design takeaways

- **HxD** — Gets right: dense, calm three-pane layout (offsets | hex | text), data inspector docked left, minimal chrome, bytes-per-row combobox in toolbar. Gets wrong: Windows-only, dated MDI-ish feel, few modern navigation aids.
  - Adopts: layout, toolbar bytes-per-row combobox (default 16), modified-byte highlight, status-bar offset/selection/length. Rejects: modal-heavy dialogs for search/checksum, because panels keep context visible.
- **010 Editor** — Gets right: template result tree synced with hex colouring, variable panel, histogram panel. Gets wrong: dense tabbed panel stack and busy toolbar, paid.
  - Adopts: structure tree ↔ coloured bytes linking. Rejects: C-like template language as the primary format path (YAML declarative first, Lua as escape hatch).
- **ImHex** — Gets right: dockable everything, pattern highlight colours, command palette, minimap, visualizer popups, onboarding tutorials. Gets wrong: Dear ImGui look is non-native, no accessibility/IME, high idle GPU use, cluttered default layout.
  - Adopts: palette, minimap, visualizers, tutorials. Rejects: ImGui rendering — Qt Widgets gives native look, a11y, Wayland IME.
- **Hex Fiend** — Gets right: minimal UI, fast scroll, binary diff view, byte themes, inline template result. Gets wrong: macOS only, few power tools.
  - Adopts: restraint (no panels open by default beyond inspector), diff presentation. Rejects: Tcl templates, because YAML/Lua cover it.
- **Okteta** — Gets right: KDE integration, multiple views per document, value/char column config, structures tool tree, dockable tools. Gets wrong: Qt5 still (Qt6 port pending as of 2025), structure editing is clunky.
  - Adopts: per-document multiple views, column config, tool docks. Rejects: XML structure definitions, because YAML is terser.
- **WinHex / X-Ways** — Gets right: sector navigation, template/FS views, disk-forensics workflow. Gets wrong: dated Win32 UI, cluttered toolbars, opaque licence tiers.
  - Adopts: sector/cluster navigation and partition-aware go-to. Rejects: toolbar sprawl.
- **REHex** — Gets right: inline comments/highlights on ranges, inline disassembly, bit-level editing, non-modal jump-to-offset, panel docking under Wayland. Gets wrong: wxWidgets rendering quirks, sparse format library.
  - Adopts: range annotations in-view, non-modal go-to, bit editor. Rejects: wx toolkit.
- **wxHexEditor** — Gets right: Linux disk and process memory editing, tag panel. Gets wrong: unmaintained since mid-2010s per release trail, fragile with devices, no undo parity.
  - Adopts: Linux device/process workflow. Rejects: in-place device writes without piece-table staging and confirm.
- **Hexinator / Synalyze It!** — Gets right: colourful grammar-driven structure view, visual grammar editor, byte-colour by field. Gets wrong: paid, grammar editor modal.
  - Adopts: field-coloured bytes and click-to-grammar. Rejects: closed grammar format.
- **Hiew** — Gets right: keyboard-first, instant mode switch hex/disasm, fast. Gets wrong: DOS-style UI, steep learning curve.
  - Adopts: F-key style mode toggles as optional bindings. Rejects: modal text-UI paradigm.
- **Hex Workshop** — Gets right: structure viewer, compare, checksum suite, data visualizer. Gets wrong: Windows-only, dated toolbars.
  - Adopts: checksum catalogue breadth. Rejects: toolbar density.
- **GHex / Bless / Frhed / HexEdit / Hexplorer / UltraEdit** — Baseline: simple, readable, few features; pitfalls are no huge-file support, limited undo, no inspector, no regex search.
  - Adopts: GNOME-style simplicity as the default first-launch state. Rejects: feature poverty and slow open on big files.
- **Veles / binvis.io / Cantor Dust** — Gets right: digram/trigram and Hilbert-curve visualisation to see structure at a glance; Veles also ties visual to hex. Gets wrong: Veles is abandoned, binvis is web-only.
  - Adopts: Hilbert/digram dock synced with selection (M7). Rejects: stand-alone windows.
- **hexyl / xxd / hexedit** — Gets right: byte-class colouring (NUL, printable, whitespace, control, high-bit), terminal-friendly. Gets wrong: no editing in hexyl/xxd, no undo in hexedit.
  - Adopts: byte-class colour scheme as default palette; CLI parity via hnxhex-fmt.
- **radare2 / Cutter** — Gets right: visual hex+disasm pivoting, graph views. Gets wrong: steep command language, GUI heavy.
  - Adopts: hex↔disassembly sync. Rejects: command-line-first workflow.
- **Kaitai WebIDE** — Gets right: .ksy editor + live object tree + hex pane with hover mapping, partial tree on parse errors. Gets wrong: web-only, no editing of the file.
  - Adopts: live error-tolerant tree and bidirectional hover. Rejects: separate IDE; embed in editor.
- **binwalk / DIE / libmagic / TrID** — Gets right: signature scan lists, entropy plot, carving, recursive extraction. Gets wrong: CLI only (binwalk, TrID) or Windows heavy.
  - Adopts: scan results panel with click-to-jump and carve-to-file.
- **Active@ Disk Editor / DMDE / iBored** — Gets right: partition/FS template views, sector maps, undelete previews. Gets wrong: dated UI.
  - Adopts: filesystem tree beside hex. Rejects: opaque recovery heuristics.

### 2.3 Steal list

| # | Feature | Source (credit) | HNxHex milestone | Notes |
|---|---|---|---|---|
| 1 | Three-pane offset/hex/text layout | HxD | M1 | Default look |
| 2 | Bytes-per-row combobox in toolbar | HxD | M1 | Default 16 |
| 3 | Data inspector panel | HxD / Hex Fiend | M1 | Endianness toggle |
| 4 | Modified-byte highlight | HxD | M1 | Per-piece tracking |
| 5 | Memory-mapped huge file open | HxD / Hex Fiend | M1 | mmap + piece tree |
| 6 | Piece-tree insert/delete + undo | Hex Fiend | M1 | Core design |
| 7 | Tabs per document | HxD | M1 |  |
| 8 | Go-to by expression | 010 Editor / ImHex | M1 | offset+0x10, $ symbols |
| 9 | Basic find (hex/text) | HxD | M1 |  |
| 10 | Copy as hex/C array/etc basics | HxD / ImHex | M1 |  |
| 11 | Status bar offset/selection/length | HxD | M1 |  |
| 12 | Native Wayland, Qt6 | GHex / REHex | M0 | Docking works on Wayland |
| 13 | Block/column selection | HxD / 010 | M2 | Multi-range |
| 14 | Byte ops (fill, XOR, NOT, shift) | HxD / Hex Workshop | M2 |  |
| 15 | Full copy-as code formats | ImHex / 010 | M2 | C, Python, Rust, Base64… |
| 16 | Intel HEX / S-record import-export | HxD / REHex | M2 |  |
| 17 | Regex/wildcard find-all + replace | HxD / 010 | M2 | Results panel |
| 18 | Bookmarks | HxD / 010 | M2 |  |
| 19 | Range annotations and comments | REHex | M2 | Sidecar project file |
| 20 | Sidecar project file | REHex / Hexinator | M2 | Non-destructive |
| 21 | Navigation history back/forward | Okteta / ImHex | M2 |  |
| 22 | Command palette | ImHex | M2 | Ctrl+Shift+P |
| 23 | Rebindable shortcuts | 010 / Okteta | M2 |  |
| 24 | External-change detection + reload | REHex | M2 | inotify |
| 25 | Edit-history panel | 010 Editor | M2 | Undo tree view |
| 26 | Minimap scrollbar | ImHex | M2 |  |
| 27 | Byte-class colouring | hexyl / REHex | M2 | NUL/print/ws/ctrl/high |
| 28 | Multi-byte encodings | Okteta / Hex Workshop | M2 | UTF-16/32, CJK, EBCDIC |
| 29 | Multiple views per document | Okteta | M2 | Split views |
| 30 | Value/char column config | Okteta | M2 |  |
| 31 | GPU/accelerated renderer | ImHex | M2 | Qt RHI option |
| 32 | Non-modal go-to dialog | REHex | M2 | Popover |
| 33 | Declarative YAML formats | Kaitai (idea) | M3 |  |
| 34 | Structure tree synced with bytes | 010 / Hexinator | M3 | Click to jump |
| 35 | Structure colouring of bytes | ImHex / Hexinator | M3 |  |
| 36 | Template auto-apply by magic | 010 / ImHex | M3 |  |
| 37 | Lua sandbox scripting | REHex / Hexinator | M3 | Lua 5.4 |
| 38 | Kaitai .ksy import | Kaitai Struct | M3 | 0.11 spec |
| 39 | Error-tolerant partial tree | Kaitai WebIDE | M3 | Show up to error |
| 40 | Hot reload of format files | Kaitai WebIDE | M3 |  |
| 41 | hnxhex-fmt CLI | ImHex CLI / kaitai-struct-compiler | M3 | JSON out |
| 42 | JSON Schema for YAML formats | Kaitai (ksy schema) | M3 | Editor validation |
| 43 | Checksum/hash suite | HxD / Hex Workshop | M4 | CRC variants too |
| 44 | Strings extraction | ImHex / Okteta | M4 |  |
| 45 | Entropy plot | ImHex / binwalk | M4 | Block-size slider |
| 46 | Byte histogram | HxD / 010 | M4 |  |
| 47 | Inline disassembly | REHex / ImHex | M4 | Capstone |
| 48 | Data classifier engine | binwalk / DIE / libmagic | M4 | Magic+entropy+trial decode |
| 49 | Whole-file signature scan | binwalk | M4 | Results table |
| 50 | Carving to file | binwalk / foremost | M4 |  |
| 51 | Recursive extraction | binwalk | M4 | Optional |
| 52 | Compress/crypto transforms | ImHex data processor | M4 | Not full node graph |
| 53 | Block devices with polkit helper | wxHexEditor / WinHex | M5 | fd passing |
| 54 | Partition map view | WinHex / DMDE | M5 | MBR/GPT |
| 55 | Filesystem structure views | Active@ / DMDE | M5 |  |
| 56 | Sector/cluster navigation | WinHex | M5 |  |
| 57 | Disk image containers (qcow2…E01) | Active@ / X-Ways | M5 |  |
| 58 | Process memory editing | HxD / wxHexEditor | M6 | ptrace/process_vm |
| 59 | Maps panel | ImHex / Cheat Engine idea | M6 | /proc/pid/maps |
| 60 | Memory snapshots | WinHex | M6 |  |
| 61 | kcore / devmem access | wxHexEditor | M6 | Read-only default |
| 62 | Binary diff with insertions | Hex Fiend / 010 | M7 |  |
| 63 | Digram/trigram view | Veles / binvis.io | M7 |  |
| 64 | Hilbert curve view | Cantor Dust / binvis.io | M7 |  |
| 65 | Bitmap/image view | REHex / ImHex | M7 |  |
| 66 | YARA scanning | ImHex | M7 |  |
| 67 | Custom views via API | ImHex plugins | M8 | View API |
| 68 | Detectors plugin | DIE signatures | M8 |  |
| 69 | Themes / dark mode | ImHex / Okteta | M9 |  |
| 70 | Accessibility | Qt a11y | M9 | Where ImHex lacks |
| 71 | First-run tutorial / onboarding | ImHex | M9 |  |
| 72 | Compositor test matrix | REHex Wayland fixes | M9 |  |
| 73 | Performance pass | Hex Fiend | M9 |  |
| 74 | Byte themes | Hex Fiend | M9 |  |
| 75 | Bit editor / sub-byte values | REHex | M2 | Non-byte-aligned edits |
| 76 | File splitting/concatenation | HxD | M2 |  |
| 77 | Secure wipe / shredder | HxD | M2 | Optional, confirm dialog |
| 78 | Compare two sources side by side | HxD / WinHex | M7 |  |
| 79 | Template library registry | 010 Template Archive | M8 | Community formats |
| 80 | Fuzz campaign for parsers | — | M10 |  |

## 3. Technology decisions

Versions are taken from `docs/research/tech-landscape.md`, verified on 2026-12-20 against the Arch repositories and upstream pages. Scores run from 1 (poor) to 5 (best). Weights reflect what this project needs most:

- Wayland quality and docking decide whether the UI requirements in §3.1/§3.2 can be met at all.
- LLM familiarity matters because most code will be written by AI agents working from §10 task briefs.

### 3.1 Language and UI toolkit

| Criterion (weight) | **C++23 + Qt 6 Widgets + KDDockWidgets** | C++23 + Qt Quick | Rust + GTK4/libadwaita (gtk-rs) | Rust + Slint | Rust + iced | Rust + egui/eframe | C++ + Dear ImGui (ImHex approach) |
|---|---|---|---|---|---|---|---|
| Wayland quality (×3): fractional scale, text-input-v3, xdg-activation, toplevel drag, SSD/CSD | **5** — qtwayland implements `wp_fractional_scale_v1` (6.5+), `xdg-toplevel-drag` and `xdg-dialog` (6.8), `text-input-v3`, `cursor-shape-v1`; SSD on KWin and CSD on Mutter automatically | 5 — same platform plugin | 5 — GTK is the reference Wayland client | 4 — winit; IME and fractional scale improving | 4 — winit; same caveats | 3 — winit; IME/preedit gaps and per-monitor scale quirks | 2 — GLFW/SDL backends; multi-viewport needs global window positions, which Wayland forbids; IME weak |
| Native look on KDE and GNOME (×2) | **4** — native Breeze on KDE; Fusion/Adwaita-like style + system colour scheme on GNOME | 3 — Qt Quick Controls desktop styles less complete | 4 — perfect on GNOME, foreign on KDE | 2 | 1 | 1 | 1 |
| Docking: dock, tab, float, re-dock on Wayland (×2) | **5** — KDDockWidgets 2.5: drag-to-undock/re-dock via toplevel drag, tabbed groups, nested splits, layout save (JSON) | 2 — KDDW QtQuick frontend less mature | 2 — no docking in GTK4; libpanel is GNOME-Builder-specific | 1 | 2 — `pane_grid`, no floating | 3 — `egui_dock`, floating only inside the window | 2 — docking branch works inside one window; floating viewports broken on Wayland |
| Rendering speed of a custom hex view (×2) | **5** — QPainter raster with glyph pixmap cache (M1), `QRhiWidget` GPU instancing (M2) | 5 — scene graph | 4 — GtkSnapshot/GSK; Pango shaping must be cached manually | 4 | 4 | 4 — immediate mode re-layouts every frame | 5 |
| Accessibility (AT-SPI) (×2) | **4** — `QAccessibleInterface` for the custom view; all stock widgets accessible | 3 | 4 — GTK4 AT-SPI | 3 — AccessKit | 1 | 2 — AccessKit partial | 1 — none |
| Build complexity (×1) | **4** — CMake + system Qt/KDDW from Arch `extra` | 4 | 3 — cargo + gtk-rs version churn + system GTK | 4 | 4 | 5 | 4 |
| Contributor and LLM familiarity (×2) | **5** — Qt Widgets is the most documented desktop C++ toolkit; huge LLM training corpus | 4 | 3 — gtk-rs APIs change between 0.x releases; LLMs mix versions | 2 | 3 | 4 | 4 |
| Licensing (×1) | **4** — Qt LGPL-3.0/GPL-3.0; KDDW GPL-2.0-only OR GPL-3.0-only, so binaries are distributed under GPL-3.0 (compatible with our GPL-3.0-or-later sources) | 4 | 5 — LGPL/MIT | 3 — GPL-3.0 / royalty-free / commercial | 5 — MIT | 5 — MIT/Apache | 5 — MIT |
| **Weighted total (max 75)** | **69** | 57 | 57 | 43 | 43 | 47 | 41 |

**Decision D1: C++23 + Qt 6 Widgets.**

- **Qt versions.** Minimum Qt 6.8 LTS, the first version with `xdg-toplevel-drag`, which tab and dock detach need. The reference and CI version is Qt 6.12 LTS (Arch ships 6.12.1).
- **Docking.** KDDockWidgets ≥ 2.5 (Arch `kddockwidgets` 2.5.1).
- **Hex view.** A custom `QWidget`. The GPU path uses `QRhiWidget` (Qt ≥ 6.7).
- **Why not Qt Quick.** It would give the same Wayland quality, but the desktop widget set (menus, dialogs, tables, tree views, settings forms) is weaker and docking is immature.
- **Why not Rust + GTK4.** It is the strongest alternative, but there is no docking story and the result looks foreign on KDE, the primary target desktop.
- **Why not Dear ImGui.** ImHex shows the cost: floating windows and IME on Wayland, no accessibility and a non-native look. These are exactly the weaknesses HNxHex wants to fix.

**Language level.** C++23 (`-std=c++23`) on GCC ≥ 14 and Clang ≥ 18 (Arch currently ships GCC 16.2 and Clang 23.1).

| Used | Not used |
|---|---|
| `std::expected` (all errors), `std::span`, `std::jthread` + `std::stop_token`, `std::print` | C++ modules (tooling still uneven) |
| `std::bit_cast`, `std::byteswap`, ranges, concepts, `consteval` tables | `std::flat_map` (missing in GCC 14's libstdc++) |
| | Coroutines in public APIs (debuggability) |

Exceptions stay enabled in the libraries (yaml-cpp throws) but never cross public APIs, which return `Result<T>`. The helper builds with `-fno-exceptions` (§11.2).

### 3.2 Docking library

| Criterion | **KDDockWidgets 2.5** | Qt Advanced Docking System (Qt-ADS) | Stock `QDockWidget` |
|---|---|---|---|
| Wayland undock/re-dock by drag | **Yes**: documented Wayland mode, tested on KWin/weston; uses toplevel drag | Claimed by third parties, unverified; relies on X11-style positioning in places | Floats, but re-docking by drag is unreliable because it needs global coordinates |
| Tabbed groups, nested splits, auto-hide sidebars | Yes / yes / yes (side bars) | Yes / yes / yes | Tabs only via `tabifyDockWidget`; no nesting control |
| Layout save/restore | `LayoutSaver` → JSON; per-window restore (2.5) | XML state | `saveState()` binary blob |
| Packaging on Arch | `extra/kddockwidgets` 2.5.1 | AUR only (Qt5 package seen; Qt6 unverified) | In Qt |
| Licence | GPL-2.0-only OR GPL-3.0-only (+ commercial) | LGPL-2.1-or-later | LGPL-3.0/GPL |
| Maintenance | KDAB, active | Active, single maintainer | Qt |

**Decision: KDDockWidgets.** Floating-window positions are not restored on Wayland; the protocol forbids it. Panels reopen docked or at the compositor-chosen position, and the UI never asks for or stores global coordinates (R1.7).

### 3.3 Format definition syntax

| Criterion | **YAML (strict subset)** | TOML | Custom DSL (C-like, as in 010/ImHex) | JSON |
|---|---|---|---|---|
| Fit for deep nesting (types → seq → switch → cases) | **Good** (indentation) | Poor: tables-of-arrays-of-tables become unreadable past two levels | Excellent | Good but noisy |
| Comments | Yes | Yes | Yes | No |
| LLM familiarity with *this kind* of file | **Very high**: thousands of Kaitai `.ksy` files are YAML with near-identical structure | Low | Medium (010/ImHex corpora exist but each dialect differs) | Medium |
| Schema validation and editor support | JSON Schema via yaml-language-server (VS Code, Neovim, Kate) | Taplo schemas (less common) | Must write our own LSP | Native JSON Schema |
| Error positions | yaml-cpp marks (line/col) for every node | toml++ has positions | Own parser | nlohmann has byte offsets only |
| Kaitai import | **Near-mechanical** (same data model) | Re-serialisation | Full translator | Re-serialisation |
| Pitfalls | Norway problem, octal, anchors | Few | Grammar design, parser and tooling to maintain | Verbosity |

**Decision D3: YAML, restricted.**

- **Restrictions.** YAML 1.2 core schema, with anchors, aliases, tags, merge keys and duplicate keys rejected. This removes most YAML pitfalls; the rest are covered by AUTHORING.md's pitfall list.
- **Expressions.** They use HXE, which is Kaitai-like, so imported expressions translate directly.
- **Imperative logic** goes to Lua instead of growing a DSL. A custom DSL would be nicer to read but would cost a parser, an LSP and an unfamiliar syntax for LLM authors.

### 3.4 Scripting language (format escape hatch, detectors)

| Criterion | **Lua 5.4** | Luau | QuickJS-ng | Embedded CPython | Rhai | WebAssembly (wasmtime/WAMR) |
|---|---|---|---|---|---|---|
| Sandboxing | **Strong and simple**: per-state allocator cap (`lua_Alloc`), instruction hook (`lua_sethook`), remove libs selectively, text-only `load` | Strong (designed for Roblox sandboxing) | Good: memory limit + interrupt handler | Weak: no supported in-process sandbox | Good (operations limit) | Strongest (fuel, linear memory) |
| 64-bit integers and bit ops | **Native** (`~ & \| << >>`, `string.unpack("<I8")`) | No 64-bit ints (doubles + `bit32`) | Doubles; BigInt is awkward for byte maths | Yes | Yes (i64) | Yes |
| Speed for parse helpers | Good (interpreter, ~10–50 M simple ops/s) | Very good | Good | Good (but heavy startup) | Slow (tree-walking) | Excellent |
| Embedding cost | **~250 KB C**, trivial C API; Arch `lua54`, or vendored 5.4.9 | C++ library, extra build | ~1 MB C | Huge; packaging pain | Requires Rust | Runtime + a toolchain for authors |
| How well LLMs write it | **High** (game mods, Neovim, Redis scripts) | Medium (Roblox dialect) | Very high (JS) | Very high | Low | Low (needs a source language + build step) |
| Licence | MIT | MIT | MIT | PSF | MIT/Apache | Apache-2.0 |

**Decision: Lua 5.4.**

- It is the only option that is at once tiny, strongly sandboxable, native-64-bit and familiar to LLMs.
- Arch's default `lua` is now 5.5.1. HNxHex pins 5.4 (`lua54` or vendored 5.4.9) and keeps scripts 5.5-compatible: no reliance on `setfenv`-style tricks or on the 5.4-only behaviour of global declarations. A switch to 5.5 can then be a build flag.
- QuickJS-ng is the documented fallback if authors struggle with Lua in practice (open question §12).

### 3.5 Build system, dependencies, compilers

| Option | Pros | Cons | Decision |
|---|---|---|---|
| **CMake ≥ 3.28 + Ninja + presets** | Qt 6 and KDDW ship CMake packages; `qt_add_shaders`; IDE support; LLM familiarity | Verbose | **Chosen** (D4) |
| Meson | Clean, fast | Qt 6 module less complete (shaders, resources); KDDW consumers mostly CMake | Rejected |
| Bazel | Hermetic | Foreign to the Qt/KDE ecosystem; high cost for contributors | Rejected |

**Dependency policy.**

- System packages come first, discovered with `find_package`/`pkg_check_modules` in `cmake/HnxDeps.cmake`.
- Each dependency has a `FetchContent` fallback pinned by tag + SHA256 behind `HNX_VENDOR_<LIB>=ON`. Fallbacks are used in CI (vendored-build job), in AppImage builds and in Flatpak modules.
- vcpkg and Conan are rejected: Arch has every dependency, and AUR/Flatpak packaging prefers system or module builds.

**Dependency table** (minimum version → Arch version on 2026-12-20):

| Library | Purpose | Min | Arch | Licence |
|---|---|---|---|---|
| Qt 6 (Base, Widgets, Wayland, DBus, Concurrent, Test, ShaderTools) | UI | 6.8 | 6.12.1 | LGPL-3.0-only / GPL-3.0-only |
| KDDockWidgets | Docking | 2.5 | 2.5.1 | GPL-2.0-only OR GPL-3.0-only |
| yaml-cpp | Format loader | 0.8 | 0.9.0 | MIT |
| nlohmann/json | JSON | 3.11 | 3.12.0 | MIT |
| json-schema-validator (pboettch) | Schema validation | 2.3 | AUR / vendored | MIT |
| CLI11 | `hnxhex-fmt` argument parsing | 2.4 | 2.7.2 | BSD-3-Clause |
| Lua | Scripting | 5.4.6 | `lua54` 5.4.9 | MIT |
| PCRE2 | Regex search | 10.42 | 10.50 | BSD-3-Clause |
| ICU | Multi-byte codecs | 74 | 78.3 | Unicode-3.0 |
| OpenSSL (libcrypto) | Hashes, AES | 3.0 | 4.1.1 | Apache-2.0 |
| BLAKE3 (C) | Hash | 1.5 | `libblake3` 1.8.7 | CC0-1.0 / Apache-2.0 |
| xxHash | Hash | 0.8.2 | 0.8.4 | BSD-2-Clause |
| zlib-ng (compat) or zlib | Deflate | 2.1 / 1.3 | 2.3.3 | Zlib |
| zstd, lz4, xz (liblzma), bzip2, brotli | Codecs | 1.5 / 1.9 / 5.4.6 / 1.0.8 / 1.1 | 1.6.0 / 1.11.1 / 5.8.5 / 1.0.8 / 1.2.1 | BSD/GPLv2 dual · BSD-2 · 0BSD · bzip2-1.0.6 · MIT |
| Capstone | Disassembly | 5.0.x | 5.0.9 | BSD-3-Clause |
| libyara | YARA | 4.5 | 4.5.8 | BSD-3-Clause |
| libsystemd (sd-bus) | Helper only | 252 | 262.2 | LGPL-2.1-or-later |
| libewf | E01 (optional, `dlopen`) | 20140608 | 20140816 (old) | LGPL-3.0-or-later |
| Catch2 v3, RapidCheck, Google Benchmark | Tests | 3.5 / git pin / 1.8 | 3.16.1 / r1056 / 1.10.0 | BSL-1.0 · BSD-2 · Apache-2.0 |

**Compiler flags** (`cmake/HnxCompilerFlags.cmake`):

- Warnings: `-Wall -Wextra -Wpedantic -Wconversion -Wsign-conversion -Wshadow -Wnon-virtual-dtor -Wold-style-cast -Wcast-align -Wnull-dereference -Wdouble-promotion -Wformat=2 -Wimplicit-fallthrough`. `-Werror` in CI.
- Hardening: `-D_FORTIFY_SOURCE=3 -fstack-protector-strong -fstack-clash-protection -fcf-protection`.
- Clang only: `-Wthread-safety`.
- Linking: PIE plus `-Wl,-z,relro,-z,now`.

Sanitizer presets are `asan` (ASan+UBSan), `tsan` and `ubsan` (trap mode for fuzzing).

### 3.6 Project file, session and layout storage

| Option | Pros | Cons | Decision |
|---|---|---|---|
| **JSON sidecar `<file>.hnxproj`** (fallback `$XDG_DATA_HOME/hnxhex/projects/<sha256>.hnxproj`) | Human- and agent-readable, diffable, schema-validated (`schemas/hnxproj.schema.json`), travels with the file | Can be left behind when the file moves (mitigated by fingerprint lookup) | **Chosen** (D5) |
| SQLite project DB | Scales to millions of annotations | Opaque to agents and to diff; a second persistence engine | Rejected for 1.0; JSON + lazy loading is enough for ≤ 100 k annotations |
| Extended attributes on the target | Invisible, moves with the file | Lost on copy/archive and many filesystems; size limits | Rejected |

The sidecar schema is in §4.15. Sessions go to `$XDG_STATE_HOME/hnxhex/session.json`, dock layouts to `$XDG_CONFIG_HOME/hnxhex/layouts/<mode>.json` (KDDW `LayoutSaver`) and settings to `$XDG_CONFIG_HOME/hnxhex/hnxhex.conf` (QSettings INI). All are written atomically (temp file + `rename`).

### 3.7 Packaging

| Channel | Order | Contents | Limits and how they are handled |
|---|---|---|---|
| **AUR** `hnxhex` (release tarball) and `hnxhex-git` | 1st (M10, smoke-tested from M5) | App, CLI, formats, helper, D-Bus/polkit/systemd files | Full functionality. The helper is installed root-owned at `/usr/lib/hnxhex/hnxhex-helper`. |
| **Flatpak** `io.github.hydranix.HNxHex` (Flathub) | 2nd (M10) | App, CLI (`flatpak run --command=hnxhex-fmt`), formats | **Devices:** `--system-talk-name=org.freedesktop.UDisks2`, and `OpenDevice` returns an fd into the sandbox, so no `--device=all` is needed. **Process memory:** the sandbox's PID namespace hides host processes and Flatpak cannot install system services, so memory mode requires the **host-installed** helper package (`hnxhex-helper`, AUR or distro). With it, `--system-talk-name=io.github.hydranix.HNxHex.Helper1` gives access, and `ListProcesses`/`ReadMaps` run on the host. Without it, memory mode is disabled with an explanation and an install link. **Files:** the portal file chooser (document portal) is used; `--filesystem=home` is not requested by default. |
| **AppImage** | 3rd, best effort (M10) | App + CLI + bundled Qt | No privileged features: pkexec requires a root-owned installed helper path, so AppImage cannot ship one. The UI explains this. Wayland works via the bundled qtwayland plugin. |

### 3.8 Licence

**Decision D7.**

- The application and libraries are **GPL-3.0-or-later**, with SPDX headers in every source file and REUSE-compliant metadata (`REUSE.toml`).
- In-repo format and detector definitions are **CC0-1.0**, so other tools (Kaitai, ImHex, file/libmagic) can reuse them freely. Imported definitions keep their own SPDX licence in the file.

**Why GPL-3.0-or-later.** KDDockWidgets is GPL-only (2.0-only or 3.0-only), which forces a GPL licence on distributed binaries. Choosing GPL-3.0-or-later for our sources and distributing binaries under GPL-3.0 is the only combination that is compatible with every dependency:

| Dependency licence | Compatible with distributing HNxHex binaries under GPL-3.0? | Note |
|---|---|---|
| Qt LGPL-3.0-only / GPL-3.0-only | Yes | Dynamic linking to system Qt; Flatpak/AppImage ship Qt as shared libraries with source offer |
| KDDockWidgets GPL-2.0-only OR GPL-3.0-only | Yes (GPL-3.0 option) | This is why "or later" alone is not the effective licence of the binary: combined binaries are GPL-3.0 |
| Capstone, libyara, PCRE2 (BSD-3) · xxHash, lz4, RapidCheck (BSD-2) · Lua, yaml-cpp, nlohmann/json, json-schema-validator, brotli (MIT) | Yes | Attribution in `LICENSES/` and the About dialog |
| OpenSSL 3+/4 (Apache-2.0) | Yes with GPL-3.0 (not GPL-2.0) | Another reason not to choose GPL-2.0 |
| zstd (BSD-3 OR GPL-2.0), xz (0BSD), bzip2 (bzip2-1.0.6), zlib-ng (Zlib), ICU (Unicode-3.0), BLAKE3 (CC0/Apache-2.0) | Yes | — |
| libsystemd (LGPL-2.1-or-later), libewf (LGPL-3.0-or-later, `dlopen`) | Yes | — |
| Catch2 (BSL-1.0), Google Benchmark (Apache-2.0) | Yes (test-only) | Not shipped |
| Kaitai gallery files | Per file: bundle only GPL-3.0-compatible ones (CC0, MIT, Apache-2.0, BSD, Unlicense, Zlib, GPL-3.0+) | §6.12 |
| ImHex-Patterns (GPL-2.0) | **Not bundled** | §6.12 |
| Kaitai runtimes (MIT/Apache) and compiler (GPL-3.0+) | Not needed (static translation, own engine) | — |

### 3.9 Smaller decisions (one line each)

| Topic | Decision | Reason |
|---|---|---|
| YAML parser | yaml-cpp 0.8 | Node marks (line/col) for errors; rapidyaml is faster, but definition files are small |
| Regex | PCRE2 8-bit, non-UTF, JIT, partial matching | Byte-oriented chunked search; Vectorscan rejected (x86-centric fork, extra dependency for marginal gain over the SIMD literal engine) |
| YARA | libyara 4.5 (C API); YARA-X later behind `YaraScanner` | YARA-X has no Arch package and needs Rust to build its C API |
| Disassembler | Capstone 5.0.x behind `Disassembler` | 6.0 is still alpha with API breaks |
| Containers | Native qcow2/VHD/VHDX/VMDK/VDI readers; libewf optional via `dlopen` | libyal libraries are alpha and not packaged; specs are public; read-only scope is small |
| Hashes | OpenSSL EVP + own CRC engine (reveng catalogue) + BLAKE3/xxHash/Murmur3 | Hardware acceleration (SHA-NI, PCLMUL) without writing crypto |
| Headless UI tests | weston `--backend=headless` (pixman renderer) primary; sway headless + `grim` for screenshots | weston headless is the most widely used in CI; sway gives wlroots coverage |
| i18n | Qt Linguist (`tr()`), English source strings, `.ts` files from M9 | Standard Qt flow |
| Icons | Breeze icon theme names via `QIcon::fromTheme` with bundled fallback SVGs | Native on KDE, consistent elsewhere |

## 4. Architecture

### 4.1 Module diagram

```
                         ┌───────────────────────────────────────────────────────────────┐
                         │                    hnxhex  (Qt 6 Widgets app)                  │
                         │  src/ui/app · main · actions · hexview · docks · dialogs ·     │
                         │  theme · platform (portal, Wayland info) · helperclient        │
                         └──────┬───────────────┬──────────────┬──────────────┬──────────┘
                                │               │              │              │ QtDBus (system bus)
                                ▼               ▼              ▼              ▼
┌──────────────┐   ┌────────────────┐  ┌────────────────┐  ┌──────────────┐  ┌───────────────────────┐
│ hnxhex-fmt   │   │  hnxanalysis   │  │    hnxdisk     │  │  hnxmemory   │  │ org.freedesktop.UDisks2│
│ hnxhex-bench │──▶│ stats·classif. │  │ blockdev·      │  │ procmaps·    │  │  Block.OpenDevice → fd │
│ (CLI, no Qt) │   │ strings·disasm │  │ containers·    │  │ process src· │  ├───────────────────────┤
└──────┬───────┘   │ yara·diff·     │  │ partitions     │  │ system mem   │  │ hnxhex-helper (root,   │
       │           │ visual         │  └───────┬────────┘  └──────┬───────┘  │ sd-bus, polkit) → fd   │
       │           └───────┬────────┘          │                  │          └───────────────────────┘
       │                   ▼                   ▼                  ▼
       │           ┌──────────────────────────────────────────────────────┐
       └──────────▶│                 hnxformat (no Qt)                     │
                   │ schema loader · HXE ext · lazy engine · Lua sandbox · │
                   │ registry/hot reload · magic index · ksy importer      │
                   └───────────────────────────┬──────────────────────────┘
                                               ▼
                   ┌──────────────────────────────────────────────────────┐
                   │                  hnxcore (no Qt)                      │
                   │ util · source · cache · edit · doc · save · task ·    │
                   │ text · expr(HXE) · search · hash · transform ·        │
                   │ exportfmt · inspector · project                       │
                   └──────────────────────────────────────────────────────┘
   System libs: libstdc++, OpenSSL ≥ 3 (libcrypto), ICU, PCRE2, zlib-ng/zlib, zstd, lz4, liblzma, bzip2, brotli,
                BLAKE3, xxHash, yaml-cpp, nlohmann/json, json-schema-validator, Lua 5.4, Capstone 5, libyara 4.5,
                libsystemd (helper only), libewf (dlopen, optional). Qt 6 + KDDockWidgets only above the core line.
```

Dependency rules (enforced by CMake target link graph and a CI check that greps `#include <Q` outside `src/ui`):

| Target | May depend on | Must not depend on |
|---|---|---|
| `hnxcore` | std, system libs listed for core | Qt, any other hnx lib |
| `hnxformat` | `hnxcore`, yaml-cpp, Lua, nlohmann/json | Qt, analysis, disk, memory, ui |
| `hnxanalysis` | `hnxcore`, `hnxformat`, Capstone, libyara | Qt, disk, memory, ui |
| `hnxdisk` | `hnxcore`, `hnxformat` | Qt, ui |
| `hnxmemory` | `hnxcore` | Qt, ui |
| `hnxui` / `hnxhex` | all of the above, Qt 6, KDDockWidgets | — |
| `hnxhex-fmt`, `hnxhex-bench` | core, format, analysis, disk (read-only), memory (read-only) | Qt |
| `hnxhex-helper` | `hnxcore/util` (header-only parts), libsystemd | Qt, every other hnx lib |

### 4.2 Data flow

```
 open(path)                                                                    paint()
   │                                                                              ▲
   ▼                                                                              │
 SourceFactory ──► ByteSource (FileSource | BlockDeviceSource | Qcow2Source | ProcessMemorySource | …)
                        │  read(off, span)            ▲ pwrite (save in place)
                        ▼                             │
                   PageCache (64 KiB pages, async fill on I/O pool)
                        │
                        ▼
 Document ── PieceTree (persistent B+tree of Pieces over {Original, Add}) ── UndoStack (old roots)
    │   └── Selection/Cursor · ProjectFile (bookmarks, annotations) · DecorationSet (format tints, hits, regions)
    │
    ├─► Snapshot (immutable root + source refs) ──► TaskScheduler jobs: search · hash · classify · parse · diff · strings
    │                                                   │  results tagged with Snapshot version
    │                                                   ▼
    │                                       ResultSink (batched, 30 Hz) ──► panels / DecorationSet / minimap
    │
    └─► ViewLayout(viewport, font metrics, row width, grouping, folds) ──► FrameModel (visible cells)
                                                                              │
                                                                              ▼
                                                              Renderer (RasterRenderer | RhiRenderer)
```

Key invariant: **the UI thread never performs blocking I/O.** It reads only PageCache hits; misses enqueue fills and paint `··` placeholders, then repaint the affected rows when the fill completes. The only exception is the first page after open, for which the UI waits at most 50 ms so a normal local file paints fully on the first frame.

### 4.3 Threading model

| Thread / pool | Count | Runs | Never does |
|---|---|---|---|
| UI (Qt main) | 1 | input, layout, paint, QtDBus async calls, inotify via `QSocketNotifier`, applying batched results | blocking reads, parsing > 2 ms, hashing, Lua |
| I/O pool (`TaskScheduler::io()`) | 2 (files) + 1 per device/process source | PageCache fills (`pread`, `/proc/pid/mem`, container decoding of one cluster) | CPU-heavy scans |
| CPU pool (`TaskScheduler::cpu()`) | `hardware_concurrency() - 1` (min 2) | search, hash, classify, format parse of large subtrees, diff, strings, visualization binning, save streaming | touching Qt objects |
| Watch thread | 0 (uses UI thread notifier) | — | — |

Rules:
1. Background jobs take a `Snapshot` and never see later edits. `Snapshot` holds an intrusive ref to the PieceTree root, the AddBuffer and the source; it costs O(1) to create.
2. Every job gets a `std::stop_token`; long loops check it at least every 4 MiB of input or every 10 ms of CPU. Cancel latency target: ≤ 50 ms.
3. Progress is two `std::atomic<uint64_t>` (done, total) plus a phase enum; the UI polls registered jobs at 10 Hz (`QTimer`) — no per-item signal traffic.
4. Results cross to the UI through `ResultSink<T>`, a lock-free MPSC queue drained by a 30 Hz UI timer, so a find-all producing 1 M hits never floods the event loop.
5. Results are tagged with the snapshot version. If the document changed, offsets are remapped through the `EditLog` (sequence of `{pos, removed, inserted}` records between versions, O(edits)); results inside edited ranges are marked stale and shown dimmed until re-run.
6. Lua states are owned by one job at a time (`LuaSandbox` pool, one state per worker thread).
7. Thread-safety is annotated with Clang `-Wthread-safety` capability macros (`HNX_GUARDED_BY`, `HNX_REQUIRES`) on PageCache, TaskScheduler, FormatRegistry and ResultSink; TSan runs nightly on their tests.

### 4.4 Byte sources

```cpp
namespace hnx {
struct SourceCaps {
  bool readable, writable, resizable, isDevice, supportsMmap;
  uint32_t logicalSector = 1, physicalSector = 1;   // devices: BLKSSZGET / BLKPBSZGET
  uint32_t ioAlignment = 1;                         // O_DIRECT / device constraints
};
enum class RegionState : uint8_t { Mapped, Hole, Unreadable, Unknown };
struct ReadResult { size_t bytes; RangeList unreadable; };   // unreadable bytes are zero-filled in the output
class ByteSource {
public:
  virtual ~ByteSource() = default;
  virtual uint64_t size() const = 0;
  virtual SourceCaps caps() const = 0;
  virtual Result<ReadResult> read(uint64_t off, std::span<std::byte> out) = 0;    // thread-safe
  virtual Result<void> write(uint64_t off, std::span<const std::byte> in);        // default: NotSupported
  virtual RegionList regions(Range r) const;           // default: one Mapped region
  virtual TargetIdentity identity() const = 0;         // path/device serial/pid+starttime, size, mtime, inode
  virtual uint64_t generation() const { return 0; }    // bumps on detected external change
};
}
```

| Implementation | Library | Notes |
|---|---|---|
| `FileSource` | hnxcore | Regular files. Default backend **mmap windows** (256 MiB windows, `MAP_SHARED`, `PROT_READ`, `MADV_RANDOM` for view reads / `MADV_SEQUENTIAL` for scans, LRU of ≤ 8 windows ⇒ ≤ 2 GiB VA mapped). Every copy out of a mapping runs under `MmapGuard`: a process-wide `SIGBUS` handler (`SA_SIGINFO`) checks a thread-local armed `sigjmp_buf` and the faulting address against registered windows and `siglongjmp`s back, so truncation by another process turns into an `Unreadable` range instead of a crash. **pread backend** (into PageCache) is used for files on network/FUSE filesystems (`statfs` f_type NFS, CIFS, FUSE, 9P), when `mmap` fails, or by setting. Holes come from `SEEK_DATA`/`SEEK_HOLE`. |
| `MemorySource` | hnxcore | `New` documents, carved regions, decompressed views, clipboard imports. |
| `BlockDeviceSource` | hnxcore | Wraps an fd obtained from udisks2/helper; size `BLKGETSIZE64`, sectors `BLKSSZGET`/`BLKPBSZGET`, `BLKROGET`; reads aligned to the logical sector through PageCache; writes are read-modify-write of whole logical sectors. Optional "bypass page cache" (`O_DIRECT`) for forensic reads. |
| `SubrangeSource` | hnxcore | `[start, start+len)` view of another source (partition tabs, carve previews). |
| `Qcow2Source`, `VhdSource`, `VhdxSource`, `VmdkSource`, `VdiSource`, `EwfSource` | hnxdisk | Virtual-disk view of a container; unallocated clusters → `Hole`. Read-only in 1.0 (edits stay in the PieceTree and can be saved as a raw image). |
| `ProcessMemorySource` | hnxmemory | Virtual address space of a process via an fd for `/proc/<pid>/mem`; regions from `/proc/<pid>/maps`; `EIO`/`EFAULT` pages → `Unreadable`; size = top of the highest mapping (address space is sparse; gaps are `Hole`). |
| `KcoreSource`, `DevMemSource` | hnxmemory | `/proc/kcore` (ELF core: `PT_LOAD` segments mapped to kernel virtual addresses) and `/dev/mem` (physical addresses, STRICT_DEVMEM limits). |

**PageCache.** 64 KiB pages keyed by `(sourceId, pageIndex)`, 16-way sharded LRU, global byte cap (default 256 MiB, setting 32 MiB–4 GiB) shared by all documents through `CacheBudget`. A page records `{state: Loading|Ready|PartiallyUnreadable|Failed, unreadableMask (1 bit per 512 B)}`. Fills are coalesced (one in-flight read per page) and prioritized: visible rows > read-ahead (next/previous 8 pages in scroll direction) > background scans (scans use their own 4 MiB streaming buffers and bypass the cache to avoid evicting the view's working set). mmap-backed files skip the PageCache entirely (the kernel page cache is the cache).

**Sparse address spaces.** Sources whose `regions()` report large `Hole`s (process memory, qcow2, sparse files, `/proc/kcore`) can be shown with **hole folding**: `ViewLayout` consults a `FoldMap` and renders a single separator row `┄┄ unmapped 0x7f3a…000 – 0x7f3b…000 (12.0 GiB) ┄┄` instead of billions of zero rows (View ▸ Fold holes, default on for process memory).

### 4.5 Edit model: persistent piece tree

Data structures (all in `src/core/edit/`):

```cpp
struct Piece {             // 24 bytes
  uint64_t off;            // offset in its source buffer
  uint64_t len : 56;       // length in bytes
  uint64_t src : 2;        // 0 = Original, 1 = Add, 2 = OriginalOverlay (bytes preserved before an in-place save)
  uint64_t reserved : 6;
  uint32_t editSeq;        // edit sequence number (age fading, history panel); 0 for untouched original
  uint32_t flags;          // e.g. PieceFlag::Inserted (vs overwritten) for highlight style
};
// Leaf: up to 32 Pieces (≈ 800 B). Internal node: up to 16 children + 16 cumulative byte lengths (≈ 264 B).
// Nodes are immutable once published; std::atomic<uint32_t> intrusive refcount; freed when last root releases them.
```

- **Operations.** `insert(pos, bytes)`, `erase(pos, len)`, `replace(pos, len, bytes)` and `overwrite(pos, bytes)` locate the leaf by cumulative lengths (O(log n)), split at most two pieces, and **path-copy** the leaf and its ancestors (≈ 2 KiB copied per edit at depth 5), returning a new root. Neighbouring Add pieces that are contiguous in the AddBuffer are merged during the copy, so typing a 10 000-character run produces one piece, not 10 000.
- **Complexity.** O(log n) in the number of pieces for every edit and for offset lookup; reading `k` bytes is O(log n + k). A 100 GiB file with one million scattered edits has ~2 M pieces ⇒ depth 5, ≈ 50 MiB of tree.
- **AddBuffer.** Append-only list of 1 MiB chunks (pointers stay stable, readers need no lock: chunk table is a persistent vector published with release semantics). Pastes/fills larger than 64 MiB are written to an anonymous `memfd_create("hnxhex-add")` and referenced as a separate Add segment, so a 10 GiB "insert zeros" never touches RAM — fills are stored as **pattern pieces** (`src = Add`, flag `Pattern`, `off` → pattern bytes, length arbitrary), making "insert 100 GiB of 0x00" O(1).
- **Undo/redo.** `UndoStack` stores `{root, cursor/selection, editSeq range, label, bytesChanged}` per entry. Undo = restore an older root (O(1)); redo likewise. **Coalescing** (from text editors and HxD): consecutive typed bytes at the advancing cursor, in the same mode, with < 1 s gap and no cursor jump merge into one entry ("Typing 37 bytes"). Memory: only the roots of entry boundaries are retained; intermediate roots are released. The stack is unlimited by default; when retained tree + AddBuffer memory exceeds 1 GiB the status bar warns and Settings offers a cap (oldest entries are dropped and their exclusively-owned AddBuffer chunks are compacted lazily). The Edit History panel (M2) lists entries and allows jumping to any point (like Photoshop history).
- **Modified-byte tracking.** Bytes coming from Add/pattern pieces are "modified"; deletion points are kept as zero-width markers in the leaf (rendered as a thin red bar between bytes). Age fading uses `editSeq` bucketed into 4 steps relative to the newest edit.
- **Snapshots** are `{root, addBufferView, source, version}` and are what every background task reads.
- **Reference implementation for tests**: `std::vector<uint8_t>` model driven by RapidCheck op sequences (insert/erase/overwrite/undo/redo/save/reload); every PieceTree invariant (cumulative lengths, no empty pieces, leaf fill ≥ 25 % except root) is checked after each op in debug builds.

Credits: Hex Fiend's `HFBTreeByteArray` (B-tree of byte slices), Okteta's `PieceTableByteArrayModel`, VS Code's piece tree; HxD for typing-run undo coalescing.

### 4.6 Save engine

`SaveEngine` chooses a strategy per save and always runs on the CPU pool with progress and cancellation:

| Strategy | When | How | Crash safety |
|---|---|---|---|
| **In-place patch** | length unchanged and source writable; **always** for devices and process memory | Compute dirty ranges (pieces not equal to identity-mapped Original); copy the about-to-be-overwritten original bytes into `OriginalOverlay` (so undo history stays valid); `pwrite` dirty ranges (devices: aligned read-modify-write of logical sectors); `fdatasync`. | Partial write possible on power loss; optional `.hnxjournal` (dirty ranges + old bytes) written and fsync'd first when "Journal in-place saves" is on (default on for devices). |
| **Atomic replace** | length changed (or user forces) on regular files | Create temp in the same directory (`O_TMPFILE` + `linkat`, fallback `.<name>.hnxtmp-XXXXXX`); stream pieces in order — Original pieces via `copy_file_range` (reflinks on btrfs/XFS, so unchanged extents of a 100 GiB file cost ~nothing), Add pieces via `write`; copy mode, owner (if permitted), xattrs and ACLs; `fsync`; `renameat2`. Backup option: hard-link the old file to `name~` (or `name.bak`, setting) before rename. | Old file intact until the rename. |
| **Streaming** | atomic replace of large outputs (> 256 MiB) | Same as atomic, in 8 MiB batches, progress dialog with ETA and Cancel (cancel deletes the temp file). Pre-flight `statvfs` free-space check accounts for reflink capability. | as above |
| **In-place shift** | length changed, and not enough free space for a temp copy (explicit opt-in only, red warning) | Rewrites the tail in place in the correct direction (front-to-back when shrinking, back-to-front when growing) with a journal of the current window. | Journal-based recovery on next open. |

After an atomic save the document re-bases: a new `FileSource` for the new inode becomes Original and the tree collapses to one piece. The **old file descriptor stays open** while undo entries still reference the old Original (the unlinked inode keeps the old bytes alive), so undo across saves keeps working; "Clear undo history" releases it. Devices never change size: insert mode is disabled on fixed-size sources (status bar shows `OVR` locked).

**External change detection** (`ChangeWatcher`): inotify on the file (`IN_MODIFY | IN_ATTRIB | IN_CLOSE_WRITE | IN_DELETE_SELF | IN_MOVE_SELF`) plus its directory (`IN_MOVED_TO | IN_CREATE` for rename-replace saves by other editors), debounced 200 ms, confirmed by comparing `{size, mtime_ns, inode}`. Outcomes: no local edits → reload silently (setting) or info bar; local edits → info bar with **Reload** (discard mine), **Keep mine** (next save overwrites), **Merge** (re-apply my edits by offset onto the new content; offered only when sizes match or all edits are overwrites) and, from M7, **Compare**. Limitation stated in the UI: once an external process changed a file opened via mmap, the previous on-disk content is gone; option *Protect original (reflink snapshot on open)* clones the file with `FICLONE` into a hidden sibling on reflink-capable filesystems to keep it.

### 4.7 Rendering pipeline

```
 HexView (QWidget) ── input, caret blink, scroll state {uint64 topRow, double subRowPx}
   │
   ├─ ViewLayout::compute(viewportPx, FontMetricsPx, ViewOptions, FoldMap) ─► RowGeometry, column x-positions (device px)
   ├─ FrameModel::build(rows, Document reads (PageCache hits), DecorationSet, Selection) ─► per-cell records
   │      cell = {glyphIds[≤8] (hex "4D" = 1 pre-composed pair glyph; binary = 8), textGlyph, fg, bg, flags}
   │      rows cached by (rowOffset, docVersion, decoVersion); unchanged rows are reused across frames
   └─ Renderer::render(FrameModel)  ── RasterRenderer (QPainter) | RhiRenderer (QRhiWidget)
```

- **Integer device-pixel grid.** Cell width/height are computed in device pixels from `QFontMetricsF` at the window's `devicePixelRatio` (fractional on Wayland via `wp_fractional_scale_v1`, Qt ≥ 6.5) and rounded to whole device pixels; all drawing happens in device coordinates (`painter.scale(1/dpr)`), so 125 %, 150 % and 175 % are as crisp as 100 %. Glyphs are rasterized with `QRawFont` at the exact pixel size; no bitmap scaling ever.
- **No shaping per frame.** Hex digit pairs (`00`–`FF`, upper and lower case), offset digits, placeholders and separators are pre-rendered once per (font, size, dpr). Text-column glyphs are resolved per code point once (`QRawFont::glyphIndexesForString`, with font fallback via `QFontDatabase` families) and cached in `GlyphCache`.
- **RasterRenderer (M1).** Glyph pixmaps cached per (glyph, foreground palette index) — the palette is ≤ 32 colours, so ≤ 256 × 32 hex-pair pixmaps. Backgrounds are merged into horizontal runs before `fillRect`. Target: ≥ 60 Hz full repaints at 2560×1440 @ 1.5.
- **RhiRenderer (M2, default after parity).** `QRhiWidget` (Qt ≥ 6.7; Vulkan/OpenGL via QRhi) with an R8 `GlyphAtlas` (2048×2048, shelf packing, ≤ 2 atlases), one instanced draw for background quads and one for glyph quads (per instance: position, atlas rect, colour index; palette in a uniform buffer). Per frame only the instance buffer for changed rows is updated. Target: p99 ≤ 6.9 ms at 3840×2160 @ 2.0 (144 Hz).
- **Damage.** Caret blink and hover repaint one cell; selection drags repaint touched rows; scrolling re-uses cached rows (shifted) and builds only newly exposed rows.
- **Text column decoding** uses the codec's `decodeRow(bytes, rowStart, prevState)`: multi-byte characters render their glyph on the lead byte and a continuation marker (configurable: blank or `·` dimmed) on trailing bytes; characters crossing a row end render on the row where they start. Decoding starts up to 4 bytes before the row (codec-specific resynchronisation; for Shift-JIS/GB18030 up to 64 bytes back to a known boundary) so the result is the same no matter where scrolling started.
- **64-bit scrolling.** `QScrollBar` is `int`-ranged, so `MinimapScrollBar` maps `topRow / totalRows` as `double` (53-bit mantissa covers 2.7 × 10¹¹ rows of a 4 TiB device at 16 B/row). Wheel/touchpad pixel deltas drive smooth `subRowPx` scrolling.
- **Minimap** is rendered from per-bin summaries (≤ 4096 bins for the visible height): entropy and byte-class from `RegionMap`/`BlockStats`, marks from bookmarks, hits, modified ranges and classifier regions; recomputed lazily on the CPU pool.

### 4.8 Text codecs

`hnx::text::Codec` exposes `name`, `maxCharBytes`, `resyncBackBytes`, `decodeRow(...) -> span<CellGlyph>` where `CellGlyph = {char32_t cp, uint8_t len, Kind kind /*Lead|Continuation|Invalid|Control*/}` and `encode(std::u32string_view) -> bytes` (for typing in the text column and for text search).

| Group | Codecs | Implementation |
|---|---|---|
| Single-byte | ASCII (7-bit, high bytes invalid), ISO-8859-1…16, Windows-1250…1258, KOI8-R/U, Mac Roman, CP437, CP850, CP866, EBCDIC CP037, CP500, CP1047 | 256-entry tables generated by `tools/gen_codepages.py` from Unicode.org/WHATWG mapping files into `SingleByteCodecs.generated.cpp` |
| Unicode | UTF-8, UTF-16LE/BE, UTF-32LE/BE | Own decoders (validating, surrogate-aware) |
| Multi-byte legacy | Shift-JIS (CP932), EUC-JP, EUC-KR, Big5, GBK, GB18030 | ICU `ucnv` with per-row decoding and resync |

Non-printable placeholder (default `·`, setting) is drawn dimmed; control characters optionally as Unicode Control Pictures (`␀ ␉ ␊`).

### 4.9 Search engine

- **Patterns.** `SearchQuery` compiles to one of: literal bytes; masked bytes (`4D 5A ?? ?? 50 45`, nibble wildcards `4?`); text (encoded with the chosen codec; case-insensitive and Unicode-aware via case-folded alternatives — for single-byte codecs a 256-entry fold table, for UTF-8/16 an ICU case-folding expansion into a small alternation); numeric values (u8…u64, s8…s64, f32/f64 with optional tolerance, LE/BE/both); regex (PCRE2 8-bit, non-UTF, `PCRE2_NO_UTF_CHECK`, JIT).
- **Literal/masked engine** (`LiteralSearcher`): picks the two rarest bytes of the pattern by a static byte-frequency table (packed-pair prefilter, as in the Rust `memchr` crate), scans with AVX2 (32 B), SSE2 (16 B) or NEON, verifies candidates with masked compare; dispatch by `__builtin_cpu_supports`. Throughput target ≥ 1 GB/s single-threaded on cached data, linear scaling across the CPU pool by splitting the snapshot into 16 MiB chunks with `pattern.size()-1` overlap.
- **Regex** runs per chunk with an overlap window (default 64 KiB, setting); matches longer than the overlap that straddle a chunk boundary are found by a second pass using PCRE2 partial matching (`PCRE2_PARTIAL_HARD`) at each chunk end.
- **Find-all** streams hits into a `ResultSink` (preview = 16 bytes before/after, decoded in the current codec); stores ≤ 1 M hits, then only counts. Replace-all applies as **one** undo entry built with a single tree rebuild pass.
- **Wrap-around, direction, scope** (whole document, selection, from cursor), **"search in structure field values"** (M3: query the parse tree).

### 4.10 Format engine (summary — full spec in §6)

```
 *.hnxfmt.yaml / *.ksy ─► schema::Loader (yaml-cpp, marks) ─► Model (FormatDef/TypeDef/AttrDef, HXE ASTs) ─► Validate (JSON Schema + semantic checks)
                                                                       │
 FormatRegistry (search paths, inotify hot reload, MagicIndex) ◄───────┘
        │ detect(Snapshot) → ranked FormatMatch
        ▼
 engine::Parser(Snapshot, FormatDef) ─► ParseNode tree (lazy: a node materializes children on first access;
        │                                 repeat arrays materialize in pages of 1024 elements)
        ├─ Stream (bounds-checked byte/bit reader, sub-streams for `size`/`io`/`process`)
        ├─ HXE evaluator (expressions, field paths, built-ins)
        ├─ Process (transforms via hnx::transform::Codec; decoded bytes in a capped side buffer)
        └─ LuaSandbox (escape-hatch hooks)
        ▼
 Consumers: Structure panel · structure colouring (DecorationSet) · Go To field paths · Data Inspector mapping ·
            custom views · partition exports (disk mode) · classifier structural validation · hnxhex-fmt
```

Parse budgets: per auto-parse 50 ms wall time on the CPU pool before the tree is shown (remaining nodes load lazily), recursion depth ≤ 256, ≤ 200 000 materialized nodes per document (LRU eviction of collapsed subtrees), decompressed side buffers ≤ 512 MiB total and ratio ≤ 1:1000 per stream.

### 4.11 Classifier pipeline

```
 range (cursor ±2 KiB, selection, or whole file)
   │
   ├─1 Features (BlockStats, SIMD): histogram, Shannon entropy (bits/byte), χ² vs uniform, serial correlation,
   │      printable / whitespace / zero / 0xFF ratios, longest run, even/odd-zero ratio (UTF-16 hint),
   │      Base64 / hex-alphabet ratios, 4-byte-alignment opcode stats
   ├─2 Candidates: MagicIndex (Aho-Corasick over every detector + format magic, offset-constrained) ∪
   │      feature predicates from detector `when:` clauses
   ├─3 Evidence: structural validation (format engine, 10 ms / 64 KiB budget), trial decoding (zlib, gzip, zstd, lz4,
   │      xz/lzma, bzip2 — first 64 KiB, success, consumed bytes, ratio), text validation (UTF-8/16 validity rate),
   │      machine code (Capstone over 4 KiB windows per ISA: decodable coverage, invalid rate, mean insn length,
   │      branch-target plausibility, prologue signatures: `endbr64`, `push rbp; mov rbp,rsp`, AArch64 `stp x29,x30`)
   ├─4 Scoring: each detector returns score ∈ [0,1] + evidence strings; calibrated with per-detector logistic weights
   │      fitted on the labelled corpus (`tests/golden/classifier/`); specific structures beat generic classes on ties
   ├─5 Range estimate: anchored candidates end where the parse/decoder ended; statistical classes grow while the
   │      block feature distance stays below threshold (CUSUM change-point on entropy + histogram L1 distance)
   └─6 Output: ranked `Candidate{label, category, confidence, evidence[], range, carvable}` (top 5 shown)
```

**Whole-file scan** (binwalk-style, background): (A) MagicIndex pass over the whole snapshot (≥ 1 GB/s); (B) BlockStats for every block (block = max(64 KiB, size / 1 M)); (C) segmentation into regions; (D) per-region detectors with budgets; (E) `RegionMap` (minimap layer + Classifier panel list); (F) carving: a carvable region (known end) can be opened as a new tab (`SubrangeSource`, or `MemorySource` with decoded content for compressed streams) or extracted to a file by streaming. Cursor-mode classification is debounced (150 ms after the cursor stops) and limited to 4 KiB windows so the status-bar verdict appears within 30 ms.

Credits: binwalk (signature scan + carving, entropy plot), Detect It Easy (signature + heuristic scoring), TrID (ranked probabilities), cpu_rec (ISA detection idea; trigram models are a post-1.0 enhancement), ImHex information view.

### 4.12 Disk and image subsystem

- **Enumeration**: udisks2 ObjectManager (`org.freedesktop.UDisks2`, `/org/freedesktop/UDisks2`) for drives/blocks (model, serial, WWN, size, partitions, mount points, read-only flag); fallback `/sys/class/block` + `/proc/self/mountinfo` when udisks2 is absent.
- **Opening**: `HelperClient::openBlockDevice(path, mode)` → udisks2 `Block.OpenDevice("r"|"rw", {})` (polkit `org.freedesktop.udisks2.open-device[-system]`); if udisks2 is missing or refuses (older versions), `Helper1.OpenDevice`. The returned fd becomes a `BlockDeviceSource`; the GUI does all I/O itself.
- **Read-only by default**: device tabs open `r`. *Edit ▸ Unlock Writing…* shows the warning dialog (device model, size, mounted partitions; the user types the device name, e.g. `nvme0n1`), then re-opens `rw` through a second polkit authorization (`…device-write`/udisks `open-device` with mode `rw`). The unlock lasts for the tab's lifetime only; mounted-rw partitions on the device block unlocking unless *Force* is ticked (second warning).
- **Sector awareness**: `ViewOptions.sectorSize` from `caps().logicalSector`; offset column shows `LBA 2048 + 0x1F0` (setting), grid line every sector, Go To accepts `sector:2048`, `lba:2048`, `2048s`.
- **Partitions**: MBR (with EBR chains for extended/logical) and GPT (primary header LBA 1, entries, backup header at last LBA, CRC32 of header and entry array) are **format definitions** (`formats/disk/mbr.hnxfmt.yaml`, `gpt.hnxfmt.yaml`) that publish an `exports: partitions` table `{index, start_lba, end_lba, type_guid|type_byte, type_name, name, attributes, unique_guid}`. `PartitionModel` consumes it for the Partition Map panel (bar + table) and creates `SubrangeSource` tabs; filesystem detection runs on each partition's first 128 KiB.
- **Filesystem views**: format definitions per filesystem (structure of superblocks, descriptors, inode/MFT records, headers) with `interesting:` offsets; heavy navigation (btrfs chunk tree, APFS object map) uses Lua helpers with budgets. Full file browsing/recovery is a non-goal for 1.0.
- **Containers**: native decoders (spec references: QEMU `docs/interop/qcow2.rst`, Microsoft MS-VHDX and VHD spec, VMware VMDK spec, VirtualBox VDI header) implementing `ByteSource`; container header shown by its format definition in one tab, the virtual disk opened in a second tab in disk mode. qcow2: v2/v3, L1/L2 cluster cache 64 MiB, zlib/zstd compressed clusters, backing chain read-only, encrypted images → header only. VHDX: refuses images with a non-empty log (message: "replay with `qemu-img check -r all` first"). E01: `EwfSource` via `dlopen("libewf.so.*")`, absent → header-only view with an explanation.

### 4.13 Memory subsystem

- **Process list**: own processes from `/proc` directly; all processes via `Helper1.ListProcesses()` when the user enables "Show all processes" (polkit `process-read`). Columns: pid, name, user, command line, RSS.
- **Opening**: `Helper1.OpenProcessMemory(pid, starttime, writable=false)` returns an fd for `/proc/<pid>/mem`. The kernel checks ptrace access when the file is opened and the fd keeps the target `mm`, so the unprivileged GUI can `pread`/`pwrite` it directly. For own processes when `kernel.yama.ptrace_scope ≤ 0`… or the target is a descendant, the GUI opens `/proc/<pid>/mem` itself without the helper. Writes require a second authorization (`process-write`) and a per-tab unlock; Linux ≥ 6.12 `proc_mem.force_override=never|ptrace` may forbid writes to read-only mappings — detected and explained.
- **Regions**: `ProcMaps` parses `/proc/<pid>/maps` (via `Helper1.ReadMaps` when not readable directly) into `{start, end, perms rwxp/s, offset, dev, inode, path}`; the Memory Regions panel lists them; double-click jumps; regions not readable are `Unreadable`; unmapped gaps are folded holes.
- **Refresh and snapshot**: F5 invalidates the source's PageCache pages (visible rows re-read); *Auto-refresh* re-reads visible rows every 500 ms; *Snapshot* copies all readable regions to `<name>-<pid>-<timestamp>.hnxsnap` (a tiny container: JSON header with the region table + raw region data; opened as a regular tab with folded holes) or to a raw dump per region.
- **System memory**: `GetCapabilities()` reports `lockdown` mode (`/sys/kernel/security/lockdown`), `CONFIG_STRICT_DEVMEM`/`CONFIG_IO_STRICT_DEVMEM` (from `/proc/config.gz` when available), `/proc/kcore` presence and a trial open result. `/proc/kcore` opens as an ELF core whose `PT_LOAD` segments become a `KcoreSource` keyed by kernel virtual addresses (read-only). `/dev/mem` is offered only for ranges the kernel allows (with STRICT_DEVMEM: the first 1 MiB and non-RAM I/O ranges from `/proc/iomem`); full physical-RAM reading is **not feasible** on stock Arch kernels and the dialog says so with the reason (STRICT_DEVMEM / lockdown) instead of failing silently.

### 4.14 Privileged helper and IPC

```
 HNxHex (user)                         D-Bus system bus                     hnxhex-helper (root, systemd-activated)
 ─────────────                         ────────────────                     ────────────────────────────────────────
 OpenProcessMemory(4242, st, false) ──► dbus-daemon/broker activates ─────► sd_bus method handler
                                                                              1. validate args (pid exists, starttime matches,
                                                                                 not a kernel thread, not the helper itself)
                                                                              2. polkit CheckAuthorization(system-bus-name
                                                                                 subject = caller, action
                                                                                 io.github.hydranix.hnxhex.process-read,
                                                                                 AllowUserInteraction)
                                                    polkit agent (KDE/GNOME) ◄── shows auth dialog to the user
                                                                              3. open("/proc/4242/mem", O_RDONLY|O_CLOEXEC)
                                                                              4. re-check starttime (PID-reuse race)
                                                                              5. journal audit record
 ◄── reply (h fd) ◄──────────────────────────────────────────────────────── 6. reply with UNIX_FD, close own copy
 ProcessMemorySource(fd) — all reads/writes happen in the GUI process; no byte ever passes through the helper.
```

- **Why fd passing**: zero IPC overhead for I/O (devices stream at full NVMe speed), the helper's attack surface is "validate + authorize + open", and it is the model already proven by udisks2 (`OpenDevice`) and systemd-logind (`TakeDevice`).
- **Interface**: `io.github.hydranix.HNxHex.Helper1` (methods in spine §D; introspection XML and error names in §8.4). Versioning: incompatible changes create `Helper2`; the client feature-detects with `GetCapabilities()["version"]`.
- **Lifecycle**: D-Bus activation through `SystemdService=hnxhex-helper.service`; the helper exits after 60 s without calls; no state is kept between calls except polkit's own `auth_admin_keep` caching.
- **Fallback (non-installed builds)**: if the system service is absent, the client may run `pkexec /usr/lib/hnxhex/hnxhex-helper --stdio` with one end of a `socketpair(AF_UNIX, SOCK_SEQPACKET)` as fd 3; requests/responses are JSON objects, one per message, fds attached with `SCM_RIGHTS`. pkexec only accepts the root-owned installed path, so AppImage/dev builds without a system install have no privileged features (the UI explains this).
- **Flatpak**: the sandbox needs `--system-talk-name=org.freedesktop.UDisks2` (devices) and `--system-talk-name=io.github.hydranix.HNxHex.Helper1` (memory); the helper itself must be installed on the host (AUR `hnxhex-helper` or distro package) because Flatpak cannot install system services, and process memory works only through helper methods because the sandbox's PID namespace hides host processes (`ListProcesses`/`ReadMaps` run on the host side).

Security details (polkit policy, unit hardening, review checklist): §8.

### 4.15 Project files, sessions and settings

`foo.bin.hnxproj` (schema `schemas/hnxproj.schema.json`, versioned, written atomically):

```json
{
  "hnxproj": 1,
  "target": {
    "kind": "file", "path": "/home/nix/fw/foo.bin", "size": 16777216,
    "mtime_ns": 1797812345000000000, "inode": 1234567,
    "fingerprint": "sha256:9c1f…(first 64 KiB)+(last 64 KiB)+size"
  },
  "view": { "bytesPerRow": 16, "groupSize": 1, "offsetBase": "hex", "encoding": "windows-1252", "cursor": 4096 },
  "formats": [{ "id": "elf", "at": 0, "pinned": true }],
  "bookmarks": [{ "id": "b1", "name": "entry", "offset": 4096, "color": "#e0a030", "comment": "" }],
  "annotations": [{ "id": "a1", "range": [8192, 8704], "name": "crypto table", "type": "u32[128]",
                    "color": "#4aa3df", "comment": "AES T-table candidate", "source": "user" }],
  "yara": { "rules": ["~/rules/crypto.yar"] },
  "classifier": { "lastScan": "2026-12-20T20:00:00Z", "regionsFile": null }
}
```

- Location: next to the target when the directory is writable, otherwise `$XDG_DATA_HOME/hnxhex/projects/<sha256(identity)>.hnxproj`; devices are keyed by udisks `ID_SERIAL`/WWN + size, processes by executable path (annotations on process memory are saved relative to the mapping's file + offset so they survive ASLR).
- Mismatch handling: if `fingerprint` or `size` differs on open, the project is loaded with a warning and annotations outside the file are disabled.
- Session (`$XDG_STATE_HOME/hnxhex/session.json`): open tabs (sources, cursor, view options), window geometry *size only*, active layout per mode. Layouts: `$XDG_CONFIG_HOME/hnxhex/layouts/<mode>.json` from KDDockWidgets `LayoutSaver` (floating window positions are not restored on Wayland by design). Settings: QSettings INI `$XDG_CONFIG_HOME/hnxhex/hnxhex.conf`.

### 4.16 Actions and UI composition

Every user-visible command is an `ActionDef{id, text, icon, defaultShortcut, menuPath, paletteKeywords, enabledWhen, milestone}` registered in `ActionRegistry` (single table in `src/ui/actions/ActionIds.hpp` + `ActionRegistry.cpp`). Menus, toolbar, command palette (Ctrl+Shift+P, fuzzy match over text + keywords + menu path), keyboard shortcut editor and the accessibility tree are all generated from this registry, so "every action reachable from the menus" and "every action rebindable" are structural guarantees, tested by a unit test that walks the registry. Panels are `KDDockWidgets::QtWidgets::DockWidget`s created lazily on first show; their content widgets observe the active `DocumentTab` through a `DocumentContext` signal hub.

### 4.17 Errors, logging, diagnostics

- Libraries return `hnx::Result<T> = std::expected<T, hnx::Error>`; `Error{code, message, context}` where context carries `fieldPath` and `offset` for format errors (§6.8). Exceptions are confined inside libraries that use them internally (yaml-cpp) and converted at the boundary.
- Logging: `hnx::log` (spdlog-style API, implemented over `std::print` to stderr + a ring buffer of 10 000 lines) feeding the **Log / Console** panel; `HNX_LOG=debug,format=trace` env filter.
- Crash handling: no custom crash reporter; core dumps via systemd-coredump; `--safe-mode` starts without session restore, user formats, scripts or plugins.

## 5. UI specification

Scope: this section fixes every visible element of `hnxui` (Qt 6.8+ Widgets, KDDockWidgets ≥ 2.5, custom `HexView`, spine D1/D10). Widget class names follow spine §B (`src/ui/main`, `src/ui/hexview`, `src/ui/docks/*`, `src/ui/dialogs`, `src/ui/actions`, `src/ui/theme`). Every command is an `ActionRegistry` entry with an id of the form `<menu>.<verb>[.<arg>]` (spine §C); the menu tree (§5.7), toolbar (§5.8), shortcut table (§5.13) and command palette all derive from that one registry. Milestone tags `M1…M9` say when an item becomes **enabled**; before that, the item is present but disabled with the tooltip "Available in vX.Y" (the full menu skeleton ships in M1, requirement R2.1).

### 5.1 Design principles for the UI

1. **HxD first, calm by default.** First launch shows exactly: menu bar, toolbar, tab bar, hex view, Data Inspector docked on the right (HxD docks it left; HNxHex docks right so the hex columns stay anchored at the left edge for easy ruler reading) and status bar. All other panels are closed. A user from HxD finds New/Open/Save, the bytes-per-row combobox, Ctrl+G, Ctrl+F, Ctrl+R, Insert and the modified-bytes-in-red convention exactly where and how they expect (R2.1–R2.4).
2. **Density.** One data row = font line height + 2 px (no extra paddings); toolbar icon size 20 px (24 px at ≥ 150 % scale); menu and panel text at the system UI size. Panels use compact tables (`QHeaderView` resize-to-contents, row height = 1.4 × UI font height). No panel header may exceed 28 px. No decorative frames: separators are 1 px hairlines in `palette(mid)`.
3. **Typography.**
   - *Data font* (`view/fontFamily`): `JetBrains Mono` when `QFontDatabase::families()` contains it, otherwise `QFontDatabase::systemFont(QFontDatabase::FixedFont)`. Default size 10 pt (`view/fontSize=10`), range 6–48 pt; Ctrl+wheel and Ctrl+`+`/`-`/`0` zoom in 1 pt steps (reset = default). Ligatures off (`QFont::setFeature("liga", 0)`), hinting `PreferNoHinting` on fractional scales, so glyph advance is an exact integer in device pixels (glyph cache keyed by font, size, device-pixel ratio, colour role).
   - *UI font*: the system font (`QApplication::font()`); never overridden by default.
   - Numerals in panels that show numbers (offsets, sizes) use the data font with tabular figures.
4. **Spacing.** 4 px base unit (`ThemeMetrics::unit`, scaled by device-pixel ratio): widget gap 4 px, group gap 8 px, dialog margins 12 px, panel content margins 4 px. Minimum interactive target 24 × 24 px (toolbar buttons 28 × 28 px; see §5.17).
5. **Colour rules.**
   - Colour carries meaning only in the hex view, and every meaning also has a non-colour cue (§5.17): modified = red + optional bold/underline; selection = filled background + the same range outlined in the inactive column; unreadable = hatching + `??`.
   - Chrome uses the system palette (`QPalette`) unless an in-app theme is chosen (§5.16). The accent colour (`QPalette::Accent`) is used only for the caret, focus rings, the active tab underline and progress bars.
   - Maximum of 5 simultaneous background tints in the hex view in default configuration: selection, structure field (one of 12 tints), byte-class (off by default), search hit, modified (foreground only). Bookmarks/annotations use underlines + gutter marks, not backgrounds.
6. **Panels off by default.** Only Data Inspector is open in the *Default* layout. Opening a disk or process tab offers (once, remembered) the matching layout preset (§5.14).
7. **Non-modal first.** Go To, Find/Replace and the command palette are non-modal popovers/docks that keep the hex view visible and live-update it (REHex, ImHex). Only destructive or whole-document operations (Operations, Disk Unlock, Save progress, Settings) are modal. No dialog blocks on I/O; all long work runs as a `hnx::Task` with the status-bar progress area (R10.6).
8. **Every action everywhere.** Each action is reachable from the menu, the command palette (Ctrl+Shift+P) and a rebindable shortcut; frequent ones also from the hex-view context menu and a toolbar button (R2.1, R4.6).
9. **No surprises on write.** Overwrite mode is the default (HxD); Insert is a toggle on Insert/status bar. Devices and process memory open read-only. Any action that would write to a device shows the unlock flow first (§5.15).
10. **Performance is a UI property.** The UI thread never reads a source: `HexView` renders from `FrameModel` and shows `··` for pending bytes (§5.10); dialogs show results progressively.

### 5.2 Default window — ASCII mockup

Window 1280 × 800 logical px, KDE Plasma (SSD title bar omitted). File `logo.png` (18,747 bytes) open in tab 2; row width 16; group size 1 with an extra gap every 8 bytes; display hex upper-case; encoding Windows-1252; overwrite mode; Data Inspector in big-endian mode. Bytes are a real PNG header: signature `89 50 4E 47 0D 0A 1A 0A`, `IHDR` (640 × 480, 8-bit RGBA), `pHYs`, start of `IDAT` (`78 9C` = zlib). Gap markers inside the hex area (an ASCII stand-in for backgrounds): `[` selection start, `=` gap inside the selection, `]` first gap after the selection, `>` caret (block caret in the active hex column, OVR mode), `*` byte modified in this session (red in the real UI).

```text
+----------------------------------------------------------------------------------------------------------------------------+
| File  Edit  Search  View  Analysis  Tools  Window  Help                                                                    |
+----------------------------------------------------------------------------------------------------------------------------+
| [New][Open][Save][SaveAs] | Row width [16      v] | [Undo][Redo] | [Find][GoTo] | [INS] | [RW-lock] | Classify             |
+----------------------------------------------------------------------------------------------------------------------------+
| [F] firmware.bin   [F] logo.png *   [F] notes.txt [L]   [D] /dev/sda [L]   [P] firefox (4242) [L]   [+]                    |
+----------------------------------------------------------------------------------------------------------------------------+
| Offset(h)  00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F  Text (CP1252)            |  Data Inspector        [LE|BE]  x  |
| -----------------------------------------------------------------------------         |  Origin: selection start 0x10      |
| 00000000   89 50 4E 47 0D 0A 1A 0A  00 00 00 0D 49 48 44 52  ·PNG········IHDR     .Bm#|  -------------------------------   |
| 00000010  [00=00=02=80=00=00=01>E0 ]08*06 00 00 00 C4 15 E7  ················     :  ||  int8        0                     |
| 00000020   BA 00 00 00 09 70 48 59  73 00 00 0E C3 00 00 0E  ·····pHYs·······     #  ||  uint8       0                     |
| 00000030   C3 01 A8 F1 2B 6E 00 00  20 00 49 44 41 54 78 9C  ····+n·· ·IDATx·     #  ||  int16       0                     |
| 00000040   48 89 ED 9D*4B*6E DB 40  14 86 BF 31 08 D2 2C 8B  H···Kn·@···1··,·     #  ||  uint16      0                     |
| 00000050   41 42 43 20 DE AD BE EF  00 FF 7F 80 3C 3E 0A 09  ABC ········<>··     #h ||  int32       640                   |
| 00000060   E7 EE E7 61 5E F3 5F 30  E4 9B 48 2E 15 CA E7 50  ···a^·_0··H.···P     #  ||  uint32      640                   |
| 00000070   07 20 1E 12 61 7B 0F ED  A7 E1 64 77 96 FF 02 2B  · ··a{····dw···+     #  ||  int64       2748779069920         |
| 00000080   EA 8E D0 2A 82 A1 75 93  0F 23 37 CD 37 94 C5 22  ···*··u··#7·7··"     # c||  float32     8.968e-43             |
| 00000090   08 00 6D 6B 1A F0 C0 CB  D6 25 65 8A AC 2C 9F AA  ··mk·····%e··,··     o c||  float64     1.358e-311            |
| 000000A0   07 D1 3C 44 7E 33 05 1E  EE F9 5A 60 E5 61 43 D6  ··<D~3····Z`·aC·     o c||  binary      00000000              |
| 000000B0   C4 3B CA D7 6C 00 8A 9B  0A 6B 5F C9 33 15 4A 6D  ·;··l····k_·3·Jm     #  ||  char        ·                     |
| 000000C0   E2 84 04 A8 97 C5 25 26  2E 6A 7C 07 BC BE E8 41  ······%&.j|····A     #h ||  UTF-8       U+0000                |
| 000000D0   F7 45 C5 5D 4E 9F 74 7F  61 51 64 C6 F7 28 D7 18  ·E·]N·t·aQd··(··     #  ||  GUID        (needs 16 bytes)      |
| 000000E0   35 37 13 82 7A C8 83 D7  FB 96 59 23 40 74 F5 25  57··z·····Y#@t·%     #  ||  time_t(32)  1970-01-01 00:10:40   |
| 000000F0   8F 6C 68 08 23 89 D2 E4  7F 1E 17 5A 90 BC 43 2F  ·lh·#······Z··C/     #  ||  FILETIME    -                     |
| 00000100   B9 46 E6 A9 47 11 09 F3  B7 9F 11 0A 26 F6 22 9F  ·F··G·······&·"·     #  ||  IPv4        0.0.2.128             |
| 00000110   A3 45 25 26 E7 BC 16 42  AE B4 2B F2 27 D5 0F FF  ·E%&···B··+·'···     #  ||  RGBA        (0,0,2,128) [#]       |
| 00000120   07 C3 C2 06 24 29 2E 3B  83 D5 A9 C6 EA E1 EC 2A  ····$).;·······*     #  ||                                    |
| 00000130   0F 9E 2C F6 0B 75 39 FE  F8 82 05 BC 9A 49 67 56  ··,··u9······IgV     o  ||                                    |
| 00000140   AF E2 FF 7B A7 CF 80 65  DC 66 6D C4 70 A2 6B 45  ···{···e·fm·p·kE     #B ||                                    |
| 00000150   44 FE B3 14 20 8D 56 39  E6 F1 8C 6D D3 C3 FC A1  D··· ·V9···m····     #  ||                                    |
| 00000160   E7 A4 26 10 8E 15 8F B5  9E 09 45 CF E8 61 0C 88  ··&·······E··a··     #  ||                                    |
| 00000170   79 48 18 3B E4 37 BC 27  65 66 F3 83 5B 05 F1 12  yH·;·7·'ef··[···     #  ||                                    |
| 00000180   5B 73 8B B1 51 C9 72 2C  D2 C6 42 E6 E8 64 03 C0  [s··Q·r,··B··d··     #  ||                                    |
| 00000190   AF ED A7 68 32 3F 6D 7C  C7 2C 9E A4 86 08 B2 2A  ···h2?m|·,·····*     #  ||                                    |
| 000001A0   13 E1 AF D7 8C F9 0E 6F  20 DB 11 58 AB 47 F0 4C  ·······o ··X·G·L     #  ||                                    |
+----------------------------------------------------------------------------------------------------------------------------+
| Ofs 00000017 | Sel 00000010-00000017 | Len 8 | E0=224 | OVR | 18,747 B | CP1252 | RW | PNG IHDR 97% | Scan 41% [x]         |
+----------------------------------------------------------------------------------------------------------------------------+
```

Legend (top to bottom, left to right):

1. **Menu bar** — File, Edit, Search, View, Analysis, Tools, Window, Help (`MenuBuilder`; mnemonics `&File` … `&Help`; F10 or Alt focuses it; §5.7).
2. **Toolbar** (`ToolBar`, movable only via Settings → Toolbars, §5.8): New, Open, Save, Save As; separator; **row-width combobox** (default `16`, editable); Undo, Redo; Find, Go To; INS/OVR toggle; read-only lock; Classify. Default-visible set in §5.8.
3. **Tab bar** (`TabManager`, §5.9): one tab per document. Tab kind icon in brackets (`[F]` file, `[D]` block device, `[I]` disk image/container, `[P]` process memory, `[M]` system memory); `*` = modified marker (renders as `●`), `[L]` = read-only marker (renders as a lock glyph from the icon theme, name `object-locked`; text fallback `RO`); `[+]` = new-tab button. The active tab (2) carries the accent underline.
4. **Column ruler** (`ColumnRuler`): `Offset(h)` offset-column header (click toggles absolute/relative, §5.10), `00…0F` byte column numbers with the extra gap after column 7, `Text (CP1252)` text-column header (click opens the encoding menu).
5. **Offset column**: 8 hex digits (auto width, grows to 16 for > 4 GiB), colour role `offsetFg`.
6. **Hex column**: bytes in groups (here group 1, gap every 8). Row `00000010`: selection of 8 bytes `0x10–0x17` (IHDR width/height), caret `>` on `0x17` (active column = hex). The corresponding text cells are highlighted in the text column (inactive column draws an outline selection and an outline caret). Byte `0x19` (colour type) and `0x44–0x45` carry `*` = modified.
7. **Text column**: same bytes decoded as Windows-1252; `·` is the placeholder for non-printable bytes (configurable, §5.18).
8. **Minimap scrollbar** (`MinimapScrollBar`, 4 character cells wide in the mockup = 44 px in the real UI): column 1 entropy shade (`.` low … `#` high), column 2 `B` bookmark / `h` search hit, column 3 `m` modified / `c` classifier region, column 4 the viewport thumb (`#` thumb, `|` track). Details §5.11.
9. **Data Inspector** (docked right, `Dock_Inspector`): LE|BE toggle, origin = selection start (HxD), editable rows (double-click or F2 to edit; Enter writes through to the document as one undo step), here big-endian. Full type list in §5.14.
10. **Status bar** (`StatusBar`, §5.12): cursor offset, selection start–end, length, value under cursor, INS/OVR, source size, encoding, RW/RO state, classifier verdict for the cursor region (`PNG IHDR 97%`), task progress with cancel `[x]`.

### 5.3 Disk mode mockup

Opened via File ▸ Open Special ▸ Open Disk… (`/dev/nvme0n1`, 512 B logical / 4 KiB physical sectors). The **Disk** layout preset (§5.14) is active: Structure tree and Sector Navigator docked right (tabbed with the Data Inspector), Partition Map docked bottom (bar + table), read-only banner above the view, offset column in **LBA:offset** form (`L00000001+010` = LBA 1, byte 0x10; the toggle in the offset header switches to absolute byte offsets), **sector grid lines** drawn as a 1 px line (and `=====` labelled separators when `view/sectorGridLabels=true`) at every logical-sector boundary. Rows marked `... 29 more rows` are elided in this mockup only.

```text
+----------------------------------------------------------------------------------------------------------------------------+
| File  Edit  Search  View  Analysis  Tools  Window  Help                                                                    |
+----------------------------------------------------------------------------------------------------------------------------+
| [New][Open][Save][SaveAs] | Row width [16      v] | [Undo][Redo] | [Find][GoTo] | [INS] | [RO-lock] | Classify             |
+----------------------------------------------------------------------------------------------------------------------------+
| [F] logo.png   [D] /dev/nvme0n1 [L]   [I] disk.qcow2 [L]   [+]                                                             |
+----------------------------------------------------------------------------------------------------------------------------+
| (!) READ-ONLY  /dev/nvme0n1  Samsung SSD 980 1TB  logical 512 B / physical 4096 B      [ Unlock writing... ]               |
+----------------------------------------------------------------------------------------------------------------------------+
| LBA:off       00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F  Text (ASCII)             | Structure  gpt @ LBA 1       x  |
| ======================================================================================   | v gpt                           |
| ===== sector 1 (LBA 1, byte 0x200) =================================================     |   v header           @0x200     |
| L00000001+000   45 46 49 20 50 41 52 54  00 00 01 00 5C 00 00 00  EFI PART····\···       |       signature  "EFI PART"     |
| L00000001+010   A3 1E 9C 7B 00 00 00 00  01 00 00 00 00 00 00 00  ···{············       |       revision   1.0            |
| L00000001+020   AF 6D 70 74 00 00 00 00  22 00 00 00 00 00 00 00  ·mpt····"·······       |       header_crc 7B9C1EA3 OK    |
|  ... 29 more rows (+030..+1F0)                                                           |       current_lba 1             |
| ===== sector 2 (LBA 2, byte 0x400) =================================================     |       backup_lba  1953525167    |
| L00000002+000   28 73 2A C1 1F F8 D2 11  BA 4B 00 A0 C9 3E C9 3B  (s*······K···>·;       |       first_usable 34           |
| L00000002+010   7E 52 0B 3D 91 4C 6A 4F  8D 20 0E 75 1B C2 59 04  ~R·=·LjO· ·u··Y·       |       entries_lba 2             |
| L00000002+020   00 08 00 00 00 00 00 00  FF FF 0F 00 00 00 00 00  ················       |   v entries[128]     @0x400     |
|  ... 29 more rows (+030..+1F0)                                                           |     v [0] ESP                   |
| ===== sector 3 (LBA 3, byte 0x600) =================================================     |         type  EFI System        |
| L00000003+000   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  ················       |         first_lba 2048          |
| L00000003+010   00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  ················       |     > [1] root                  |
|                                                                                          |     > [2] swap                  |
|                                                                                          | ------------------------------- |
|                                                                                          | [Inspector] [Sector Navigator]  |
|                                                                                          | Sector  [ 1        ]  of        |
|                                                                                          |         1,953,525,168           |
|                                                                                          | Logical 512 B  Physical 4096 B  |
|                                                                                          | [|<] [<] [>] [>|]  [Go LBA...]  |
|                                                                                          | Offset in sector: 0x017         |
+----------------------------------------------------------------------------------------------------------------------------+
| Partition Map  GPT valid (header CRC OK, backup OK)   disk GUID 9F2C41A0-...-7D3E     [Open as tab] [Export...] [Jump]     |
| +-ESP 512M-+--root ext4  465.3 GiB ------------------------------------+--swap 16G--+--free 1 MiB--+  to 953,869 MiB       |
|  #  Name  Type                 FS     Start LBA    End LBA         Size       Flags     Status                             |
|  1  ESP   EFI System           vfat        2048    1050623      512 MiB     boot,esp   ok                                  |
|  2  root  Linux filesystem     ext4     1050624  976175103    465.3 GiB     -          ok (superblock valid)               |
|  3  swap  Linux swap           swap   976175104 1007599615       16 GiB     -          ok                                  |
+----------------------------------------------------------------------------------------------------------------------------+
| LBA 1 +000 (0x200) | Sel - | 45=E | RO | 931.5 GiB | ASCII | RO | GPT header 99% | Hash 12% [x]                            |
+----------------------------------------------------------------------------------------------------------------------------+
```

Disk-mode specifics:

- **Banner** (`QFrame#ReadOnlyBanner`, amber `warning` role, text + icon, never colour only): shown while `ByteSource::caps().writable == false` or the session is not unlocked. `[ Unlock writing… ]` opens the Disk Unlock dialog (§5.15). After unlock the banner turns red: "WRITE ENABLED for this session — /dev/nvme0n1" with `[ Lock again ]`.
- **Structure tree** (§5.14): GPT format def (`formats/disk/gpt.hnxfmt.yaml`) applied automatically from the sector-1 magic `EFI PART`; clicking a field selects its bytes, selecting bytes selects the field.
- **Sector Navigator** tab: sector spinbox (1-based LBA input, 0-based internally), total sectors, logical/physical sector size, first/prev/next/last, `[Go LBA…]` (also Ctrl+G with `sector:2048` or `lba:2048`), offset within sector, optional CHS display (legacy MBR only).
- **Partition Map** panel: bar (proportional, min segment 24 px, labelled when ≥ 80 px; colours by partition type from the 12-colour structure palette; free space hatched) + table; click a segment or row jumps the hex view to the partition's first byte; double-click or `[Open as tab]` opens a `SubrangeSource` tab (`[D]` icon, title `nvme0n1p2`).
- **Status bar** shows `LBA n +off` instead of a plain offset while the offset base is "sector".

### 5.4 Memory mode mockup

Opened via File ▸ Open Special ▸ Open Process… (Process Picker, §5.15). **Memory** layout preset: Memory Regions panel docked bottom, Data Inspector right, banner above the view. Offsets are virtual addresses (16 hex digits). Page `0x7F3A1C001000` is unreadable (`??` on a hatched background, text column `?`), page `0x7F3A1C001020` row is not yet loaded (`..` rendered as `··` in the real UI, repaints when the read completes).

```text
+----------------------------------------------------------------------------------------------------------------------------+
| File  Edit  Search  View  Analysis  Tools  Window  Help                                                                    |
+----------------------------------------------------------------------------------------------------------------------------+
| [New][Open][Save][SaveAs] | Row width [16      v] | [Undo][Redo] | [Find][GoTo] | [INS] | [RO-lock] | [Refresh F5]         |
+----------------------------------------------------------------------------------------------------------------------------+
| [F] a.out   [P] firefox (pid 4242) [L]   [M] /proc/kcore [L]   [+]                                                         |
+----------------------------------------------------------------------------------------------------------------------------+
| (!) ATTACHED pid 4242 firefox (starttime 91823) READ-ONLY  [ Unlock writing... ] [ Refresh F5 ] [ Snapshot to tab... ]     |
+----------------------------------------------------------------------------------------------------------------------------+
| Address(h)         00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F  Text (ASCII)        | Data Inspector      [LE|BE]  x  |
| --------------------------------------------------------------------------------------   | Origin: caret 0x7F3A1C000FD0    |
| 00007F3A1C000FD0   79 42 BD F2 21 06 F0 84  77 62 F0 F3 CB 4D 76 4D  yB··!···wb···MvM    | ------------------------------- |
| 00007F3A1C000FE0   C7 07 20 51 15 9A 0F 89  F2 C6 DA CA E3 44 BB 31  ·· Q·········D·1    | uint8      0x84                 |
| 00007F3A1C000FF0   12 45 FD 6F 84 DF 9A D7  C5 B3 D0 76 AC 0E 8F 53  ·E·o·······v···S    | uint32     0xD79ADF84           |
| 00007F3A1C001000   ?? ?? ?? ?? ?? ?? ?? ??  ?? ?? ?? ?? ?? ?? ?? ??  ????????????????    | uint64     ...                  |
| 00007F3A1C001010   ?? ?? ?? ?? ?? ?? ?? ??  ?? ?? ?? ?? ?? ?? ?? ??  ????????????????    | pointer?   (maps to libc.so.6)  |
| 00007F3A1C001020   .. .. .. .. .. .. .. ..  .. .. .. .. .. .. .. ..  ················    |                                 |
| 00007F3A1C001030   79 9A DF 84 9B AD 05 D4  A1 0A C0 44 1E AA EE B4  y··········D····    |                                 |
| 00007F3A1C001040   B4 8E FA 0B 1F 0A BD 80  E9 98 A3 5A BA 5E A0 BD  ···········Z·^··    |                                 |
+----------------------------------------------------------------------------------------------------------------------------+
| Memory Regions  pid 4242  1,284 regions  [Filter: ______]  [x] readable only  [ ] writable  [x] hide guard  [Refresh]      |
|  Start             End               Size      Perm  Offset    Dev    Inode  Backing / name          State                 |
|  00007F3A1BF00000  00007F3A1C000000  1 MiB     r-xp  00000000  fd:01  93412  /usr/lib/libc.so.6      ok                    |
|  00007F3A1C000000  00007F3A1C002000  8 KiB     rw-p  00000000  00:00  0      [anon]                  partial (4K ??)       |
|  00007F3A1C002000  00007F3A1C003000  4 KiB     ---p  00000000  00:00  0      [guard]                 unreadable            |
|  00007FFC8A1E5000  00007FFC8A206000  132 KiB   rw-p  00000000  00:00  0      [stack]                 ok                    |
|  FFFFFFFFFF600000  FFFFFFFFFF601000  4 KiB     --xp  00000000  00:00  0      [vsyscall]              unreadable            |
+----------------------------------------------------------------------------------------------------------------------------+
| 00007F3A1C000FF4 | Sel - | 1 B | 84 | RO | 1.2 GiB (mapped) | ASCII | RO | heap ptr table 71% | Refresh 100% [x]           |
+----------------------------------------------------------------------------------------------------------------------------+
```

Memory-mode specifics:

- **Banner**: "ATTACHED pid 4242 firefox (starttime 91823) — READ-ONLY". `[ Unlock writing… ]` (process-write polkit action, §5.15), `[ Refresh F5 ]` re-reads `/proc/<pid>/maps` and invalidates cached pages, `[ Snapshot to tab… ]` copies the readable regions to a `MemorySource` tab (sparse, regions as holes) or to a file. If the process exits, the tab turns grey with "Process ended" and stays viewable from cache.
- **Memory Regions panel** (§5.14): columns Start, End, Size, Perm, Offset, Dev, Inode, Backing/name, State; row click jumps; double-click selects the whole region; context menu: Select region, Copy range, Open region as tab, Dump region to file, Add annotation; filter box matches name/path/perm; check boxes hide guard/unreadable regions.
- Gaps between regions are "holes": the view shows a collapsed row `-- 0x7F3A1C003000 … 0x7FFC8A1E4FFF: unmapped (131,063 GiB) --`; arrow-key navigation jumps over holes (Ctrl+Down to next region).
- `F5` is Refresh in memory tabs (and Reload in file tabs when the file changed).

### 5.5 Classifier panel mockup

Panel `Dock_Classifier` shown undocked at 560 px width. Top: scope selector and `[Classify]` (Ctrl+Alt+Enter); then ranked candidates (up to 8) with confidence bars (`[####--]` = 0…1 in 16 segments, also printed as a percentage; the bar uses the accent colour above 0.75, neutral below); then evidence for the selected candidate with signed weights (`+` supports, `-` contradicts; tooltips name the detector id, e.g. `native.zlib_header`, `native.trial_inflate`, `det.example.hnxdet`); range estimate with provenance (`exact` = header/footer/length field, `est.` = heuristic); raw signals row; and the whole-file scan (`Analysis ▸ Scan whole file`) with a region list (`RegionMap`). Row buttons: `[Go]` navigate, `[Carve]` extract to new tab (default) or to file via the split-button menu. The status-bar verdict (§5.12) shows the top candidate for the cursor's region from the cached `RegionMap` when a scan exists, else from a fast 4 KiB-block classification around the caret.

```text
+-----------------------------------------------------------------------------------+
|Data Classifier                                                  [Scan]  [x]       |
+-----------------------------------------------------------------------------------+
|Scope: (o) Selection 0x0001A000-0x0001BFFF (8,192 B)   ( ) Caret block 4 KiB       |
|       [ Classify ]  [x] auto-update on selection change (250 ms debounce)         |
+-----------------------------------------------------------------------------------+
| #  Candidate                          Confidence                 Range            |
| 1  zlib / deflate stream              [##############--]  94%    0x1A000-0x1FA3F  |
| 2  PNG IDAT chunk payload             [############----]  81%    0x1A008-0x1FA3F  |
| 3  Compressed (generic, unknown)      [#######---------]  47%    0x1A000-0x1BFFF  |
| 4  Random / encrypted                 [####------------]  26%    0x1A000-0x1BFFF  |
| 5  Image pixel data (RGBA, w=640?)    [##--------------]  12%    0x1A000-0x1BFFF  |
+-----------------------------------------------------------------------------------+
|Evidence for #1                                         weight                     |
| + zlib header 78 9C valid (CMF/FLG check bits ok)          +0.45                  |
| + trial inflate (zlib-ng): 8,192 B in -> 41,226 B out, 0 errs +0.35               |
| + Shannon entropy 7.93 bits/byte, chi-square p = 0.38       +0.08                 |
| - Adler-32 trailer not in selection (stream continues)      -0.04                 |
| > Range: start 0x1A000 (exact, header)  end 0x1FA3F (est., via IDAT chunk length) |
|   [Go to start] [Select range] [Annotate] [Carve to tab] [Carve to file...]       |
+-----------------------------------------------------------------------------------+
|Signals  entropy 7.93 | chi2 p 0.38 | serial corr 0.002 | printable 37% | NUL 0.4% |
+-----------------------------------------------------------------------------------+
|Whole-file scan   [########--------] 41%  1.9 GB/s   [Stop]   Regions 23           |
| Start       End         Verdict                    Conf  Actions                  |
| 00000000    00000007    PNG signature              99%   [Go][Carve]              |
| 00000008    00000036    PNG IHDR/pHYs chunks       97%   [Go]                     |
| 0001A000    0001FA3F    zlib stream (IDAT)         94%   [Go][Carve]              |
| 00020010    000234FF    Embedded ELF (x86-64)       88%   [Go]                    |
| 00030000    0003FFFF    Random / encrypted         71%   [Go]                     |
+-----------------------------------------------------------------------------------+
```

### 5.6 Compare (side-by-side) mockup

Opened via Analysis ▸ Compare ▸ Compare Documents… (Compare Setup dialog, §5.15), M7. Two synchronized `HexView` instances share one scroll position (`compare/syncScroll=true`), row width auto-fit to half the window (8 in the mockup), identical offsets column, a 1-column **diff gutter** between them (`=` equal, `*` changed, `+` inserted in B, `-` deleted from B; an insertion renders as a hatched placeholder block on the other side so rows stay aligned) and the Diff panel docked bottom. Changed bytes use the `diffChanged` colour (also bold when `view/modifiedBold=true`), inserted `diffInserted`, deleted `diffDeleted`. B is editable unless opened read-only; A is read-only by default. `F7`/`Shift+F7` = next/previous difference; `Esc` returns focus to the hex view. The minimap of both panes gets a `diff` layer. Compare mode is a tab pair ("A <-> B") whose close button closes both views, not the documents.

```text
+----------------------------------------------------------------------------------------------------------------------------+
| File  Edit  Search  View  Analysis  Tools  Window  Help                                                                    |
+----------------------------------------------------------------------------------------------------------------------------+
| [New][Open][Save][SaveAs] | Row width [8       v] | [Prev diff][Next diff] | [x] sync scroll | Align [anchor v]            |
+----------------------------------------------------------------------------------------------------------------------------+
| [F] build_1.bin  <->  build_2.bin  (compare)   [+]                                                                         |
+----------------------------------------------------------------------------------------------------------------------------+
| A: build_1.bin (read-only)                  =  B: build_2.bin                                                              |
| Offset    00 01 02 03 04 05 06 07  Text     =  Offset    00 01 02 03 04 05 06 07  Text                                     |
+----------------------------------------------------------------------------------------------------------------------------+
| 00000000  7F 45 4C 46 02 01 01 00 ·ELF····  =  00000000  7F 45 4C 46 02 01 01 00 ·ELF····                                  |
| 00000008  00 00 00 00 00 00 00 00 ········  =  00000008  00 00 00 00 00 00 00 00 ········                                  |
| 00000010  03 00 3E 00 01 00 00 00 ··>·····  =  00000010  03 00 3E 00 01 00 00 00 ··>·····                                  |
| 00000018 *10 10 40 00 00 00 00 00 ··@·····  =  00000018 *20 10 40 00 00 00 00 00  ·@·····                                  |
| 00000020  40 00 00 00 00 00 00 00 @·······  =  00000020  40 00 00 00 00 00 00 00 @·······                                  |
| 00000028 *C8 11 00 00 00 00 00 00 ········  =  00000028 *D0 11 00 00 00 00 00 00 ········                                  |
| 00000030  00 00 00 00 40 00 38 00 ····@·8·  =  00000030  00 00 00 00 40 00 38 00 ····@·8·                                  |
| 00000038  0D 00 40 00 20 00 1F 00 ··@· ···  =  00000038  0D 00 40 00 20 00 1F 00 ··@· ···                                  |
| ------------------------------------------- =  -------------------------------------------                                 |
| --------  -- -- -- -- -- -- -- --            =  00000040 +90+90+90+90+90+90+90+90 ········                                 |
+----------------------------------------------------------------------------------------------------------------------------+
| Diff  17 differences: 12 changed, 3 inserted, 2 deleted   [<<] [< Prev]  3 of 17  [Next >] [>>]   [Export...]              |
|  #   A range              B range              Kind       Size      Preview (A -> B)                                       |
|  1   0x00000018-0x0000001B 0x00000018-0x0000001B changed    4 B      10 10 40 00 -> 20 10 40 00                            |
|  2   0x00000028-0x0000002F 0x00000028-0x0000002F changed    8 B      C8 11 00 ... -> D0 11 00 ...                          |
|  3   (hole) at 0x00000038 0x00000038-0x0000003F inserted   8 B      (none) -> 90 90 90 90 90 90 90 90                      |
+----------------------------------------------------------------------------------------------------------------------------+
| B: 0x00000038 | Sel 00000038-0000003F | Len 8 | 90 | OVR | A 18,432 B / B 18,440 B | ASCII | RW | Diff: anchored, 100%     |
+----------------------------------------------------------------------------------------------------------------------------+
```

### 5.7 Full menu tree

Rules: menus are built by `MenuBuilder` from `ActionRegistry` (id → text, icon, shortcut, menu path, keywords); `▸` marks a submenu; `—` = no default shortcut (still bindable and in the palette); **On** = milestone where the item becomes enabled (disabled + "Available in vX.Y" tooltip before that; `M1/M2` = first formats at M1, rest at M2). `<n>`, `<id>`, `<fmt>`, `<codec>` are parameter placeholders expanded into one registered action per value (e.g. `view.bytes_per_row.24`). Checkable items (`view.show_ruler`, `view.color.*`, `view.panels.*`, `edit.toggle_insert`) are `QAction::setCheckable` and persist per mode. Shortcuts marked **(HxD)** are HxD's; all others are HNxHex choices that avoid KDE/GNOME global shortcuts (§5.13).

**File** (mnemonic `&File`)

```text
Label                              Action id                        Shortcut               On
New                                file.new                         Ctrl+N (HxD)           M1
Open…                              file.open                        Ctrl+O (HxD)           M1
Open Special ▸
  Open Disk…                       file.open_special.disk           Ctrl+Shift+D           M5
  Open Disk Image…                 file.open_special.image          Ctrl+Shift+I           M5
  Open Process…                    file.open_special.process        Ctrl+Shift+M           M6
  Open System Memory…              file.open_special.system_memory  —                      M6
Open Recent ▸
  <recent files, max 15>           file.recent.<n>                  —                      M1
  Reopen Closed Tab                file.reopen_closed               Ctrl+Shift+T           M2
  Clear Recent List                file.recent.clear                —                      M1
Close                              file.close                       Ctrl+W, Ctrl+F4 (HxD)  M1
Close All                          file.close_all                   Ctrl+Shift+W           M1
Close Other Tabs                   file.close_others                —                      M1
Close Tabs to the Right            file.close_right                 —                      M1
-------------------------------------------------------------------------------------------------
Save                               file.save                        Ctrl+S (HxD)           M1
Save As…                           file.save_as                     Ctrl+Shift+S           M1
Save All                           file.save_all                    Ctrl+Alt+S             M1
Save Copy As…                      file.save_copy                   —                      M1
Save Selection As…                 file.save_selection              —                      M1
Reload from Disk                   file.reload                      F5                     M2
Read-only Mode (toggle)            file.toggle_readonly             —                      M1
Copy Full Path                     file.copy_path                   —                      M1
Show in File Manager               file.show_in_manager             —                      M1
Document Properties…               file.properties                  Alt+Return             M1
-------------------------------------------------------------------------------------------------
Import ▸
  Import <format> (16, see table)  file.import.<fmt>                —                      M2
Export ▸
  Export <format> (18, see table)  file.export.<fmt>                —                      M2
-------------------------------------------------------------------------------------------------
Quit                               file.quit                        Ctrl+Q                 M1
```

**Edit** (mnemonic `&Edit`)

```text
Label                                                                        Action id                     Shortcut                    On
Undo                                                                         edit.undo                     Ctrl+Z (HxD)                M1
Redo                                                                         edit.redo                     Ctrl+Y (HxD), Ctrl+Shift+Z  M1
---------------------------------------------------------------------------------------------------------------------------------------------
Cut                                                                          edit.cut                      Ctrl+X (HxD)                M1
Copy                                                                         edit.copy                     Ctrl+C (HxD)                M1
Copy As ▸
  Copy As…                                                                   edit.copy_as.dialog           Ctrl+Shift+C (HxD)          M1
  Copy as <format> (18, see table)                                           edit.copy_as.<fmt>            —                           M1/M2
Paste                                                                        edit.paste                    Ctrl+V (HxD)                M1
Paste Insert                                                                 edit.paste_insert             Ctrl+Shift+V                M1
Paste Special ▸
  Paste from <format> (16, see table)                                        edit.paste_as.<fmt>           —                           M1/M2
Delete                                                                       edit.delete                   Del (HxD)                   M1
---------------------------------------------------------------------------------------------------------------------------------------------
Select All                                                                   edit.select_all               Ctrl+A (HxD)                M1
Select Block…                                                                edit.select_block             Ctrl+E (HxD)                M1
Select None                                                                  edit.select_none              Ctrl+Shift+A                M1
Selection Mode ▸
  Linear                                                                     edit.selection_mode.linear    Ctrl+Shift+L                M1
  Block (rectangular)                                                        edit.selection_mode.block     Ctrl+Shift+K                M2
  Multiple                                                                   edit.selection_mode.multiple  Ctrl+Shift+E                M2
---------------------------------------------------------------------------------------------------------------------------------------------
Insert/Overwrite Mode                                                        edit.toggle_insert            Insert (HxD)                M1
Switch Column (Hex/Text)                                                     edit.switch_column            Tab (HxD)                   M1
Insert Bytes…                                                                edit.insert_bytes             Ctrl+I                      M1
Fill Selection…                                                              edit.fill                     Ctrl+L                      M2
Edit Bits…                                                                   edit.bit_editor               Ctrl+Shift+Y                M2
Operations ▸
  Fill with Zero                                                             edit.op.fill_zero             —                           M2
  Pattern Fill…                                                              edit.op.pattern_fill          —                           M2
  Invert (NOT)                                                               edit.op.invert                —                           M2
  XOR…                                                                       edit.op.xor                   —                           M2
  AND…                                                                       edit.op.and                   —                           M2
  OR…                                                                        edit.op.or                    —                           M2
  Add…                                                                       edit.op.add                   —                           M2
  Subtract…                                                                  edit.op.sub                   —                           M2
  Shift Left…                                                                edit.op.shl                   —                           M2
  Shift Right…                                                               edit.op.shr                   —                           M2
  Rotate Left…                                                               edit.op.rol                   —                           M2
  Rotate Right…                                                              edit.op.ror                   —                           M2
  Byte Swap 16-bit                                                           edit.op.swap16                —                           M2
  Byte Swap 32-bit                                                           edit.op.swap32                —                           M2
  Byte Swap 64-bit                                                           edit.op.swap64                —                           M2
  Reverse Bytes                                                              edit.op.reverse               —                           M2
  Encrypt…                                                                   edit.op.encrypt               —                           M4
  Decrypt…                                                                   edit.op.decrypt               —                           M4
  Compress ▸ zlib / gzip / zstd / lz4 / xz / bzip2 / brotli                  edit.op.compress.<codec>      —                           M4
  Decompress ▸ Auto-detect / zlib / gzip / zstd / lz4 / xz / bzip2 / brotli  edit.op.decompress.<codec>    —                           M4
```

**Search** (mnemonic `&Search`)

```text
Label                    Action id                    Shortcut              On
Find…                    search.find                  Ctrl+F (HxD)          M1
Find Next                search.find_next             F3 (HxD)              M1
Find Previous            search.find_prev             Shift+F3 (HxD)        M1
Find All                 search.find_all              Ctrl+Shift+F          M2
Find Next Selected       search.find_selected_next    Ctrl+F3               M2
Find Previous Selected   search.find_selected_prev    Ctrl+Shift+F3         M2
Replace…                 search.replace               Ctrl+R (HxD), Ctrl+H  M2
Replace Next             search.replace_next          —                     M2
Replace All              search.replace_all           Ctrl+Shift+R          M2
Clear Search Highlights  search.clear_hits            —                     M2
----------------------------------------------------------------------------------
Go To…                   search.goto                  Ctrl+G (HxD)          M1
Go To Sector/Address…    search.goto_location         Ctrl+Shift+G          M5
Go Back                  search.history_back          Alt+Left              M2
Go Forward               search.history_forward       Alt+Right             M2
Go To Start              search.goto_start            Ctrl+Home             M1
Go To End                search.goto_end              Ctrl+End              M1
Go To Selection Start    search.goto_selection_start  —                     M1
Go To Selection End      search.goto_selection_end    —                     M1
----------------------------------------------------------------------------------
Toggle Bookmark          search.bookmark_toggle       Ctrl+B                M2
Add Annotation…          search.annotation_add        Ctrl+Shift+B, Ctrl+K  M2
Next Bookmark            search.bookmark_next         F2                    M2
Previous Bookmark        search.bookmark_prev         Shift+F2              M2
Next Modified Byte       search.modified_next         F4                    M1
Previous Modified Byte   search.modified_prev         Shift+F4              M1
Next Region              search.region_next           Alt+Down              M4
Previous Region          search.region_prev           Alt+Up                M4
```

**View** (mnemonic `&View`)

```text
Label                                                                                              Action id                             Shortcut         On
Bytes per Row ▸
  8 / 16 / 24 / 32 / 48 / 64                                                                       view.bytes_per_row.<n>                —                M1
  Auto-fit to Window                                                                               view.bytes_per_row.auto               —                M1
  Custom…                                                                                          view.bytes_per_row.custom             —                M1
Group Size ▸
  1 / 2 / 4 / 8 bytes                                                                              view.group.<n>                        —                M1
  Extra Gap Every ▸ None / 4 / 8 / 16                                                              view.gap.<n>                          —                M1
Offset Base ▸
  Hexadecimal                                                                                      view.offset_base.hex                  —                M1
  Decimal                                                                                          view.offset_base.dec                  —                M1
  Octal                                                                                            view.offset_base.oct                  —                M1
  Sector (LBA + offset)                                                                            view.offset_base.sector               —                M5
Offset Digits ▸ Auto / 4 / 8 / 12 / 16                                                             view.offset_digits.<n>                —                M1
Show 0x Prefix                                                                                     view.offset_prefix                    —                M1
Relative Offsets ▸
  Off (absolute)                                                                                   view.offset_rel.off                   —                M2
  Relative to Selection Start                                                                      view.offset_rel.selection             —                M2
  Relative to Bookmark ▸ <bookmarks>                                                               view.offset_rel.bookmark.<id>         —                M2
Data Display ▸
  Hexadecimal                                                                                      view.display.hex                      —                M1
  Decimal                                                                                          view.display.dec                      —                M1
  Octal                                                                                            view.display.oct                      —                M1
  Binary                                                                                           view.display.bin                      —                M1
  Upper-case Hex                                                                                   view.case.upper                       —                M1
  Lower-case Hex                                                                                   view.case.lower                       —                M1
Text Encoding ▸
  ASCII                                                                                            view.encoding.ascii                   —                M1
  Latin-1 (ISO-8859-1)                                                                             view.encoding.latin1                  —                M1
  Windows-1252                                                                                     view.encoding.cp1252                  —                M1
  CP437 (DOS US)                                                                                   view.encoding.cp437                   —                M1
  CP850                                                                                            view.encoding.cp850                   —                M1
  ISO-8859-2 / -15                                                                                 view.encoding.iso8859_2 / iso8859_15  —                M1
  Windows-1250 / 1251                                                                              view.encoding.cp1250 / cp1251         —                M1
  KOI8-R                                                                                           view.encoding.koi8r                   —                M1
  UTF-8                                                                                            view.encoding.utf8                    —                M1
  UTF-16 LE                                                                                        view.encoding.utf16le                 —                M1
  UTF-16 BE                                                                                        view.encoding.utf16be                 —                M1
  UTF-32 LE                                                                                        view.encoding.utf32le                 —                M1
  UTF-32 BE                                                                                        view.encoding.utf32be                 —                M1
  EBCDIC CP037                                                                                     view.encoding.ebcdic_cp037            —                M1
  EBCDIC CP500                                                                                     view.encoding.ebcdic_cp500            —                M1
  Shift-JIS                                                                                        view.encoding.shift_jis               —                M2
  EUC-JP                                                                                           view.encoding.euc_jp                  —                M2
  EUC-KR                                                                                           view.encoding.euc_kr                  —                M2
  Big5                                                                                             view.encoding.big5                    —                M2
  GB18030                                                                                          view.encoding.gb18030                 —                M2
  More…                                                                                            view.encoding.more                    —                M2
Placeholder Glyph…                                                                                 view.placeholder                      —                M1
Colouring ▸
  Byte-class Colouring                                                                             view.color.byte_class                 —                M2
  Structure Colouring                                                                              view.color.structure                  —                M3
  Highlight Modified Bytes                                                                         view.color.modified                   —                M1
  Fade Modified by Age                                                                             view.color.modified_fade              —                M2
  Highlight Search Hits                                                                            view.color.hits                       —                M1
  Underline Bookmarks/Annotations                                                                  view.color.annotations                —                M2
Show Column Ruler                                                                                  view.show_ruler                       —                M1
Show Offset Column                                                                                 view.show_offsets                     —                M1
Show Text Column                                                                                   view.show_text                        —                M1
Show Sector Grid                                                                                   view.show_sector_grid                 —                M5
Minimap ▸
  Show Minimap                                                                                     view.minimap.show                     —                M2
  Layer: Entropy / Byte class / Bookmarks / Search hits / Modified / Classifier regions / Diff     view.minimap.layer.<name>             —                M2
Zoom In                                                                                            view.zoom_in                          Ctrl++ (Ctrl+=)  M1
Zoom Out                                                                                           view.zoom_out                         Ctrl+-           M1
Reset Zoom                                                                                         view.zoom_reset                       Ctrl+0           M1
Split View ▸
  Split Horizontally                                                                               view.split.horizontal                 —                M2
  Split Vertically                                                                                 view.split.vertical                   —                M2
  Close Split                                                                                      view.split.close                      —                M2
----------------------------------------------------------------------------------------------------------------------------------------------------------------
Panels ▸
  Data Inspector                                                                                   view.panels.inspector                 Ctrl+Alt+I       M1
  Structure / Format Tree                                                                          view.panels.structure                 Ctrl+Alt+R       M3
  Data Classifier                                                                                  view.panels.classifier                Ctrl+Alt+C       M4
  Bookmarks & Annotations                                                                          view.panels.bookmarks                 Ctrl+Alt+B       M2
  Search Results                                                                                   view.panels.search_results            Ctrl+Alt+F       M2
  Entropy / Visualization                                                                          view.panels.visual                    Ctrl+Alt+E       M4
  Hashes & Checksums                                                                               view.panels.hashes                    Ctrl+Alt+H       M4
  Disassembly                                                                                      view.panels.disasm                    Ctrl+Alt+A       M4
  Strings                                                                                          view.panels.strings                   Ctrl+Alt+G       M4
  Diff                                                                                             view.panels.diff                      Ctrl+Alt+X       M7
  Disk / Partition Map                                                                             view.panels.partitions                Ctrl+Alt+P       M5
  Sector Navigator                                                                                 view.panels.sector_nav                Ctrl+Alt+N       M5
  Memory Regions                                                                                   view.panels.memregions                Ctrl+Alt+M       M6
  Log / Console                                                                                    view.panels.log                       Ctrl+Alt+O       M1
  Edit History                                                                                     view.panels.history                   Ctrl+Alt+Y       M2
  Hide All Panels                                                                                  view.panels.hide_all                  Ctrl+Alt+0       M1
  Reset Panel Sizes                                                                                view.panels.reset_sizes               —                M1
Layout Presets ▸
  Default                                                                                          view.layout.default                   —                M1
  Disk                                                                                             view.layout.disk                      —                M5
  Memory                                                                                           view.layout.memory                    —                M6
  Analysis                                                                                         view.layout.analysis                  —                M4
  Compare                                                                                          view.layout.compare                   —                M7
  Save Current Layout…                                                                             view.layout.save                      —                M2
  Reset Layout of This Mode                                                                        view.layout.reset                     —                M1
Theme ▸ System / HNx Light / HNx Dark / High Contrast Light / High Contrast Dark / Nocturne Amber  view.theme.<id>                       —                M9
Show Toolbar                                                                                       view.show_toolbar                     —                M1
Show Status Bar                                                                                    view.show_statusbar                   —                M1
Show Tab Bar (auto-hide with 1 tab)                                                                view.show_tabbar                      —                M1
Full Screen                                                                                        view.fullscreen                       F11              M1
```

**Analysis** (mnemonic `&Analysis`)

```text
Label                                                                                  Action id                    Shortcut         On
Classify Selection                                                                     analysis.classify_selection  Ctrl+Alt+Return  M4
Classify at Cursor                                                                     analysis.classify_cursor     —                M4
Scan Whole File…                                                                       analysis.scan_file           —                M4
Carve Region ▸
  To New Tab                                                                           analysis.carve.tab           —                M4
  To File…                                                                             analysis.carve.file          —                M4
Apply Format ▸
  Auto-detect                                                                          analysis.format.auto         —                M3
  <detected / recent formats>                                                          analysis.format.apply.<id>   —                M3
  Choose Format…                                                                       analysis.format.choose       —                M3
  Remove Format                                                                        analysis.format.none         —                M3
  Reload Format                                                                        analysis.format.reload       —                M3
Hashes ▸
  Hash Selection                                                                       analysis.hashes.selection    —                M4
  Hash Whole File                                                                      analysis.hashes.file         —                M4
  Checksum Settings…                                                                   analysis.hashes.settings     —                M4
Strings ▸
  Extract Strings                                                                      analysis.strings.extract     —                M4
  Minimum Length / Encodings…                                                          analysis.strings.settings    —                M4
Entropy ▸
  Entropy Graph                                                                        analysis.visual.entropy      —                M4
  Byte Histogram                                                                       analysis.visual.histogram    —                M4
  Digram Plot                                                                          analysis.visual.digram       —                M7
  Trigram Plot                                                                         analysis.visual.trigram      —                M7
  Hilbert Map                                                                          analysis.visual.hilbert      —                M7
  Bitmap View…                                                                         analysis.visual.bitmap       —                M7
Disassemble ▸
  Disassemble Selection                                                                analysis.disasm.selection    —                M4
  Disassemble at Cursor                                                                analysis.disasm.cursor       —                M4
  Architecture ▸ x86-64 / x86-32 / ARM64 / ARM / Thumb / RISC-V 64 / RISC-V 32 / MIPS  analysis.disasm.arch.<id>    —                M4
YARA ▸
  Scan with Rules…                                                                     analysis.yara.scan           —                M7
  Manage Rule Sets…                                                                    analysis.yara.rules          —                M7
Compare ▸
  Compare Documents…                                                                   analysis.compare.documents   —                M7
  Compare Selections…                                                                  analysis.compare.regions     —                M7
  Next Difference                                                                      analysis.compare.next        F7               M7
  Previous Difference                                                                  analysis.compare.prev        Shift+F7         M7
  Swap A/B                                                                             analysis.compare.swap        —                M7
  Close Comparison                                                                     analysis.compare.close       —                M7
```

**Tools** (mnemonic `&Tools`)

```text
Label                         Action id                 Shortcut       On
Format Authoring ▸
  Open Formats Folder         tools.formats.open_dir    —              M3
  Reload Formats              tools.formats.reload      Ctrl+Shift+F5  M3
  Validate Current Format     tools.formats.validate    —              M3
  New Format from Template…   tools.formats.new         —              M3
  Import Kaitai .ksy…         tools.formats.import_ksy  —              M3
  Show Format Errors          tools.formats.errors      —              M3
Run Script…                   tools.run_script          —              M3
Split File…                   tools.split               —              M2
Join Files…                   tools.join                —              M2
Secure Wipe…                  tools.wipe                —              M2
Helper & Permissions Status…  tools.helper_status       —              M5
Clear Caches                  tools.clear_caches        —              M1
-----------------------------------------------------------------------------
Command Palette…              tools.command_palette     Ctrl+Shift+P   M2
Keyboard Shortcuts…           tools.shortcuts           —              M2
Settings…                     tools.settings            Ctrl+,         M1
```

**Window** (mnemonic `&Window`)

```text
Label                                    Action id                                     Shortcut                      On
New Window                               window.new                                    Ctrl+Shift+N                  M2
Move Tab to New Window                   window.move_tab_new                           —                             M2
Move Tab to ▸ <other windows>            window.move_tab_to.<n>                        —                             M2
Duplicate Tab (new view, same document)  window.duplicate_tab                          —                             M2
Pin / Unpin Tab                          window.tab_pin                                —                             M2
Next Tab                                 window.tab_next                               Ctrl+Tab                      M1
Previous Tab                             window.tab_prev                               Ctrl+Shift+Tab                M1
Move Tab Left / Right                    window.tab_move_left / window.tab_move_right  Ctrl+Shift+PageUp / PageDown  M1
Tab 1 … 8 / Last Tab                     window.tab.<n> / window.tab.last              Alt+1 … Alt+8 / Alt+9         M1
Tabs ▸ <open documents>                  window.tab_list.<n>                           —                             M1
---------------------------------------------------------------------------------------------------------------------------
Focus Next Panel                         window.focus_next                             F6                            M1
Focus Previous Panel                     window.focus_prev                             Shift+F6                      M1
Focus Hex View                           window.focus_hex                              Ctrl+Shift+H                  M1
Panels ▸ Focus <panel> (14 items)        window.focus.<panel>                          —                             M1
Float / Dock Current Panel               window.panel_float                            —                             M1
Close Current Panel                      window.panel_close                            Shift+Esc                     M1
```

**Help** (mnemonic `&Help`)

```text
Label                   Action id                Shortcut  On
User Guide              help.docs                F1        M1
Format Authoring Guide  help.format_guide        —         M3
Keyboard Reference      help.keyboard_reference  Shift+F1  M2
Welcome Tour            help.tour                —         M9
What's New              help.whats_new           —         M1
Report an Issue…        help.report_issue        —         M1
Open Log Folder         help.open_log_dir        —         M1
Licences & Credits      help.licenses            —         M1
About HNxHex            help.about               —         M1
About Qt                help.about_qt            —         M1
```

**Format tokens** shared by Copy As (`edit.copy_as.<fmt>`), Paste Special (`edit.paste_as.<fmt>`), Import (`file.import.<fmt>`) and Export (`file.export.<fmt>`); Copy As/Export apply to the selection (or the whole document when nothing is selected, with a size warning above 64 MiB):

| `<fmt>` | Format | Copy As | Paste Special / Import | Export | Notes |
|---|---|---|---|---|---|
| `raw` | Raw bytes | M1 | M1 | M2 | binary; clipboard MIME `application/octet-stream` |
| `hex_string` | Hex string | M1 | M1 | M2 | `4D 5A 90 00`, separator/case configurable |
| `c_array` | C / C++ array | M1 | M1 | M2 | `const unsigned char name[] = {0x4D, ...};`, wraps at N columns |
| `rust` | Rust array | M2 | M2 | M2 |  |
| `python` | Python bytes | M2 | M2 | M2 | `b"\x4d\x5a"` literal or `bytes([...])` |
| `go` | Go slice | M2 | M2 | M2 |  |
| `java` | Java array | M2 | M2 | M2 |  |
| `csharp` | C# array | M2 | M2 | M2 |  |
| `javascript` | JavaScript array | M2 | M2 | M2 |  |
| `pascal` | Pascal array | M2 | M2 | M2 | `array[0..n] of Byte = ($4D, ...)` |
| `base64` | Base64 | M2 | M2 | M2 | RFC 4648, optional line wrap 76 |
| `base32` | Base32 | M2 | M2 | M2 | RFC 4648 and hex alphabet |
| `ascii85` | Ascii85 | M2 | M2 | M2 | btoa/Adobe variant selectable |
| `intel_hex` | Intel HEX | M2 | M2 | M2 | record type 00/01/02/04, 16/32-byte records |
| `srecord` | Motorola S-record | M2 | M2 | M2 | S0/S1-S3/S7-S9 |
| `html` | HTML (coloured) | M2 | — | M2 | export-only; per-byte `<span>` with theme colours |
| `rtf` | RTF (coloured) | M2 | — | M2 | export-only; colour table from theme |
| `xxd` | xxd dump | M2 | M2 | M2 | `xxd -g1` compatible (and `-r` reversible) |

**Hex-view context menu** (right-click; also Menu key / Shift+F10): Cut, Copy, Copy As ▸ (hex string, C array, Rust, Python, base64, More… → dialog), Paste, Paste Insert, Delete, Select All, Select Block…; separator; Fill Selection…, Operations ▸; separator; Toggle Bookmark, Add Annotation…, Go To…, Find…; separator; Analysis ▸ (Classify Selection, Hash Selection, Disassemble Selection, Extract Strings, Carve Region ▸); Text Encoding ▸; separator; in disk tabs *Open Partition as Tab*, in process tabs *Select Region*. The text column menu additionally shows *Copy as Text*.

### 5.8 Toolbar contents

One `QToolBar` (`ToolBar`, object name `MainToolBar`), icon size 20 px (theme icons from the freedesktop icon theme, bundled fallback set `hnx-symbolic` in `packaging/desktop/icons`), `Qt::ToolButtonIconOnly` with tooltips "Name (Shortcut)". Items in order; **V** = visible by default:

| # | Item | Action id / control | V | Why |
|---|---|---|---|---|
| 1 | New | `file.new` | ✔ | HxD order (R2.2) |
| 2 | Open | `file.open` (split button: recent list) | ✔ | |
| 3 | Save | `file.save` | ✔ | |
| 4 | Save As | `file.save_as` | ✔ | |
| — | separator | | ✔ | |
| 5 | **Row-width combobox** | `view.bytes_per_row` — editable `QComboBox`, items `8, 16, 24, 32, 48, 64, Auto-fit to window`; default **16**; custom integer 1–1024 typed + Enter (invalid input reverts and flashes the field); width 7 digits; label "Bytes per row" for screen readers | ✔ | required (R2.2) |
| — | separator | | ✔ | |
| 6 | Undo / Redo | `edit.undo`, `edit.redo` (Undo has a drop-down of the last 20 steps → Edit History) | ✔ | universal |
| 7 | Find | `search.find` | ✔ | frequent |
| 8 | Go To | `search.goto` | ✔ | frequent |
| 9 | Insert/Overwrite toggle | `edit.toggle_insert` (text button "INS"/"OVR") | ✔ | mode must be visible (also in status bar) |
| 10 | Read-only lock | `file.toggle_readonly` — shows current state; unlocking a device/process goes through the unlock dialog | ✔ | safety state at a glance |
| 11 | Classify | `analysis.classify_selection` | ✔ from M4 | headline feature |
| 12 | Group size combo | `view.group` (1/2/4/8) | ✗ | HxD hides it in a menu; saves width |
| 13 | Offset base combo | `view.offset_base` (hex/dec/oct) | ✗ | rarely changed |
| 14 | Encoding selector | `view.encoding` (`QComboBox` of the common 12 + More…) | ✗ | status bar already shows/changes it |
| 15 | Data display combo | `view.display` | ✗ | |
| 16 | Bookmark toggle | `search.bookmark_toggle` | ✗ | |
| 17 | Back / Forward | `search.history_back/forward` | ✗ | keyboard Alt+Left/Right suffices |
| 18 | Hash Selection | `analysis.hashes.selection` | ✗ | |
| 19 | Scan Whole File | `analysis.scan_file` | ✗ | |
| 20 | Compare | `analysis.compare.documents` | ✗ | |
| 21 | Panels menu button | drop-down of `view.panels.*` | ✗ | |
| 22 | Command palette | `tools.command_palette` | ✗ | |

Customisation: Settings ▸ General ▸ Toolbar (§5.18) lists every action in a two-pane picker (available | shown, drag to reorder, add separators, "Reset"); stored as `toolbar/items=file.new,file.open,…` (ordered id list, `|` = separator, `combo:bytes_per_row` for controls) and `toolbar/iconSize`, `toolbar/labels` (`icon|text|beside`). Right-click on the toolbar opens the same picker. The row-width combobox and the first four items can be hidden but not deleted from the registry. Toolbar is not movable on Wayland by default (`toolbar/movable=false`) because floating tool bars create extra toplevels.

### 5.9 Tab bar behaviour

Widget: `TabManager` wrapping a `QTabBar` (document mode, `setMovable(true)`, `setTabsClosable(true)`, `setElideMode(Qt::ElideMiddle)`, `setUsesScrollButtons(true)`); hidden when only one document is open and `ui/autoHideTabBar=true`.

- **Title** = file name (disambiguated with the parent directory when two tabs share a name: `logo.png — art/` and `logo.png — build/`); prefix = kind icon; suffix = markers: modified `●` (U+25CF; ASCII fallback `*`), read-only lock icon (`object-locked`; fallback `[RO]`), external-change warning `⚠` (file changed on disk, §5.15 External Change dialog), busy spinner while a save runs. Markers are also in the accessible name ("logo.png, modified, read-only").
- **Tooltip** (HTML, 2–4 lines): full canonical path or source description (`/dev/nvme0n1 — Samsung SSD 980 1TB, 931.5 GiB`, `pid 4242 firefox, 1,284 regions`, `disk.qcow2 → virtual disk 20 GiB`), size, encoding, last saved time, format detected.
- **Kinds and icons**: file `text-x-generic-symbolic` `[F]`, block device `drive-harddisk-symbolic` `[D]`, disk image/container `media-optical-symbolic`→`drive-removable-media-symbolic` `[I]`, process `utilities-system-monitor-symbolic` `[P]`, system memory `media-flash-symbolic` `[M]`, compare pair `view-dual-symbolic`, new unsaved buffer `document-new-symbolic`.
- **Reorder**: drag within the bar; Ctrl+Shift+PageUp/PageDown. **Close**: close button, middle-click (`MiddleButton` release over the tab), Ctrl+W; closing a modified tab asks Save / Discard / Cancel (default Cancel); middle-click on a modified tab asks too. **New**: `[+]` button, double-click on empty bar area = New, Ctrl+N.
- **Detach**: dragging a tab out of the bar by > 24 px starts a drag that creates a new top-level `MainWindow` using **xdg-toplevel-drag** (Qt ≥ 6.8, KWin and Mutter; the new window follows the pointer; compositors without the protocol fall back to creating the window at drop time at a compositor-chosen position). **Always available without a drag**: context menu *Move Tab to New Window* (`window.move_tab_new`) and *Move Tab to ▸ <window>*. The document, undo stack and background tasks move intact (the `Document` is owned by `DocumentRegistry`, not by the window). Dropping a tab onto another window's tab bar attaches it there (`application/x-hnxhex-tab` MIME carrying `DocumentId`). Closing the last tab closes the window; closing the last window quits (except when a save is running).
- **Context menu**: Close, Close Others, Close to the Right, Close All; Save, Save As…; Reload from Disk; Move Tab to New Window, Move Tab to ▸; Duplicate Tab; Copy Full Path (`QClipboard`, also primary selection); Show in File Manager (`org.freedesktop.FileManager1.ShowItems` over D-Bus; hidden for devices/processes); Properties…; Pin Tab (pinned tabs sit left, show icon only, no close button).
- **Overflow**: scroll buttons plus a "All tabs" drop-down ; Ctrl+Tab cycles in most-recently-used order with a popup list while Ctrl is held (`ui/tabSwitcherMRU=true`; false = plain left/right order).
- **Drop**: dropping files on the tab bar opens them in new tabs; dropping on the hex view opens a tab too (§5.19).
- **Session**: open tabs (paths/identities, caret, scroll, view settings) are restored from `$XDG_STATE_HOME/hnxhex/session.json` (D5) when `general/restoreSession=true`; unsaved edits are not restored (a recovery journal is a post-1.0 item).


### 5.10 Hex view specification

`HexView` (`src/ui/hexview`) is one `QAbstractScrollArea`-free custom widget: `ViewLayout` turns (Snapshot, scroll row `u64`, viewport size, settings) into a `FrameModel` (visible rows → cells with byte value, state, colour role flags); a `Renderer` paints it (D10). Geometry is in integer **device pixels**: one *cell* = advance of `0` in the data font (rounded to a whole device pixel); row height = font line height + 2 px.

**Row anatomy** (left → right): `gutter` (12 px; bookmark/annotation/structure markers) | `offset column` | 2-cell gap | `hex column` | 2-cell gap | `text column` | 2-cell gap | minimap/scrollbar (separate widget). Each hex byte = 2 digit cells + 1 gap cell; extra gap of 1 cell after every `view/extraGapEvery` bytes (default 8; 0 = none); text column = 1 cell per byte. Hex/dec/oct/bin digit cells per byte: 2 / 3 / 3 / 8.

**Column ruler** (`ColumnRuler`, 1 row high, pinned above the scrolled area): the column index of each byte in the current base (hex `00 01 … 0F`; decimal/octal/binary use the same index in that base), group/extra gaps mirrored, text-column header shows the encoding name; the ruler column under the caret is accent-underlined and bold; hover shows a tooltip with the byte index and `+offset` of the row start; click on a ruler cell selects that column in the visible rows (block selection of one column); click on the offset header changes the offset mode (below); click on the text header opens the encoding menu. Visibility: `view/showRuler=true`.

**Offset column**
- Bases: hex (default), decimal, octal (`view/offsetBase=hex|dec|oct|sector`); case follows `view/hexUpper`.
- Digits: `view/offsetDigits=auto|4|6|8|10|12|14|16`; *auto* = 8 for sources < 4 GiB, 12 for < 16 TiB, 16 for process/system memory with 48-bit addresses; grows automatically when a value does not fit; right-aligned, zero-padded (`view/offsetZeroPad=true`; false = space-padded).
- `0x` prefix: `view/offsetPrefix=false` (HxD shows none).
- Relative mode: clicking the **Offset** header cycles *absolute → relative to selection start → relative to nearest-preceding bookmark → absolute*; header shows `Offset(h)`, `Δsel(h)` or `Δbm:<name>(h)`; rows display signed distance from the base (`-00000020`, `+00000010`); `view.offset_rel.*` actions set a mode directly; the base follows the selection live. Status bar and Go To keep using absolute offsets.
- Disk mode: `LBA:off` form `L<lba, decimal, 8 digits>+<offset in sector, hex, 3 digits>` (`view/offsetBase=sector`, sector size from `ByteSource::caps().logicalSector`, override in Disk settings).

**Hex column**
- Group size `view/groupSize=1|2|4|8` (bytes; multi-byte groups are shown as one unit separated by 1 cell; with group > 1 and little-endian display option `view/groupLE=false` bytes within a group may be shown reversed, like `hexdump -x`; the reversed display is visual only).
- Display base per byte: hex / decimal (000–255) / octal (000–377) / binary (8 digits) (`view/dataBase=hex|dec|oct|bin`, `view.display.*`), upper/lower case (`view/hexUpper=true`, HxD default upper).
- Bytes per row `view/bytesPerRow` (default 16; 1–1024; `0` = auto-fit; auto-fit picks the largest multiple of `max(groupSize, 4)` that fits, min 4, recomputed on resize, minimum update interval 50 ms).

**Text column**
- Encodings (`view/encoding`, spine D12): ASCII, Latin-1, Windows-1252 (default for single-byte), CP437, CP850, ISO-8859-x, Windows-125x, KOI8-R, UTF-8, UTF-16 LE/BE, UTF-32 LE/BE, EBCDIC CP037/CP500, Shift-JIS, EUC-JP, EUC-KR, Big5, GB18030 (ICU). Default is `cp1252` (HxD's "Windows (ANSI)").
- Placeholder glyph for non-printable/undefined bytes: `view/placeholder=·` (U+00B7); alternatives offered: `.`, `░`, `_`, `␀`-style control pictures, or a custom single character; rendered in `placeholderFg` (dimmed).
- **Multi-byte rendering**: `ViewLayout` asks the active `Codec` for a `CellGlyph` per byte (lead / continuation / invalid, spine D12). A character of n bytes is drawn as **one glyph centred across its n cells** (`text/multiByte=span`, default) with a 1 px connector under continuation cells; alternative `lead` draws the glyph in the lead cell and a dim `‥` in continuation cells. Wide (East Asian Wide/Fullwidth) glyphs are scaled to the span. A character that crosses a row end is drawn in full on the first row (spanning the remaining cells, clipped at the column edge with a `›` mark) and its continuation cells in the next row show the glyph dimmed with a leading `‹`. Decoder context: rows start decoding at a *sync point* found by looking back ≤ 4 bytes (UTF-8: skip continuation bytes; UTF-16/32: alignment relative to offset 0, adjustable by `view/textAlign=0..3` bytes, command *Shift Text Alignment* in the encoding menu; Shift-JIS/GB18030/Big5: ICU resync). Invalid sequences: each offending byte uses the placeholder in `invalidFg`. Bidirectional/RTL text is drawn left-to-right per cell (no reordering); combining marks occupy their own byte cells.
- Typing in the text column encodes input (including IME commits, §5.19) with the active encoding; characters not representable in the encoding are rejected with a status message.

**Carets and selection**
- Active column: caret = *block* over the byte in overwrite mode, 2 px vertical bar at the left edge of the byte in insert mode (`view/caretStyle=auto|block|bar`); in the hex column an underline marks the pending nibble. Blink follows `QStyleHints::cursorFlashTime()` (0 = steady); steady while a drag is in progress.
- Inactive column: 1 px **outline** rectangle caret (accent colour, non-blinking) at the same byte (R2.8).
- Selection (R2.8): active column `selection` fill; the same bytes in the other column get `selectionInactive` (outline + 25 % fill); selection text uses `selectionFg`; gaps between selected bytes in a row are filled too (continuous band). Block/multiple selections draw each range identically.

**Colour layers** (painted in this order; later layers win per property)
1. `background` / optional `altRow` (every second row, `view/altRows=false`).
2. Structure tint (`structureTint[0..11]`, 28 % alpha over background) for bytes inside parsed fields of the applied format, synchronised with the Structure panel (hover/selection both ways; tint index = `hash(field path) % 12`, so a field keeps its colour across edits; legend swatch in the tree). Toggle `view.color.structure`.
3. Byte-class foreground colouring (off by default, `view.color.byte_class`; hexyl classes): **NUL** `byteNul`, **printable ASCII** `bytePrintable`, **ASCII whitespace** `byteWhitespace`, **other ASCII control** `byteControl`, **high-bit (≥ 0x80)** `byteHigh`. Defaults (HNx Light / HNx Dark): NUL `#9AA0A6`/`#6E7681`, printable `#00798C`/`#4DD0E1`, whitespace `#2E7D32`/`#81C784`, control `#B0399B`/`#E58FD6`, high `#B26A00`/`#FFB74D` (≥ 4.5:1 on the theme background).
4. Search-hit background `hit` (amber, 40 % alpha; current hit additionally a 2 px `hitCurrent` outline).
5. Selection fill (above) and caret.
6. **Modified bytes** (HxD): foreground `modified` (HNx Light `#C62828`, Dark `#FF6B6B`); optional `view/modifiedBold=false` and `view/modifiedUnderline=false` (both recommended for colour-blind users, §5.17). Fade `view/modifiedFade=off|age4`: colour = `lerp(fg, modified, t)` with t = 1.0 / 0.75 / 0.5 / 0.3 for edits of the last 1 / ≤ 5 / ≤ 25 / older undo steps (based on `Piece.editSeq`). `view/modifiedSince=save` (default: highlight clears after a successful save, HxD) or `open`.
7. Bookmarks/annotations (R4.4): gutter marker (6 × 6 px diamond in the item's colour) on the first visible row of the range plus a 2 px underline in that colour under the covered bytes in both columns (overlaps stack up to 3 lines); tooltip shows name, type and first comment line; Ctrl+click on a marker opens the Bookmarks panel entry.
8. Special states: **unreadable** bytes (`ReadResult.unreadable`, holes, EIO pages) show `??` in the hex column and `?` in the text column on a hatched background (45°, `hatch` role, 1 px lines every 4 px) and cannot be edited; **pending** bytes (page not yet in `PageCache`) show `··` dimmed and repaint when filled (the UI never blocks, R10.2); **past end of source** cells are blank.
9. **Grid lines**: disk mode draws a 1 px `gridLine` above every row that contains a logical-sector boundary (a vertical 1 px tick at the exact byte if the boundary falls inside a row), partition starts get a 2 px `gridLinePartition` line; memory mode draws region boundaries (2 px) and optional 4 KiB page lines (`view/pageGrid=true`). Labels `===== sector n =====` when `view/sectorGridLabels=true` (default false). Holes in process memory collapse to one summary row (§5.4).

**Mouse**

| Input | Effect |
|---|---|
| Left click | place caret (column under pointer becomes active); in hex column the nearer nibble is pending |
| Shift+click / Shift+drag | extend selection from the anchor |
| Left drag | linear selection, autoscroll at edges (speed ∝ distance, max 60 rows/s) |
| Alt+drag | **block (rectangular) selection** (`view/blockSelectModifier=alt|ctrl_shift`); KWin/Mutter use Alt+drag to move windows, so the default on a detected compositor window-move conflict is `ctrl_shift` (Ctrl+Shift+drag); `edit.selection_mode.block` always works |
| Ctrl+click / Ctrl+drag | add another range to a multiple selection (M2) |
| Double-click | select the field (applied format) else the group/word (hex: group; text: run of printable characters) |
| Triple-click | select the row |
| Click on offset column | select the row; Shift+click extends rows |
| Click on gutter marker | open bookmark/annotation in panel |
| Wheel | `view/wheelRows=3` rows per notch (honours `QStyleHints::wheelScrollLines`), pixel-precise on touchpads, kinetic scrolling off |
| Alt+wheel / PageUp,PageDown | one page |
| Ctrl+wheel | zoom font ±1 pt (`view.zoom_in/out`) |
| Middle-click | autoscroll; with `view/middleClickPaste=true` pastes the primary selection as hex string |
| Right-click | context menu (§5.7); right-click inside selection keeps it |
| Drag selection out | starts DnD (§5.19) |
| Hover | tooltip: offset, field path, annotation, value at caret type; 400 ms delay |

**Keyboard navigation** (HxD keys, full list also in §5.13)

| Keys | Effect |
|---|---|
| ← → ↑ ↓ | move caret by byte / row (hex column in OVR: nibble-aware only while typing) |
| Shift+arrows | extend selection |
| Ctrl+← / Ctrl+→ | previous / next group (or text word in text column) |
| Home / End | row start / row end; Ctrl+Home / Ctrl+End = file start / end |
| PgUp / PgDn | one page; Ctrl+PgUp / Ctrl+PgDn = previous / next sector (disk) or 4 KiB (others) |
| Ctrl+↑ / Ctrl+↓ | scroll one row without moving the caret |
| Tab / Shift+Tab | switch active column hex ↔ text |
| Hex digits (hex column) | OVR: replace nibble-wise; INS: insert a byte after the second digit (first digit shown as pending `X_`) |
| Printable chars (text column) | encode with active encoding and write |
| Insert | toggle INS/OVR |
| Del | delete selection or byte at caret (disabled with message when the source is not resizable: devices, process memory) |
| Backspace | INS: delete previous byte; OVR: move left |
| Esc | collapse multi-selection → single; clear transient popovers |
| Ctrl+A / Ctrl+E | select all / select block dialog (HxD) |
| Alt+Enter | document properties |
| Menu / Shift+F10 | context menu at caret |

### 5.11 Minimap scrollbar

`MinimapScrollBar` replaces the vertical scroll bar (D10: `QScrollBar` is `int`-limited, the view's position is a `uint64_t` row index). Width `minimap/width=44` px (range 24–96, 0 = classic 14 px bar without layers), full height of the hex area, drawn on its own cached `QImage` (device-pixel sized, redrawn only on layer-data change).

**Layers** (4 lanes of equal width; each toggleable via `view.minimap.layer.<name>` and `minimap/layers=entropy,class,marks,regions`):

| Lane | Layer | Data source | Rendering |
|---|---|---|---|
| 1 | `entropy` | `EntropyProfile` (Shannon, 0–8 bits/B) per bucket | 8-step sequential luminance ramp of `minimapEntropy`; low = background, high = full colour |
| 2 | `class` | dominant hexyl byte class per bucket (`BlockStats`) | `byteNul/printable/whitespace/control/high` colours, one colour per bucket |
| 3 | `marks` | bookmarks (3 px tick, bookmark colour), search hits (2 px tick `hit`, merged when < 2 px apart), **modified regions** (`modified`, exact from `PieceTree`) | ticks drawn full lane width; modified as a solid bar |
| 4 | `regions` | classifier `RegionMap` (M4) and diff (M7) | colour by verdict family: compressed `#7E57C2`, code `#26A69A`, text `#66BB6A`, image/media `#FFA726`, random/encrypted `#EF5350`, zero/erased `#90A4AE`, structure/header `#42A5F5`; diffs `diffChanged/Inserted/Deleted` |

Viewport thumb: translucent accent rectangle with 1 px border across all lanes, minimum height 8 px.

**64-bit mapping.** Let `rows = ceil(size / bytesPerRow)` (`u64`), `H` = widget height in device px, `visible` = rows on screen. Pixel of row `r`: `y = floor(r · H / rows)` computed with `unsigned __int128`; inverse `r = floor(y · rows / H)`; thumb top `= floor(scrollRow · H / rows)`, thumb height `= max(8, ceil(visible · H / rows))`. When `rows ≤ H` each row maps to ≥ 1 px (no bucketing). Bucket data are aggregated from `RegionMap`-style blocks (spine H: block = max(64 KiB, size/1 M), ≤ 1 M blocks) into `H` buckets; the first paint uses 4 KiB samples (≤ `H` reads, ≤ 50 ms budget) and is refined by a background task, so opening a 100 GiB file shows a usable minimap within the 100 ms first-page budget without blocking (placeholder lanes are flat grey until data arrive).

**Interaction.** Click on track: jump so the clicked position is **centred** (`minimap/clickCenters=true`; false = page toward click); Shift+click: page toward click; drag on thumb: relative drag (pointer delta · rows/H, Shift = 10× finer); drag elsewhere: absolute scrubbing; wheel = same as hex view; hover (400 ms): tooltip with offset range of the pixel, entropy, dominant class, region verdict, bookmarks/hits in the bucket; double-click on a marker tick: go to that item; Alt+click: set a temporary "peek" (hex view scrolls while Alt is held, returns on release). Keyboard: focusable; ↑/↓ = row, PgUp/PgDn = page, Home/End = ends. Accessible: role `ScrollBar`, value = scroll row, text = "offset 0x… of 0x…".

### 5.12 Status bar fields

`StatusBar` (`QStatusBar`, fixed 1-line height, tabular numerals, permanent widgets separated by 1 px hairlines; every field is a flat `QToolButton`-style label with an accessible name). Order (left → right) — field, format, click action:

| # | Field | Format (examples) | Click / right-click |
|---|---|---|---|
| 0 | Transient message (left, stretch 0, 4 s) | `Copied 8 bytes`, `Search: no match` | — |
| 1 | **Offset** (cursor) | `Offset: 00000017` in the current offset base; hex also `0x…` in tooltip; disk: `LBA 1 +017`; relative modes show absolute here | click → Go To popover prefilled with the offset; right-click → base menu (hex/dec/oct/sector) |
| 2 | **Selection** start–end | `Sel: 00000010–00000017` (inclusive end; `Sel: —` when empty; `Sel: 3 ranges` in multiple mode) | click → Select Block dialog (`edit.select_block`); right-click → copy range text |
| 3 | **Length** | `Len: 8` ↔ `Len: 0x8` | click toggles dec/hex; right-click → Copy |
| 4 | **Value under cursor** | `E0 = 224` (hex, decimal; tooltip adds binary, signed, char in encoding) | click → focuses Data Inspector |
| 5 | **Mode** | `OVR` / `INS` (bold) | click → `edit.toggle_insert` |
| 6 | **Size** | `18,747 B`; `931.5 GiB (1,953,525,168 sectors)` for disks; `1.2 GiB mapped` for processes | click cycles B ↔ KiB/MiB/GiB ↔ hex bytes; tooltip shows exact size and caps |
| 7 | **Encoding** | `Windows-1252` | click → encoding menu (`view.encoding.*`) |
| 8 | **Access** | lock icon + `RW` / `RO` (`RO` amber) | click → `file.toggle_readonly` (device/process: unlock dialog) |
| 9 | **Classifier verdict** | `PNG IHDR 97%` or `zlib stream 94%` (cursor region; `—` when none; grey spinner while computing) | click → open Classifier panel at the candidate; right-click → Scan whole file |
| 10 | **Tasks** (stretch) | `Scan 41% ▮▮▮▯▯` progress bar (120 px) + label + `[x]` cancel; ≥ 2 tasks: `3 tasks` button | click label → Tasks popover (per-task name, %, speed, ETA, `[x]`, `[Show results]`); `[x]` calls `stop_source.request_stop()` |

Rules: fields update at ≤ 10 Hz (matches `Progress` polling), never block on I/O (value under cursor comes from the cached frame); the status bar collapses fields right-to-left below 900 px width (Task area and Offset are never hidden); in compare tabs fields 1–5 refer to the focused side and are prefixed `A:`/`B:`.


### 5.13 Keyboard shortcut table

Storage and rebinding: `ShortcutMap` (`src/ui/actions`) loads defaults from `ActionIds.hpp`, overlays `[shortcuts]` from `hnxhex.conf` (`shortcuts/edit.copy_as.dialog=Ctrl+Shift+C;Ctrl+Alt+C`; `;` separates alternatives, empty value = unbound). Settings ▸ Keyboard shortcuts (and Tools ▸ Keyboard Shortcuts…) offers search, per-action capture field, conflict detection across all actions (shows the other action, offers Swap/Reassign/Cancel), reset per action/all, import/export `.hnxkeys` (JSON `{id: [seq,…]}`), and presets *HNxHex (default)*, *HxD strict* (only the (HxD) bindings), *KDE standard* (`QKeySequence::StandardKey`). All shortcuts are application/window-local `QAction` shortcuts; HNxHex registers **no global shortcuts** (Wayland has none without the GlobalShortcuts portal, which is out of scope).

**Conflict policy with desktop shortcuts.** Defaults avoid: KDE/GNOME `Ctrl+Alt+T`, `Ctrl+Alt+L`, `Ctrl+Alt+Del`, `Ctrl+Alt+Arrow`, `Ctrl+Alt+F1…F12` (VT switch), `Ctrl+F1…F4`, `Alt+Tab`, `Alt+F1/F2/F4`, `Alt+Space`, `Meta+…`, `Print`; window-manager `Alt+drag` (see §5.10). `ShortcutMap::validate()` rejects those sequences in the UI with an explanation, and logs (not rejects) sequences that collide with known per-desktop bindings detected via `XDG_CURRENT_DESKTOP`. Shortcuts are stored as `QKeySequence::PortableText`, so `Ctrl+,` and `Ctrl++` follow the user's layout; where a layout makes a key awkward an alternative is provided (`Ctrl+=` for zoom in). **(HxD)** marks bindings that are HxD's; decisions: `Ctrl+T` = alias of New (browser habit), `Ctrl+K` = alias of Add Annotation, `F5` = Reload/Refresh (file: reload from disk; process: re-read maps and pages).

| Action | Action id | Default | Alternative |
|---|---|---|---|
| New | `file.new` | Ctrl+N (HxD) | Ctrl+T |
| Open | `file.open` | Ctrl+O (HxD) | |
| Open Disk | `file.open_special.disk` | Ctrl+Shift+D | |
| Open Disk Image | `file.open_special.image` | Ctrl+Shift+I | |
| Open Process | `file.open_special.process` | Ctrl+Shift+M | |
| Save | `file.save` | Ctrl+S (HxD) | |
| Save As | `file.save_as` | Ctrl+Shift+S | |
| Save All | `file.save_all` | Ctrl+Alt+S | |
| Close tab | `file.close` | Ctrl+W | Ctrl+F4 (HxD) |
| Close all tabs | `file.close_all` | Ctrl+Shift+W | |
| Reopen closed tab | `file.reopen_closed` | Ctrl+Shift+T | |
| Reload / Refresh | `file.reload` | F5 | |
| Document properties | `file.properties` | Alt+Return | |
| Quit | `file.quit` | Ctrl+Q | |
| Undo | `edit.undo` | Ctrl+Z (HxD) | |
| Redo | `edit.redo` | Ctrl+Y (HxD) | Ctrl+Shift+Z |
| Cut | `edit.cut` | Ctrl+X (HxD) | Shift+Del |
| Copy | `edit.copy` | Ctrl+C (HxD) | Ctrl+Ins |
| Copy As… | `edit.copy_as.dialog` | Ctrl+Shift+C (HxD) | |
| Paste (write per mode) | `edit.paste` | Ctrl+V (HxD) | Shift+Ins |
| Paste Insert | `edit.paste_insert` | Ctrl+Shift+V | |
| Delete | `edit.delete` | Del (HxD) | |
| Select All | `edit.select_all` | Ctrl+A (HxD) | |
| Select Block… | `edit.select_block` | Ctrl+E (HxD) | |
| Select None | `edit.select_none` | Ctrl+Shift+A | |
| Toggle Insert/Overwrite | `edit.toggle_insert` | Insert (HxD) | |
| Switch hex/text column | `edit.switch_column` | Tab (HxD) | Shift+Tab |
| Insert Bytes… | `edit.insert_bytes` | Ctrl+I | |
| Fill Selection… | `edit.fill` | Ctrl+L | |
| Edit Bits… | `edit.bit_editor` | Ctrl+Shift+Y | |
| Linear / Block / Multiple selection | `edit.selection_mode.*` | Ctrl+Shift+L / K / E | |
| Find | `search.find` | Ctrl+F (HxD) | |
| Find Next | `search.find_next` | F3 (HxD) | |
| Find Previous | `search.find_prev` | Shift+F3 (HxD) | |
| Find All | `search.find_all` | Ctrl+Shift+F | |
| Find Next / Previous Selected | `search.find_selected_next/prev` | Ctrl+F3 / Ctrl+Shift+F3 | |
| Replace | `search.replace` | Ctrl+R (HxD) | Ctrl+H |
| Replace All | `search.replace_all` | Ctrl+Shift+R | |
| Go To | `search.goto` | Ctrl+G (HxD) | |
| Go To Sector/Address | `search.goto_location` | Ctrl+Shift+G | |
| Navigate Back / Forward | `search.history_back/forward` | Alt+Left / Alt+Right | Mouse back/forward buttons |
| Go To Start / End | `search.goto_start/end` | Ctrl+Home / Ctrl+End | |
| Toggle Bookmark | `search.bookmark_toggle` | Ctrl+B | |
| Add Annotation | `search.annotation_add` | Ctrl+Shift+B | Ctrl+K |
| Next / Previous Bookmark | `search.bookmark_next/prev` | F2 / Shift+F2 | |
| Next / Previous Modified Byte | `search.modified_next/prev` | F4 / Shift+F4 | |
| Next / Previous Region | `search.region_next/prev` | Alt+Down / Alt+Up | |
| Zoom In / Out / Reset | `view.zoom_in/out/reset` | Ctrl++ / Ctrl+- / Ctrl+0 | Ctrl+= / Ctrl+Wheel |
| Full Screen | `view.fullscreen` | F11 | |
| Panel: Data Inspector | `view.panels.inspector` | Ctrl+Alt+I | |
| Panel: Structure | `view.panels.structure` | Ctrl+Alt+R | |
| Panel: Data Classifier | `view.panels.classifier` | Ctrl+Alt+C | |
| Panel: Bookmarks & Annotations | `view.panels.bookmarks` | Ctrl+Alt+B | |
| Panel: Search Results | `view.panels.search_results` | Ctrl+Alt+F | |
| Panel: Entropy / Visualization | `view.panels.visual` | Ctrl+Alt+E | |
| Panel: Hashes & Checksums | `view.panels.hashes` | Ctrl+Alt+H | |
| Panel: Disassembly | `view.panels.disasm` | Ctrl+Alt+A | |
| Panel: Strings | `view.panels.strings` | Ctrl+Alt+G | |
| Panel: Diff | `view.panels.diff` | Ctrl+Alt+X | |
| Panel: Disk / Partition Map | `view.panels.partitions` | Ctrl+Alt+P | |
| Panel: Sector Navigator | `view.panels.sector_nav` | Ctrl+Alt+N | |
| Panel: Memory Regions | `view.panels.memregions` | Ctrl+Alt+M | |
| Panel: Log / Console | `view.panels.log` | Ctrl+Alt+O | |
| Panel: Edit History | `view.panels.history` | Ctrl+Alt+Y | |
| Hide all panels | `view.panels.hide_all` | Ctrl+Alt+0 | |
| Classify Selection | `analysis.classify_selection` | Ctrl+Alt+Return | |
| Next / Previous Difference | `analysis.compare.next/prev` | F7 / Shift+F7 | |
| Command Palette | `tools.command_palette` | Ctrl+Shift+P | F1 inside the palette = help |
| Settings | `tools.settings` | Ctrl+, | |
| Reload Formats | `tools.formats.reload` | Ctrl+Shift+F5 | |
| New Window | `window.new` | Ctrl+Shift+N | |
| Next / Previous Tab | `window.tab_next/prev` | Ctrl+Tab / Ctrl+Shift+Tab | |
| Tab 1 … 8 / Last Tab | `window.tab.<n>` | Alt+1 … Alt+8 / Alt+9 | |
| Move Tab Left / Right | `window.tab_move_left/right` | Ctrl+Shift+PgUp / PgDn | |
| Focus Next / Previous Panel | `window.focus_next/prev` | F6 / Shift+F6 | |
| Focus Hex View | `window.focus_hex` | Ctrl+Shift+H | Esc from a panel |
| Close Current Panel | `window.panel_close` | Shift+Esc | |
| User Guide / Keyboard Reference | `help.docs` / `help.keyboard_reference` | F1 / Shift+F1 | |
| Context menu | `hexview.context_menu` | Menu / Shift+F10 | |
| Move caret byte / row | `hexview.move.*` | ← → ↑ ↓ (HxD) | |
| Extend selection | `hexview.select.*` | Shift+← → ↑ ↓ (HxD) | |
| Previous / next group or word | `hexview.move.group_prev/next` | Ctrl+← / Ctrl+→ | |
| Row start / row end | `hexview.move.row_start/end` | Home / End (HxD) | |
| Page up / down | `hexview.move.page_up/down` | PgUp / PgDn (HxD) | |
| Previous / next sector (disk) or 4 KiB | `hexview.move.block_prev/next` | Ctrl+PgUp / Ctrl+PgDn | |
| Scroll one row, caret stays | `hexview.scroll.row_up/down` | Ctrl+↑ / Ctrl+↓ | |
| Collapse selection / dismiss popover | `hexview.escape` | Esc | |
| Edit Inspector value | `inspector.edit` | F2 (in Inspector) | double-click |
| Commit / cancel inspector edit | `inspector.commit/cancel` | Enter / Esc | |
| Palette: run / next / previous result | `palette.*` | Enter / ↓ / ↑ | Ctrl+N / Ctrl+P |

Notes: the palette lists *every* registered action (id, text, current shortcut, keywords) with fuzzy matching, recent-first ordering and `>` prefix = actions only, `:` prefix = Go To expression, `@` = bookmarks/annotations, `#` = structure fields (M3). In the **Disk** mode `Ctrl+G` accepts `sector:`/`lba:`; the separate `search.goto_location` simply opens the same popover with the sector tab focused.


### 5.14 Panels

All panels are `KDDockWidgets::QtWidgets::DockWidget` instances with the unique id = object name below (used by `LayoutSaver`, D5: `$XDG_CONFIG_HOME/hnxhex/layouts/<mode>.json`). Dock areas: **R** right, **L** left, **B** bottom, **–** closed, *tab* = tabbed with the other panel in that area. Each panel's title bar has: title, a `⋮` options menu (panel-specific), Float, Close. All are toggled from View ▸ Panels (`view.panels.<name>`) and reachable from Window ▸ Panels ▸ Focus (§5.17).

| Panel | Object name | Default | Disk | Memory | Analysis | Compare | M |
|---|---|---|---|---|---|---|---|
| Data Inspector | `Dock_Inspector` | R | R tab | R | R tab | R | M1 |
| Structure / Format Tree | `Dock_Structure` | – (offered via toast on format detection) | R | – | L | – | M3 |
| Data Classifier | `Dock_Classifier` | – | – | – | R | – | M4 |
| Bookmarks & Annotations | `Dock_Bookmarks` | – | – | – | L tab | – | M2 |
| Search Results | `Dock_SearchResults` | B (opens on Find All) | – | B tab | B tab | – | M2 |
| Entropy / Visualization | `Dock_Visual` | – | – | – | B | – | M4 (M7 plots) |
| Hashes & Checksums | `Dock_Hashes` | – | – | – | B tab | – | M4 |
| Disassembly | `Dock_Disasm` | – | – | – | B tab | – | M4 |
| Strings | `Dock_Strings` | – | – | B tab | B tab | – | M4 |
| Diff | `Dock_Diff` | – | – | – | – | B | M7 |
| Disk / Partition Map | `Dock_Partitions` | – | B | – | – | – | M5 |
| Sector Navigator (Disk family) | `Dock_SectorNav` | – | R tab | – | – | – | M5 |
| Memory Regions | `Dock_MemRegions` | – | – | B | – | – | M6 |
| Log / Console | `Dock_Log` | – (B on error/warning toast) | – | – | – | – | M1 |
| Edit History | `Dock_History` | – | – | – | – | – | M2 |
| Format Views | `Dock_FormatViews` | – (opens when a format offers views, §6.7) | – | – | B tab | – | M8 |

Per-panel specification (columns = `QTreeView`/`QTableView` columns; all tables are sortable, filterable, copyable as TSV, keyboard-navigable):

- **Data Inspector** — header: `LE | BE` toggle (applies to all rows, `inspector/bigEndian=false`), origin selector (`selection start` default (HxD) | `caret`), `⋮` row picker (`inspector/rows` ordered list). Two columns: *Type*, *Value* (editable). Groups and rows: **Integers** `int8 uint8 int16 uint16 int32 uint32 int64 uint64` (decimal; hex in tooltip; hex-edit with `0x` prefix) · **Floats** `float16 bfloat16 float32 float64` · **Varints** `LEB128 ULEB128 varint (protobuf) zigzag` (shows consumed length) · **Bases** `binary` (8 bits, bit-editable by clicking bits), `octal` · **Text** `char (current encoding)`, `UTF-8 codepoint`, `UTF-16 codepoint` (U+XXXX + name) · **GUID/UUID** (RFC 4122 big-endian *and* Microsoft mixed-endian, both shown) · **Time** `time_t 32`, `time_t 64` (UTC; local on hover), `DOS date/time`, `Windows FILETIME`, `HFS+/Mac (1904)`, `Unix ms` · **Network** `IPv4`, `IPv6` · **Colour** `RGB`, `RGBA`, `BGRA`, `ARGB` with 16 px swatch · **Fixed-point** `Q15.16`, `Q8.8`, `Q1.15`, custom `Qm.n` row. Interactions: rows needing more bytes than available show `—` dimmed; double-click or F2 edits, Enter validates and writes through as one undo step (coalesced typing run), Esc cancels, invalid input = red outline + message in tooltip; right-click: copy value / copy as hex / show in hex view (selects the bytes consumed). Read-only documents: rows not editable. M1.
- **Structure / Format Tree** — toolbar: format combo (`Auto-detected: PNG`, list, `None`), `Reload`, `Expand all`, `Filter` box, `⋮` (colour legend, show offsets as hex/dec). Columns: *Name*, *Value*, *Offset*, *Size*, *Type*, swatch (tint). Error nodes red with icon + text `ERROR @0x1D: crc mismatch`. Click selects bytes; selecting bytes selects the deepest node; double-click value edits through to the document (when `ByteSource` writable); hover outlines bytes (2 px accent); context: Copy path (`png.chunks[0].ihdr.width`), Go to, Annotate, Select bytes, Apply sub-format here, Open `views:` (M8). Children materialised lazily (≤ 200,000 nodes/doc, LRU). M3.
- **Data Classifier** — §5.5 (scope, candidates, evidence, range estimate, signals, whole-file scan, region list, Carve). M4.
- **Bookmarks & Annotations** — columns *colour swatch*, *Name*, *Start*, *End/Length*, *Type* (`bookmark`, `annotation`, `yara`, `classifier`, or user type), *Comment*; toolbar: Add bookmark, Add annotation, Import/Export (`.hnxproj` subset JSON), Filter, type filter combo; inline edit of name/colour (12-colour picker + custom)/type/comment (multi-line popover); double-click = go to; Delete key removes (undoable in project undo stack); footer shows sidecar location (`logo.png.hnxproj` or `$XDG_DATA_HOME/hnxhex/projects/<hash>.hnxproj`, with *read-only directory → stored in XDG data* note). M2.
- **Search Results** — header: query summary, `n hits` (live; stops storing at 1,000,000 and shows `count only`), progress, `Stop`, `Clear`; columns *#*, *Offset*, *Length*, *Preview* (±8 bytes context: hex + decoded text, hit bytes bold/hit colour), *Field/Region* (structure path or classifier verdict when known); results arrive in batches at 10 Hz and stay sorted by offset; Enter/double-click go to hit; Up/Down moves selection **and** the hex-view caret when `search/followResults=true`; context: Copy offsets, Bookmark all, Export CSV, Replace selected, Select all hits (multiple selection). M2.
- **Entropy / Visualization** — tabs: *Entropy* (line graph, block size slider 256 B–1 MiB, default `max(256 B, size/2000)`, window overlay = viewport, click jumps, shaded classifier regions), *Histogram* (256 bars, log/linear, sort by count, `selection | whole file`), *Digram* / *Trigram* (256×256 dot plot, M7; 3-D trigram as 3 projections), *Hilbert* (M7, order 9–12 curve, colour = entropy or byte class, click jumps), *Bitmap* (M7, pixel format combo (Gray8/RGB24/RGBA32/BGRA32/RGB565/1bpp…), width, stride, start offset, zoom; synced with hex caret). Scope toggle `selection | whole file`; render tasks cancellable. M4/M7.
- **Hashes & Checksums** — scope (`selection | whole file`), algorithm list with checkboxes (CRC-8/16/32/64 presets + custom polynomial row (width, poly, init, refin, refout, xorout, check), Adler-32, MD5, SHA-1, SHA-224/256/384/512, SHA3-256/512, BLAKE2b/s, BLAKE3, xxHash 32/64/3, MurmurHash3); columns *Algorithm*, *Result* (hex; lower-case switch), copy button; `Compute` (parallel, one read pass for all chosen algorithms), progress in status bar; a *Compare with* field turns the matching row green ✓ / red ✗ (icon + text). M4.
- **Disassembly** — toolbar: architecture combo (x86-64, x86-32, ARM64, ARM, Thumb, RISC-V 64/32, MIPS 32/64 BE/LE), mode flags, base address field, scope (`cursor | selection`), `Follow caret` toggle; columns *Address*, *Bytes*, *Mnemonic*, *Operands*, *Comment*; lazy windows of 4,096 instructions via `Disassembler` (Capstone 5.0.x); click row selects its bytes, caret move scrolls panel (synced both ways); double-click a branch target jumps; invalid bytes shown as `.byte 0xNN`. M4.
- **Strings** — controls: min length (4), encodings (ASCII / UTF-8 / UTF-16 LE / UTF-16 BE checkboxes), scope, `Extract`; columns *Offset*, *Length*, *Encoding*, *String* (middle-elided at 200 chars); live filter (substring/regex); click go to + select; context: Copy, Annotate, Bookmark, Export; cap 1,000,000 strings. M4.
- **Diff** — §5.6: summary line (`17 differences: 12 changed, 3 inserted, 2 deleted`), First/Prev/Next/Last, columns *#*, *A range*, *B range*, *Kind*, *Size*, *Preview*; filter by kind; Export report (text/JSON); `Apply to B` / `Revert` per difference (copies A→B or B→A as one undo step). M7.
- **Disk / Partition Map** — §5.3: proportional bar (click = jump, hover = tooltip with name, type GUID/ID, LBA range, size, FS), table *#*, *Name*, *Type*, *FS*, *Start LBA*, *End LBA*, *Size*, *Flags*, *Status* (CRC ok/bad, overlap, outside disk), header badges (`GPT valid`, `MBR`, `hybrid`, `backup header OK`), buttons *Open as tab*, *Export partition…*, *Jump*; context on free space: *Select free space*. M5.
- **Sector Navigator** — sector spinbox (LBA), total, logical/physical size, nav buttons, `Go LBA…`, CHS (legacy), "bytes in sector" mini-map (512 B as 32 × 16 grid with entropy shading). M5.
- **Memory Regions** — §5.4; columns *Start*, *End*, *Size*, *Perm* (`rwxp`/`rwxs`), *Offset*, *Dev*, *Inode*, *Backing/name*, *State*; filter box, `readable only`/`writable`/`hide guard` toggles, Refresh (F5), Snapshot; rows tinted by permission (x = accent, w = amber, unreadable = hatched). M6.
- **Log / Console** — tabs *Log* (level filter Debug…Error, text filter, Copy, Clear, Save…, newest at bottom, auto-scroll; also written to `$XDG_STATE_HOME/hnxhex/log/hnxhex.log`, 5 × 2 MiB rotation), *Script console* (Lua REPL with `hnx.*` API, history ↑/↓; M3), *Format errors* (path + offset, click goes there; M3). M1.
- **Edit History** — list newest at top: *#*, *Time*, *Description* (`Overwrite 4 bytes at 0x10`, `Insert 1.0 KiB at 0x200`, `Fill 64 bytes with 00`), *Δ size*, *Doc size*; current step bold; click a row = undo/redo to that state in O(1) (root swap, spine D9); `Clear history…` (confirm); footer `42 steps · 3.1 MiB`; warns at 1 GiB of retained edits (spine H). Linear history (a new edit drops the redo branch). M2.

**Layout presets and auto-switching.** Presets: *Default*, *Disk*, *Memory*, *Analysis*, *Compare* (table above). Each preset is one layout file per mode (`layouts/default.json`, `disk.json`, `memory.json`, `analysis.json`, `compare.json`); a user's changes to panel placement/size are auto-saved to the layout of the **current mode** on change and at exit; *Reset Layout of This Mode* restores the shipped preset (embedded in resources `:/layouts/<mode>.json`). Mode of a tab: file → Default, block device or image/container → Disk, process or system memory → Memory, compare pair → Compare; *Analysis* is never automatic. Switching between tabs of different modes swaps layouts per window (≤ 100 ms, no hex-view relayout flicker because the view keeps its pixmap during the swap). **Auto-switch rule:** the first time a tab of mode M ≠ Default is opened in a window, an in-window info bar (not a dialog) asks "Switch to the Disk layout?" with `[Switch] [Not now] [Always] [Never]`; the answer is stored as `layout/autoSwitchDisk|Memory|Compare=ask|always|never` (default `ask`, then remembered; `Always` is the recommended choice offered). Floating panels are separate xdg-toplevels; on restore they reappear floating without position (§5.19).

### 5.15 Dialogs

Conventions: every dialog is a `QDialog` subclass in `src/ui/dialogs` with `setAccessibleName`, Enter = default button, Esc = cancel, parented to the window (xdg-dialog/transient-for on Wayland), remembers its size under `dialogs/<name>/size` (position is never stored, §5.19). "Non-modal" dialogs are `Qt::Tool` windows or popovers anchored to the hex view and never block input to it.

| Dialog (class) | Modality | Key fields and behaviour | M |
|---|---|---|---|
| **Go To** (`GotoDialog`) | non-modal popover (REHex-style), `Ctrl+G` | One expression field with history drop-down (last 50) and tabs *Offset* · *Sector/LBA* (disk) · *Field path* (after M3). Accepts HXE expressions: `0x1F00 + 4*0x200`, `+0x40` / `-16` (relative to caret; `+`/`-` prefix), `end-16`, `$` (caret), `sector:2048`, `lba:2048`, `@bookmark_name`, `pe.optional_header.address_of_entry_point`, size suffixes `KiB/MiB/GiB`, `align(x, n)`. A **help `?` button** opens an inline cheat-sheet (operators `+ - * / % << >> & | ^ ~`, literals `0x 0b 0o`, symbols `$ $sel $end size`, functions, bookmark `@`, field paths with `[index]`). **Live result preview** under the field updates on every keystroke (debounce 30 ms): `= 0x2F00 (12,032) → inside IDAT chunk` or in red `error at col 9: unknown name 'foo'`; out-of-range targets show `beyond end (0x4A3B)` and disable *Go*; the hex view scrolls a ghost caret to the target while typing (`goto/livePreview=true`). Enter = go, Shift+Enter = select (`a..b`, `a,len`), Esc closes and restores the position. | M1 (fields M3, sector M5) |
| **Find / Replace** (`FindReplaceDialog`) | non-modal floating tool window **or** docked as bottom panel (`⋮ → Dock`, `find/docked=false`) | Tabs *Find* (Ctrl+F) / *Replace* (Ctrl+R). **Mode** combo: *Hex bytes* (wildcards `4D 5A ?? ?? 50 45`, nibble wildcards `4?`), *Text* (encoding combo = all encodings, *case-insensitive*, *Unicode-aware* (NFC + case fold), *whole word*), *Value* (type int8…int64/uint/float32/float64, endianness LE/BE/both, equals / range `min..max`), *Regex (bytes)* (PCRE2 byte mode, JIT; `.` matches newline option; chunk overlap shown from `search/regexOverlap=65536`). **Scope** (whole file / selection / from caret), direction up/down, wrap around, alignment (every N bytes, offset), max hits. Replace field uses the same mode (hex/text/value; regex supports `$1`); buttons *Find Next*, *Find Previous*, *Find All* (→ Search Results), *Count*, *Replace*, *Replace All* (one undo step, confirms when > 1,000 replacements). Inline progress bar + Cancel; incremental search optional (`search/incremental=false`); results highlight live in the view and minimap. | M1 (find), M2 (rest) |
| **Select Block** (`SelectBlockDialog`) | modal | Start, End, Length (any two; HXE expressions; hex/dec toggle), preview of range size. | M1 |
| **Insert Bytes** (`InsertBytesDialog`) | modal | Count (expression, units), position (caret / offset), fill pattern (hex, default `00`), *before/after caret*; max 1 TiB virtual insert, warns above 1 GiB (sparse). Disabled for non-resizable sources. | M1 |
| **Fill / Pattern Fill** (`OperationsDialog`, fill tab) | modal | Mode: constant byte, repeating pattern (hex), incrementing, random (seed field), from file; scope selection/block; preview first 32 bytes before/after. | M2 |
| **Operations** (`OperationsDialog`) | modal | Op-specific page: operand (hex/dec/ASCII/file key), width 8/16/32/64 + endianness, *Encrypt/Decrypt* (XOR key; AES-128/192/256 ECB/CBC/CTR with IV and PKCS#7 option; RC4; key as hex/ASCII/file; never stored), *Compress/Decompress* (codec, level, shows output size; replacing changes selection size → insert/delete with undo), live before/after preview of the first 32 bytes, progress + Cancel for large ranges, note when size changes. | M2 (M4 crypto/compress) |
| **Copy As / Export** (`ExportDialog`) | modal (Export) / popover (Copy As…, `Ctrl+Shift+C`) | Format list (all 18, §5.7), per-format options: elements per line, indent (tabs/spaces), variable name, element type (`unsigned char`/`uint8_t`/`u8`…), const/static, endianness and word size for multi-byte arrays, hex prefix/case, line ending, base address + record length for Intel HEX/S-record, colours from the active theme for HTML/RTF. **Live preview** (first 8 KiB, monospace, "… truncated, 12.4 MiB total"), size estimate, destination *Clipboard* / *File…* (portal file chooser) / *New tab*; above 64 MiB offers *File* only (clipboard warning at 256 MiB, §5.19); generation streams with progress. | M1 (3 formats), M2 |
| **Disk Unlock** (`DiskUnlockDialog`) | modal, warning style | Icon + title "Enable writing to /dev/nvme0n1?"; body: "Writes go directly to the device, are not undoable after saving, and can destroy data." Shows model, size, mounted file systems (red list `MOUNTED: / (btrfs), /boot (vfat)` when mounted; unlock still allowed but with an extra line), and who opens it (`udisks2` or `hnxhex-helper`). **To confirm, type the device name (`nvme0n1`) exactly** (case-sensitive; the field rejects paste when `disk/requireTyping=true`, default) — the *Unlock for this session* button stays disabled until it matches. Default button = Cancel. After confirmation the polkit prompt appears (`device-write`, auth_admin, spine D). Unlock is per tab and per session, never persisted; optional auto-relock after `disk/autoRelockMinutes=0` idle. Same dialog (with "pid 4242 firefox") for process-write; system memory write is not offered. | M5 / M6 |
| **Process Picker** (`ProcessPickerDialog`) | modal | Filter box (name/pid/cmdline), table *PID*, *Name*, *User*, *State*, *RSS*, *Command line*; toggles *only my processes* (default on), *tree view*, *refresh every 2 s*; buttons *Attach (read-only)* (default), *Attach with write…*; second tab *System memory*: radio list `/proc/kcore`, `/dev/mem` with detection result per option and the reason when unavailable (e.g. "kernel lockdown is active", "CONFIG_STRICT_DEVMEM restricts to the first 1 MiB", "needs root helper"). Uses `ListProcesses` (spine D), PID-reuse protection by `starttime`; polkit prompt on attach (`process-read`). | M6 |
| **Save Progress** (`SaveProgressDialog`) | non-modal (`Qt::Tool`), appears after 400 ms | Strategy line (`In-place patch`, `Atomic: temp file + rename`, `Streaming rewrite`), bytes written / total, MB/s, ETA, *Backup* combo (`keep .bak` · `overwrite old .bak` · `none`; `save/backup=keep`), *Details* (temp file path, fsync state), Cancel (atomic/streaming: temp file deleted, original untouched; in-place: stops at a consistent byte prefix and states "partially saved — save again to finish"). Success closes it; failure keeps it open with the error and *Retry / Save As…*. | M1 |
| **External Change** (`ExternalChangeDialog`) | info bar (document unmodified) / modal (document has unsaved edits) | Triggered by inotify (`IN_MODIFY`, `IN_MOVE_SELF`, `IN_DELETE_SELF`). Unmodified: bar "logo.png changed on disk — [Reload] [Ignore] [Always reload]". With edits: modal with **Reload (discard my edits)**, **Keep mine** (next save overwrites), **Show diff…** (Compare of disk version vs. my version, M7; before M7 *Save my version as…*), **Reload and re-apply my edits** (only when all edits are overwrites that still fit; M2). Deleted/moved file: offers *Save As…* / *Close*. | M2 |
| **Compare Setup** (`CompareDialog`) | modal | A and B pickers (open documents / file / selection range / partition), scope (whole / A-range vs B-range), algorithm (*Anchored* default, *Aligned byte-by-byte*), minimum anchor length (64 B), chunk size (4 MiB), open as tab pair or in Diff panel only. | M7 |
| **Settings** (`SettingsDialog`) | modal (`Ctrl+,`) | Pages listed in §5.18; search box filters settings; `Apply`, `OK`, `Cancel`, `Restore Defaults` (per page). Changes apply live (preview) and revert on Cancel. | M1 basic, M9 full |
| **Encoding More…** (`EncodingDialog`) | modal | Searchable list of all codecs (single-byte tables + ICU), preview of the selection decoded. | M2 |
| **Unsaved Changes** (`QMessageBox`) | modal | Save / Discard / Cancel (Cancel default), lists modified documents when closing the window. | M1 |

### 5.16 Theming

**Follow the system by default** (`theme/id=system`): colour scheme from `QStyleHints::colorScheme()` (Qt ≥ 6.5) and its `colorSchemeChanged` signal; accent from `QPalette::Accent` (Qt ≥ 6.6) when the platform theme supplies it, otherwise read from the Settings portal (`org.freedesktop.appearance` keys `color-scheme`, `accent-color`, `contrast` via `platform/Portal`). **KDE Plasma**: Qt platform theme from `plasma-integration` + **Breeze** widget style; colours from the active KDE colour scheme. **GNOME**: **Fusion** style with the portal colour scheme/accent (no QGnomePlatform dependency; see §5.19 for decorations). **wlroots/other**: Fusion + palette from `QT_QPA_PLATFORMTHEME` (`qt6ct` honoured if set). `theme/id` other than `system` forces an in-app theme (`QStyleHints::setColorScheme` set to the theme's scheme so native dialogs match).

**In-app themes** (R1.8): JSON files; shipped in `src/ui/theme/themes/*.json` (embedded as resources), user themes in `$XDG_DATA_HOME/hnxhex/themes/*.json` (hot-reloaded by inotify, selectable under Settings ▸ Fonts & Colours; "Duplicate and edit" creates one). Schema `schemas/hnxtheme.schema.json` (JSON Schema draft-07, same tooling as the format schema). Structure:

```json
{ "$schema": "../../../schemas/hnxtheme.schema.json",
  "id": "hnx-dark", "name": "HNx Dark", "scheme": "dark", "highContrast": false, "version": 1,
  "chrome": { "mode": "palette", "Window": "#1E2024", "WindowText": "#E6E8EB", "Base": "#17191C", "Highlight": "#4C8DFF", "Accent": "#4C8DFF" },
  "hexview": { "background": "#17191C", "altRow": "#1B1E22", "offsetFg": "#8B93A1", "hexFg": "#E6E8EB", "textFg": "#C9CED6",
    "placeholderFg": "#5B6270", "invalidFg": "#FF8A65", "caret": "#4C8DFF", "caretInactive": "#4C8DFF",
    "selection": "#4C8DFF59", "selectionFg": "#FFFFFF", "selectionInactive": "#4C8DFF26",
    "modified": "#FF6B6B", "hit": "#FFC10766", "hitCurrent": "#FFC107",
    "byteNul": "#6E7681", "bytePrintable": "#4DD0E1", "byteWhitespace": "#81C784", "byteControl": "#E58FD6", "byteHigh": "#FFB74D",
    "hatch": "#FF8A6580", "gridLine": "#3A3F47", "gridLinePartition": "#4C8DFF",
    "rulerBg": "#1E2024", "rulerFg": "#8B93A1", "gutterBg": "#1B1E22",
    "diffChanged": "#FFB74D", "diffInserted": "#66BB6A", "diffDeleted": "#EF5350",
    "structureTint": ["#E69F00","#56B4E9","#009E73","#F0E442","#0072B2","#D55E00","#CC79A7","#999999","#882255","#44AA99","#332288","#DDCC77"],
    "structureTintAlpha": 0.35,
    "bookmark": ["#EF5350","#FFA726","#FFEE58","#66BB6A","#26A69A","#42A5F5","#5C6BC0","#AB47BC","#EC407A","#8D6E63","#BDBDBD","#FFFFFF"] },
  "minimap": { "entropy": "#4C8DFF", "regionCompressed": "#7E57C2", "regionCode": "#26A69A", "regionText": "#66BB6A", "regionImage": "#FFA726", "regionRandom": "#EF5350", "regionZero": "#90A4AE", "regionStructure": "#42A5F5" },
  "options": { "modifiedBold": false, "modifiedUnderline": false, "focusRingPx": 2 } }
```

- **Structure tint palette (12, colour-blind safe)**: the 8 Okabe–Ito colours (`#E69F00 #56B4E9 #009E73 #F0E442 #0072B2 #D55E00 #CC79A7 #999999`) plus four Paul Tol *muted* colours (`#882255 #44AA99 #332288 #DDCC77`), drawn at 28 % (light) / 35 % (dark) alpha so text stays ≥ 4.5:1 on the blended background; the Structure panel shows the same swatches; adjacent fields never share a tint; 1 px field separators supply a non-colour cue (§5.17). Bookmark/annotation colours: 12 named swatches (Red, Orange, Yellow, Green, Teal, Blue, Indigo, Purple, Pink, Brown, Grey, White/Black by scheme).
- **Shipped themes** (6): `system` (**System**, follows OS), `hnx-light` (**HNx Light**: warm white `#FBFBFA`, text `#1B1D21`, accent `#2563EB`, modified `#C62828`), `hnx-dark` (**HNx Dark**: `#17191C`, `#E6E8EB`, accent `#4C8DFF`, modified `#FF6B6B`), `hnx-hc-light` (**High Contrast Light**: `#FFFFFF`/`#000000`, text-vs-background ≥ 7:1, 2 px focus rings, modified bold + underline forced, accent `#0033CC`), `hnx-hc-dark` (**High Contrast Dark**: `#000000`/`#FFFFFF`, accent `#7AB8FF`, same forced cues), `nocturne-amber` (**Nocturne Amber**: warm black `#14100C`, amber text `#FFB347`, low blue light, accent `#FF8F00`, modified `#FF5252`). When the portal reports `contrast = more` (or the system palette's text/background contrast ≥ 12:1) and the theme is `system`, the matching High Contrast variant's cues (`modifiedBold`, `modifiedUnderline`, thick focus rings) are applied on top of the system colours.
- **Live switching**: `ThemeManager::apply(id)` rebuilds the `QPalette`, bumps the colour-generation counter (invalidates `GlyphCache`/`GlyphAtlas` colour keys; raster path repaints in one frame, RHI path swaps a uniform buffer of role colours), recolours symbolic icons from `palette(buttonText)`, and emits `themeChanged`; no restart, < 100 ms. Edits to a user theme file apply on save.
- **Contrast gate**: `tests/ui/ThemeContrastTests` checks every shipped theme: text roles ≥ 4.5:1 (HC ≥ 7:1) against their background, byte-class/modified/hit colours ≥ 3:1 (≥ 4.5:1 for HC), tint-over-background text ≥ 4.5:1, selection text ≥ 4.5:1.

### 5.17 Accessibility

**Names and roles.** Every widget sets `accessibleName` (and `accessibleDescription` where the visible label is insufficient); icon-only buttons use the action text; composite fields are labelled with buddies (`QLabel::setBuddy`). Examples: toolbar combobox "Bytes per row", status fields "Cursor offset 0x00000017", "Selection 0x10 to 0x17, 8 bytes", "Edit mode overwrite", "Encoding Windows-1252", "Access read-write"; tabs "logo.png, modified, read-only, tab 2 of 5"; dock title bars "Data Inspector panel"; inspector rows "int32 big endian, 640". CI lint (`tests/ui/a11y/NameLintTests`) walks `QAccessible::queryAccessibleInterface` for the main window, every dock and every dialog and fails on empty names or `QAccessible::NoRole`.

**HexView accessibility** (`HexViewAccessible`, a `QAccessibleWidget` implementing `QAccessibleTableInterface`, `QAccessibleTextInterface` for the focused row, `QAccessibleActionInterface`): role `QAccessible::Table`; rows = hex rows (`rowCount` clamped to `INT_MAX`, children exist only for the viewport ± 1 page, virtualised), columns = 1 offset header + `bytesPerRow` byte cells; a cell is a `QAccessibleTableCellInterface` with role `Cell` and states `Focusable|Selectable|Selected|ReadOnly` as appropriate. **Announcement for a focused cell:** `"offset 0x1F0, byte 4D, character M"`; extended parts appended only when true: `", modified"`, `", selected"`, `", unreadable"`, `", not yet loaded"`, `", field png.ihdr.width"`, `", bookmark Header"`; hex-digit entry announces `"first digit 4"`. Selection changes fire a `QAccessibleAnnouncementEvent` (Qt 6.8) "selected 8 bytes from 0x10 to 0x17"; caret moves fire `QAccessible::Focus` + `TextCaretMoved`; the row value (`QAccessible::Value`) is the full row text (`00000010: 00 00 02 80 …`) so screen readers' "read line" works. Verbosity `a11y/verbosity=brief|normal|verbose` (brief = `"4D"`). Transient status messages, search completion, task completion and errors are announced as `QAccessibleAnnouncementEvent` (polite; errors assertive). Minimap: role `ScrollBar`, value = scroll row.

**Keyboard-only operation.** Every action is reachable by menu mnemonics (Alt+F/E/S/V/A/T/W/H), shortcut, and command palette; mouse-only gestures all have equivalents (tab drag → *Move Tab to New Window*; Alt/Ctrl+Shift-drag → selection modes; minimap click → Go To / Page keys; splitters → focus with F6 and move with arrow keys, 16 px per press, `a11y/focusSplitters=true`). **Focus cycling**: F6 / Shift+F6 cycle *hex view → each open dock (in dock order, including floating ones) → status bar → toolbar → tab bar → hex view*; Esc from any panel returns to the hex view; F10 focuses the menu bar; panels are also reachable from Window ▸ Panels ▸ Focus *<panel>* and open-or-focus from View ▸ Panels. Dialogs trap Tab inside and restore focus to the opener.

**Focus indicators and targets.** Custom widgets draw a 2 px accent focus ring (≥ 3:1 against adjacent colours; 3 px in High Contrast); Qt-styled widgets use the style's. Minimum target size 24 × 24 px (toolbar 28 × 28 px, dock buttons 24 px); UI text minimum 9 pt; layouts reflow at 200 % scale and a 360 px-wide panel.

**No colour-only information.** Modified bytes: red **plus** optional bold/underline (`view/modifiedBold`, `view/modifiedUnderline`, on by default in HC themes); selection: fill **plus** outline in the inactive column; unreadable: hatching **plus** `??`; read-only: lock icon **plus** `RO` text; errors: icon **plus** text; confidence: bar **plus** percentage; diffs: `* + -` gutter symbols **plus** colour; partition segments: labels **plus** colours; structure tints: 1 px field separators **plus** tree-linked hover outline; bookmarks: underline **plus** gutter diamond (shape differs per type: diamond = bookmark, bracket = annotation, triangle = YARA/classifier). Animations (caret blink, smooth scroll, fade) obey `a11y/reduceMotion` (defaults from `QStyleHints::cursorFlashTime()==0` or the desktop's reduced-motion setting).

**Screen-reader test plan (Orca).** Setup: GNOME or Plasma Wayland session, `at-spi2-core`, `orca`, `QT_LINUX_ACCESSIBILITY_ALWAYS_ON=1` (forces the AT-SPI bridge). *Automated* (CI, headless weston session with a private D-Bus and `at-spi-bus-launcher`): name lint above; HexView tree test (cell count, `"offset … byte … character …"` strings for 10 sample positions, states for modified/selected/unreadable); announcement-event tests with a mock `QAccessible::installUpdateHandler`. *Manual checklist, run per release candidate from M9* (any failure blocks v0.9.0): (1) launch announces window title; (2) Alt+F reads menu items with shortcuts; (3) toolbar buttons announce names; (4) row-width combobox reads "Bytes per row, 16"; (5) arrows in the hex view announce offset/byte/character; (6) Shift+arrow announces the selection; (7) typing a hex digit announces it; (8) Data Inspector rows read type and value and edits announce the commit; (9) Find All announces hit count and Search Results rows read offset + preview; (10) F6 cycles announce each panel; (11) Disk Unlock dialog is fully readable and requires the typed name; (12) a task completion is announced; (13) High Contrast Dark at 200 % scale is usable; (14) the full flow open → edit → save → close is possible with keyboard only.


### 5.18 Settings dialog contents

Storage: `$XDG_CONFIG_HOME/hnxhex/hnxhex.conf` (QSettings INI, `QSettings::IniFormat`, D5); keys are `group/key`; per-mode view settings may be overridden under `mode.disk/…`, `mode.memory/…` (e.g. `mode.disk/view/bytesPerRow`). The dialog has a search box and a left page list; defaults below are the shipped defaults.

| Page | Key | Default | Meaning |
|---|---|---|---|
| **General** | `general/restoreSession` | `true` | reopen tabs from `session.json` |
| | `general/singleInstance` | `true` | open files in the running window (D-Bus + xdg-activation) |
| | `general/confirmClose` | `true` | ask when closing modified tabs/windows |
| | `general/recentMax` | `15` | recent files |
| | `general/autoShowStructure` | `ask` | `ask|always|never` when a format is detected |
| | `ui/autoHideTabBar` | `true` | hide tab bar with one document |
| | `ui/tabSwitcherMRU` | `true` | Ctrl+Tab in MRU order |
| | `toolbar/items` / `toolbar/iconSize` / `toolbar/labels` / `toolbar/movable` | §5.8 list / `20` / `icon` / `false` | toolbar picker (§5.8) |
| | `layout/autoSwitchDisk|Memory|Compare` | `ask` | §5.14 |
| | `theme/id` / `theme/accentOverride` | `system` / empty | §5.16 |
| | `general/language` | `system` | Qt Linguist translations (M9) |
| **Editor / View** | `view/bytesPerRow` | `16` | 1–1024; `0` = auto-fit |
| | `view/groupSize` / `view/extraGapEvery` | `1` / `8` | |
| | `view/offsetBase` / `view/offsetDigits` / `view/offsetPrefix` / `view/offsetZeroPad` | `hex` / `auto` / `false` / `true` | §5.10 |
| | `view/dataBase` / `view/hexUpper` | `hex` / `true` | |
| | `view/encoding` / `view/placeholder` / `view/textAlign` / `text/multiByte` | `cp1252` / `·` / `0` / `span` | |
| | `view/showRuler` / `view/showOffsets` / `view/showText` / `view/altRows` | `true` / `true` / `true` / `false` | |
| | `view/caretStyle` / `view/nibbleCaret` | `auto` / `true` | |
| | `view/insertDefault` | `false` (overwrite) | start mode for new tabs |
| | `view/modifiedSince` / `view/modifiedFade` / `view/modifiedBold` / `view/modifiedUnderline` | `save` / `off` / `false` / `false` | §5.10 |
| | `view/byteClassColours` / `view/structureColours` | `false` / `true` | |
| | `view/wheelRows` / `view/smoothScroll` | `3` / `true` | |
| | `view/blockSelectModifier` / `view/middleClickPaste` | `alt` (`ctrl_shift` if compositor conflict) / `false` | |
| | `view/sectorGridLabels` / `view/pageGrid` | `false` / `false` | |
| | `minimap/width` / `minimap/layers` / `minimap/clickCenters` | `44` / `entropy,class,marks,regions` / `true` | §5.11 |
| | `goto/livePreview` / `search/followResults` / `search/incremental` | `true` / `true` / `false` | |
| **Fonts & Colours** | `view/fontFamily` / `view/fontSize` | `JetBrains Mono` if installed else system fixed font / `10` | zoom 6–48 pt |
| | `ui/fontOverride` | empty (system UI font) | |
| | `theme/id`, theme editor (duplicate/edit user theme, role list with colour pickers + live contrast ratio) | `system` | §5.16 |
| | `theme/structureTintAlpha` | theme value (0.28/0.35) | |
| **Encodings** | `encoding/favourites` | `ascii,cp1252,utf8,utf16le,utf16be,utf32le,cp437,ebcdic_cp037,shift_jis,gb18030` | shown first in the encoding menu/combo |
| | `encoding/defaultSingleByte` / `encoding/detectBOM` | `cp1252` / `true` | BOM sets encoding on open (UTF-8/16/32) |
| | `encoding/invalidStyle` | `placeholder` | `placeholder|escape` (`\xNN` tooltip) |
| **Keyboard shortcuts** | `shortcuts/<action.id>` | §5.13 | capture editor, conflicts, presets, import/export |
| | `shortcuts/palette.recentMax` | `20` | |
| **Formats & scripts** | `formats/userDirs` | `~/.local/share/hnxhex/formats` (+ project-local `./.hnxhex/formats`) | extra search paths, order = priority |
| | `formats/autoApply` / `formats/hotReload` | `true` / `true` | detect by magic/extension; inotify reload |
| | `formats/maxNodes` | `200000` | parse node cap per document |
| | `scripts/enabled` / `scripts/memoryMiB` / `scripts/instructionLimit` / `scripts/timeoutMs` | `true` / `64` / `50000000` / `2000` | Lua sandbox caps (spine D3) |
| | `formats/showErrorsInLog` | `true` | |
| **Classifier** | `classifier/auto` / `classifier/debounceMs` | `true` / `250` | auto-classify on selection change |
| | `classifier/detectors` | all built-in + `detectors/` dir | per-detector enable/disable list with weights |
| | `classifier/minConfidence` / `classifier/maxCandidates` | `0.10` / `8` | |
| | `classifier/scanOnOpen` / `classifier/scanBlockKiB` | `false` / `64` | whole-file scan automatically for files ≤ `scanOnOpenMaxMiB=256` |
| | `classifier/trialDecode` | `true` | zlib/zstd/lz4/xz/bzip2 trial inflate |
| **Performance & caches** | `cache/pageCacheMiB` | `256` (32–4096) | `PageCache` byte cap (spine H) |
| | `cache/readAheadPages` | `16` | |
| | `perf/threads` | `0` (= cores − 1) | `TaskScheduler` workers |
| | `perf/renderer` / `perf/rhiBackend` | `auto` (`raster` until M2 parity) / `auto` | `auto|raster|rhi`; RHI backend `auto|vulkan|opengl|software` |
| | `perf/glyphAtlasMiB` | `4` (×2 max) | spine H |
| | `search/regexOverlap` / `search/maxHits` / `search/threads` | `65536` / `1000000` / `0` (auto) | |
| | `undo/warnMiB` / `undo/coalesceIdleMs` | `1024` / `1000` | edit history warnings/typing runs |
| | `minimap/sampleOnOpen` | `true` | 4 KiB samples for first paint |
| | `perf/showFps` | `false` | frame-time overlay (dev) |
| **Disk & memory** | `disk/requireTyping` / `disk/autoRelockMinutes` | `true` / `0` | §5.15 |
| | `disk/backend` | `auto` | `auto|udisks2|helper`; shows the detected backend |
| | `disk/logicalSectorOverride` / `disk/showCHS` | `0` (detect) / `false` | |
| | `disk/openVirtualDiskOnContainer` | `true` | open qcow2/VHD… as virtual disk |
| | `memory/refreshMs` | `0` (manual F5) | auto-refresh interval |
| | `memory/hideGuardRegions` / `memory/readableOnly` | `true` / `true` | |
| | `memory/snapshotDir` | `$XDG_CACHE_HOME/hnxhex/snapshots` | |
| | helper status block (read-only): helper installed?, version, D-Bus activation OK?, polkit actions present?, udisks2 present?, Flatpak sandbox limits; buttons *Test connection*, *Open polkit docs* | — | `GetCapabilities` result |
| **Saving & backups** | `save/backup` / `save/backupSuffix` | `keep` (`keep|overwrite|none`) / `.bak` | keep `.bak` next to the file |
| | `save/strategy` | `auto` | `auto|inplace|atomic|streaming`; auto = in-place when size unchanged else atomic |
| | `save/fsync` / `save/preserveMetadata` | `true` / `true` | fsync; keep mode/owner/xattrs on atomic save |
| | `save/confirmDeviceWrite` | `true` | confirm every device save |
| | `save/clearModifiedAfterSave` | `true` | |
| | `watch/externalChange` / `watch/autoReloadUnmodified` | `true` / `false` | inotify |
| | `project/sidecarLocation` | `auto` | `auto|beside|xdg` (D5) |
| **Advanced** | `advanced/logLevel` | `info` | |
| | `advanced/clipboardWarnMiB` | `256` | §5.19 |
| | `advanced/dndHexPreviewKiB` | `64` | text/plain hex size for drag-out |
| | `advanced/waylandDecoration` | `auto` | `auto|server|adwaita|none` (§5.19) |
| | `advanced/xdgToplevelDrag` | `auto` | `auto|off` |
| | `advanced/singleInstanceReplace` | `false` | |
| | `advanced/resetAll` | button | deletes `hnxhex.conf`, layouts (confirm) |

### 5.19 Wayland-specific UI behaviour

- **Native Wayland, no XWayland** (R1.1): `QT_QPA_PLATFORM=wayland` is the default on Wayland sessions (`.desktop` `Exec` sets nothing; `Application` selects `wayland;xcb` so X11 remains a secondary fallback). Verified in the compositor matrix at M9 (KWin, Mutter, Sway, Hyprland).
- **Fractional scaling** (R1.2): Qt 6 uses `wp_fractional_scale_v1` + `wp_viewporter`; `QT_SCALE_FACTOR_ROUNDING_POLICY=PassThrough` is Qt 6's default and is **not** overridden. The hex view renders at *device* pixels (`devicePixelRatioF()` = 1.25 / 1.5 / 1.75): font size × DPR is rounded to a whole pixel advance, glyph cache keyed by DPR, no bitmap scaling anywhere in the data area; the RHI path uses a device-pixel-sized swapchain. Icons come from SVG or `@2x` PNG sets. Verified by screenshot tests at 125/150/175 % (spine D16).
- **Window decorations** (R1.3): KDE → server-side via `xdg-decoration` (no client drawing); GNOME (Mutter lacks SSD) → client-side with Qt's built-in `adwaita` decoration plugin, selected by `QT_WAYLAND_DECORATION=adwaita` set by `Application` when `XDG_CURRENT_DESKTOP` contains `GNOME` and `qt6-wayland` provides the plugin (else Qt's `bradient` fallback); *no* QGnomePlatform dependency. Override with `advanced/waylandDecoration`. The title is `<doc> — HNxHex` with `●` for modified; `xdg-toplevel` app id `io.github.hydranix.HNxHex` (desktop file match).
- **No global positions** (R1.7): the app never calls `move()`/reads `pos()` for placement and never persists window or floating-panel positions; `QWindow::setGeometry` is used for size only. Floating panels are separate `xdg_toplevel`s (KDDockWidgets); `LayoutSaver` restores them as floating windows without position (the compositor places them), the *Float/Dock* action and drag-to-dock (re-dock via drag over dock drop indicators) work without coordinates. Tooltips/popovers (Go To, palette, unlock info) use `xdg_popup` anchored to the parent widget.
- **Clipboard** (R1.4): copy publishes a lazy `QMimeData` subclass — `application/octet-stream` (raw), `text/plain` (selected format, default hex string) and `text/x-hnxhex-ranges` (for tab-to-tab paste); data are produced on demand from a `Snapshot` when another client asks (`dataRequested`), so Ctrl+C of 20 GiB is instant and consumes no memory until pasted; > `advanced/clipboardWarnMiB` (256 MiB) a confirm bar explains the cost and offers *Copy as file reference / Export to file…*. **Primary selection**: selecting bytes sets `QClipboard::Selection` to the selected bytes as a hex string (lazy, capped at 1 MiB for primary), middle-click paste in other apps works; `view/middleClickPaste` pastes primary into HNxHex. Clipboard data stay available while the app runs; on exit, payloads ≤ 1 MiB are handed to the clipboard manager (`QClipboard` persistence via the compositor/portal), larger lazy sets are lost and a notice says so.
- **Drag and drop** (R1.4): dropping `text/uri-list` files on the window/tab bar opens them (each in a tab; directories ignored with a message; `Shift` = open read-only); dropping on the hex view opens a tab too, except `Alt` = *insert file contents at caret*. Dragging a selection out of the hex view offers `application/octet-stream` (raw bytes) + `text/plain` (hex string, cap `advanced/dndHexPreviewKiB`) so editors/terminals can receive it; dragging out of the Bookmarks/Search Results/Memory Regions panels offers `text/plain` offsets. Dragging a *tab* out detaches (xdg-toplevel-drag, §5.9). Drag between windows' tab bars attaches the document there.
- **Input methods** (R1.6, `text-input-v3`): every text field (Go To, Find, Replace, Inspector edit, palette, Settings, comments) is a standard `QLineEdit`/`QPlainTextEdit` with IME support. **Hex view text column**: `HexView` sets `Qt::WA_InputMethodEnabled`, implements `inputMethodQuery()` (`ImCursorRectangle` = caret rect in device coordinates, `ImEnabled` only when the text column is active and the document writable; hex column rejects IME and uses plain key events), handles preedit via `inputMethodEvent` (preedit drawn inline with underline at the caret, not written to the document) and commits encoded bytes through the active encoding (rejecting unrepresentable characters with a status message). Verified with `fcitx5` (mozc, pinyin) and `ibus` on Plasma/GNOME at M9.
- **File dialogs and activation** (R1.5): `QFileDialog` uses the `xdg-desktop-portal` FileChooser via the `xdgdesktopportal` platform theme (mandatory when `FLATPAK_ID` is set; on Plasma uses the KDE portal), so Open/Save/Export show native dialogs with remembered folders; directory/file filter strings are built from the registered formats. **Single instance** (`SingleInstance`): D-Bus session name `io.github.hydranix.HNxHex` with `org.freedesktop.Application` (`Open(as uris, a{sv} platform_data)`); the first instance receives the URIs plus the `activation-token` entry of `platform_data`, activates its window with `xdg_activation_v1.activate(token, surface)` through Qt's Wayland native interface (`QNativeInterface::QWaylandApplication`) and falls back to `QWindow::requestActivate()` (X11/no protocol); the second instance obtains its token from `XDG_ACTIVATION_TOKEN` (set by the launcher) or `xdg_activation_v1.get_activation_token`, forwards it and exits within 50 ms; if the compositor denies activation, a desktop notification "HNxHex opened logo.png" is shown instead.
- **Cursor and misc.**: `cursor-shape-v1` for I-beam over data, resize cursors on splitters; `xdg-dialog-v1` for modal dialogs; `idle-inhibit` not used; no `wl_data_device` hacks beyond Qt; X11-only features (embedding foreign windows, global hotkeys) are not used.

## 6. Format and extension system

The format system is a headline feature. It is built for authors who are LLM agents as much as for humans. Four ideas follow from that:

- **One file per format.**
- **A vocabulary that is close to Kaitai Struct**, which LLMs already know well.
- **A JSON Schema**, so editors and agents can validate a file before running it.
- **A headless CLI** that gives an agent a tight edit → validate → test loop with precise errors.

Everything in this section lives in `src/format/` (library `hnxformat`, no Qt), `schemas/`, `formats/`, `detectors/` and `docs/formats/`.

### 6.1 Files and naming

| Artifact | Path | Purpose |
|---|---|---|
| Format definition | `formats/<category>/<id>.hnxfmt.yaml` | Structure, detection, validation, display, views, exports |
| Format script (optional) | `formats/<category>/<id>.lua` (referenced by `script:`) | Escape-hatch logic |
| Library definition | `formats/common/<id>.hnxfmt.yaml` with `library: true` | Shared types (`guid`, `dos_datetime`, `coff_common`…). Never auto-detected. |
| Imported definition | `formats/imported/<id>.hnxfmt.yaml` | Third-party files (e.g. from Kaitai) whose licence is not CC0; SPDX `license:` and `source:` kept in-file |
| Golden tests | `formats/<category>/<id>.tests/<sample>` + `<sample>.expected.json` (+ optional `<sample>.test.yaml`) | Used by `hnxhex-fmt test` |
| Detector | `detectors/<id>.hnxdet.yaml` (+ `<id>.lua`) | Classifier plugins (§6.8) |
| Schemas | `schemas/hnxfmt.schema.json`, `schemas/hnxdet.schema.json` | JSON Schema draft-07 |
| Docs | `docs/formats/AUTHORING.md`, `docs/formats/REFERENCE.md`, `formats/_template.hnxfmt.yaml` | Guide, generated key reference, copy-paste template |

Categories: `image, archive, executable, document, media, font, network, crypto, firmware, disk, filesystem, container, common`. Ids are lowercase `[a-z0-9_]+` and unique across all categories (`pe`, `elf`, `png`, `zip`, `gpt`, `ext4`). A user or project file with the same id **overrides** the built-in one. The Structure panel marks it with an "overrides built-in" badge.

**Why YAML.** The full trade-off table is in §3. In short:

- Kaitai `.ksy` is YAML, so LLMs have seen thousands of structurally similar files.
- YAML allows comments.
- Block scalars carry inline Lua and docs cleanly.
- yaml-cpp gives line/column marks for every node, which the error messages need.

HNxHex uses a **strict YAML subset**: no anchors or aliases, no tags, no merge keys (`<<`), no duplicate keys, and the 1.2 core schema (`yes`/`no` stay strings). The loader rejects violations with a positioned error. This avoids the classic YAML pitfalls without inventing a DSL.

### 6.2 Top-level keys

```yaml
hnxfmt: 1                    # schema major version (required); the engine refuses unknown majors
id: png                      # required, unique
name: Portable Network Graphics
version: 1.2.0               # version of this definition (SemVer)
license: CC0-1.0             # SPDX of this file (in-repo files: CC0-1.0)
authors: ["HNxHex contributors"]
source: null                 # provenance for imported files: { kind: ksy, url, commit, license }
category: image
mime: [image/png, image/apng]
extensions: [png, apng]
references: ["https://www.w3.org/TR/png-3/"]
endian: be                   # default for multi-byte ints: be | le | { switch-on: expr, cases: {...} }
bit-endian: be               # for bN fields: be (MSB first) | le
encoding: ASCII              # default string encoding (any CodecRegistry name)
library: false               # true = types only, never detected
imports: [common/crc]        # library ids whose types/enums become visible as <lib>::<name>
script: png.lua              # optional Lua module (path relative to this file) or inline block scalar
detect: { ... }              # §6.4
root: png_file               # name of the entry type (default: the type named like the id, else first type)
types: { ... }               # §6.3
enums: { ... }               # value → name maps
flags: { ... }               # bit mask → name maps
checks: [ ... ]              # format-level validation rules
interesting: [ ... ]         # named "interesting offsets"
exports: { ... }             # machine-readable tables for other subsystems (partitions, sections, symbols)
views: [ ... ]               # custom views (§6.7)
display: { ... }             # format-wide defaults (colour roles, label templates)
x-*: ...                     # extension keys, ignored by the engine (import-ksy keeps unsupported snippets in x-ksy-unsupported)
```

### 6.3 Types, fields and expressions

A **type** has `seq` (fields read in order), `instances` (lazy, named values or fields at computed positions) and optional `params` (Kaitai-style type parameters).

Field (`seq` entry / instance) keys:

| Key | Meaning |
|---|---|
| `id` | Field name (`[a-z_][a-z0-9_]*`). Omit only for anonymous padding (`id: _`). |
| `type` | A primitive (table below), a user type (`chunk`, `common::guid`), a parametrised type (`chunk_body(length, type)`), or a switch: `{ switch-on: expr, cases: { value: type, _: default } }` |
| `size` / `size-eos` | Byte length (HXE) or "until end of current stream". A user type with `size` gets its own bounded sub-stream. |
| `terminator`, `include`, `consume`, `pad-right` | Terminated strings/bytes (Kaitai semantics) |
| `encoding` | For `str`/`strz` |
| `repeat` | `expr` (with `repeat-expr: n`), `until` (with `repeat-until: expr`, `_` = the element just read), `eos` |
| `if` | Field present only when the expression is true |
| `pos`, `io` | Absolute position (instances only) and the stream it applies to (`_root._io`, `_parent._io`, a field's sub-stream) |
| `target` | Pointer sugar on an integer field: `{ pos: expr, type: t, size?: expr, io?: expr }` creates a navigable child `→ target` (Ctrl+click in the hex view jumps) |
| `value` | Computed value (instances only) |
| `process` | Transform of the field's bytes before parsing the type: `zlib`, `deflate`, `gzip`, `zstd`, `lz4`, `xz`, `lzma`, `bzip2`, `brotli`, `base64`, `hex`, `xor(key)`, `rol(n)`, `ror(n)`, `aes_cbc(key, iv)`, `lua:<function>` |
| `enum` / `flags` | Map the value through `enums.<name>` / `flags.<name>` (bit-set display: `IMAGE_FILE_EXECUTABLE_IMAGE \| LARGE_ADDRESS_AWARE`) |
| `bits` | Named bit-fields of an integer: `[{ id, width, enum?, flags? }]`, packed from bit 0 (`bit-endian: le`) or bit 7 (`be`) |
| `valid` | Per-field validation: `eq`, `any-of`, `min`, `max`, `expr`, plus `severity: error \| warn` (default `error` for `eq`/`contents`, else `warn`) and `message` |
| `contents` | Exact bytes (Kaitai), e.g. `[0x89, "PNG", 0x0D, 0x0A, 0x1A, 0x0A]`. Shorthand for `type: bytes` + `size` + `valid.eq`. |
| `align` | Align the stream position before reading (`align: 4`) |
| `doc` | Text shown as the tooltip and in the Structure panel's description column |
| `display` | Display hints, see below |

**Primitive types:**

| Type | Meaning |
|---|---|
| `u1 u2 u4 u8`, `s1 s2 s4 s8` (+ `le`/`be` suffix to override, e.g. `u4le`) | Integers (Kaitai naming) |
| `f2 f4 f8`, `bf2` (+ suffix) | IEEE half/single/double, bfloat16 |
| `b1` … `b64` | Bit-sized unsigned integers read from the bit stream |
| `bytes` | Raw bytes (needs `size`, `size-eos`, `terminator` or `contents`) |
| `str`, `strz` | String with `size`/`size-eos`/`terminator`; `strz` = terminator 0 |
| `uleb128`, `sleb128`, `vlq_be` | Variable-length integers |
| `guid` (MS mixed-endian), `uuid` (RFC 9562 big-endian) | 16-byte identifiers |
| `fourcc` | 4-byte code shown as text with hex fallback |
| `dos_time`, `dos_date`, `filetime`, `unix32`, `unix64`, `unix64_ms`, `hfs_time`, `ntp64` | Timestamps (decoded via the Data Inspector decoders in `src/core/inspector`) |
| `ipv4`, `ipv6`, `mac48` | Network addresses |
| `rgb565`, `rgb24`, `bgr24`, `rgba32`, `bgra32`, `argb32` | Colours (swatch in the tree) |
| `fixed16_16`, `fixed2_14`, `fixed8_8` | Fixed-point values |

The same type names are used by the Data Inspector. `display.inspector` therefore maps a field to an inspector type, and the inspector shows "PNG ▸ IHDR ▸ width" alongside the raw interpretations.

**Display hints** (`display:` on a field, type or format):

| Key | Values |
|---|---|
| `role` | Colour role. Themes map each role to a tint and pick contrast automatically. Roles: `magic`, `header`, `length`, `offset` (pointers), `checksum`, `string`, `code`, `data`, `table`, `padding`, `reserved`, `timestamp`, `flags`, `error`. |
| `color` | Explicit `#rrggbb` (discouraged; it breaks themes). |
| `format` | `hex`, `dec`, `oct`, `bin`, `char`, `hexdump`, `ip`, `size` (human units), `rgb` |
| `label` | Template for the tree row of composite/array items, e.g. `"{type} · {length} B"`; fields are referenced by name, and `{_index}` is allowed |
| `highlight` | `true` = draw a border around the field's bytes in the hex view (important fields) |
| `collapsed` | Default collapsed state in the Structure panel |
| `hidden` | Parse but do not show (helper fields) |
| `inspector` | Data Inspector type for this field (`dos_time`, `f4be`, …) |

**HXE expressions** are the HNxHex expression language. It is shared with Go To (§5), the Find dialog's numeric input and the detectors. It is implemented once in `src/core/expr/` and extended by `hnxformat` with field-path resolution.

- **Literals.**
  - Integers: decimal `1_000`, `0x1F`, `0o17`, `0b1010`.
  - Size suffixes: `4K`/`4KiB` = 4096, `1M`/`1MiB`, `1G`/`1GiB`, `512s` (sectors, in disk mode).
  - Characters `'A'` and strings `"IEND"`. Byte arrays: `[0x50, 0x4B]`. Booleans `true`/`false`.
- **Operators**, in C precedence: `?:`, `||`, `&&`, `|`, `^`, `&`, `== !=`, `< <= > >=`, `<< >>`, `+ -`, `* / %`, unary `- ! ~`, then `[]`, `.`, call.
  - Arithmetic is 64-bit two's complement. Signedness follows the operands, as in C with unsigned promotion.
  - Division by zero is an evaluation error naming the expression.
- **Names.**
  - Fields of the current type and its instances; parameters.
  - `_parent`, `_root`, `_io` (`.pos`, `.size`, `.eof`), `_index` (repeat index), `_` (element in `repeat-until`), `_sizeof` (size of the current object so far).
  - Qualified enum values: `machine::amd64`.
  - Arrays: `chunks[0]`, `chunks[-1]`, `chunks.size`.
- **Built-in functions.**
  - Reads: `u8(off)`, `u16le(off)`, `u32be(off)`, `u64le(off)`… (absolute reads from the root stream, used by detectors and Go To).
  - Size and position: `sizeof(type)`, `offsetof(field)`, `align(x, n)`.
  - Arithmetic: `min`, `max`, `abs`.
  - Byte and string helpers: `bytes_eq(a, b)`, `str(bytes, encoding)`.
  - Checksums: `crc32(bytes…)`, `adler32(bytes…)`.
  - Lookups: `contains(array, value)`, `find(array, field, value)`. `find` returns the first element whose field equals the value.
  - Stream search: `_io.find(bytes, from, to)` and `_io.rfind(bytes, from, to)` return the absolute offset of the first or last match, or -1 (used for trailer-anchored formats such as the ZIP EOCD).
  - Kaitai compatibility methods: `.size`, `.length`, `.to_i`, `.to_s(encoding)`, `.first`, `.last`, `.min`, `.max`, `.reverse`, `.as<type>`.
- **Script calls.** `lua.<function>(args…)` calls a function exported by the format's script (§6.6).
- **Field paths** are also valid Go To input once a format is applied. The first segment is the format id (or `_root`), e.g. `pe.optional_header.address_of_entry_point` or `png.chunks[3].body`. A path resolves to the field's start offset, `.end` and `.size` give its end and length, and `value(png.chunks[3].length)` reads the field's value. Go To adds its own symbols on top of HXE (§5.15): `$` (caret), `$sel`, `end`, `size`, `@bookmark_name`, `sector:N`/`lba:N`, and a leading `+`/`-` for caret-relative jumps. Script functions such as `lua.rva2off(...)` are allowed when the applied format exposes them.

**Laziness and limits.**

- `seq` fields are parsed when their parent is materialised.
- `instances` are parsed when first accessed: by the tree, an expression or a view.
- `repeat` arrays materialise in pages of 1024 elements, so a ZIP with 2 M entries opens instantly.
- Limits per parse:
  - Recursion depth ≤ 256.
  - ≤ 200 000 materialised nodes per document; collapsed subtrees are evicted LRU and re-parsed on demand.
  - `repeat` ≤ 10 M iterations unless the def sets a higher `max-repeat`.
  - Decompressed `process` output ≤ 512 MiB per document, with a ratio ≤ 1:1000 per stream.
  - Lua budgets as in §6.6.
- Exceeding a limit produces a positioned error node instead of a crash or hang (§6.9).

### 6.4 Detection

```yaml
detect:
  priority: 50                      # tie-breaker (0–100); specific formats > generic containers
  magic:                            # all entries of one rule must match; any rule may match
    - { at: 0, bytes: "89 50 4E 47 0D 0A 1A 0A" }       # hex, ?? and nibble wildcards (4?) allowed
    - { at: 0, text: "%PDF-", within: 1024 }           # search window
    - { at: "u32le(0x3C)", bytes: "50 45 00 00", when: "u32le(0x3C) < 0x10000" }  # expression offset (stage 2)
  extensions-boost: 0.1             # added when the file extension matches
  validate: [ihdr_valid]            # instance names that must evaluate true (structural confirmation, 10 ms budget)
  subranges: true                   # may also be detected at non-zero offsets (classifier whole-file scan, carving)
```

How detection runs:

1. **Index.** `MagicIndex` compiles every constant-offset `bytes`/`text` rule of every loaded format and detector into one Aho-Corasick automaton with offset constraints.
2. **Candidates.** Detection on open scans the first 64 KiB plus the last 64 KiB (for trailer-anchored formats such as ZIP's End Of Central Directory, declared with `at: "-22"`, which counts from the end). This yields the candidate formats.
3. **Stage 2.** Expression-offset rules and `validate` instances are evaluated for each candidate.
4. **Score.** Magic length, validate success, priority and the extension boost combine into a score.
5. **Apply.** The best match above 0.6 is auto-applied (setting: *Auto-apply formats*). Others are listed in the Structure panel's format picker with their scores, the way TrID ranks matches. *Format ▸ Apply Format…* applies a format at the cursor or selection (Synalyze It!/010 behaviour).

### 6.5 Annotated example: PNG (complete)

```yaml
# formats/image/png.hnxfmt.yaml
hnxfmt: 1
id: png
name: Portable Network Graphics
version: 1.0.0
license: CC0-1.0
category: image
mime: [image/png, image/apng]
extensions: [png, apng]
references: ["https://www.w3.org/TR/png-3/"]
endian: be                                   # ① PNG is big-endian throughout
encoding: ISO-8859-1                         #   tEXt keywords/values are Latin-1
detect:
  priority: 80
  magic:
    - { at: 0, bytes: "89 50 4E 47 0D 0A 1A 0A" }
  validate: [first_is_ihdr]                  # ② structural confirmation beyond magic
root: png_file

types:
  png_file:
    seq:
      - id: signature
        contents: [0x89, "PNG", 0x0D, 0x0A, 0x1A, 0x0A]
        display: { role: magic }
      - id: chunks
        type: chunk
        repeat: until
        repeat-until: _.type == "IEND" || _io.eof          # ③ `_` = the chunk just read
        display: { label: "{type} · {length} B" }          #   tree rows read "IHDR · 13 B"
    instances:
      first_is_ihdr:
        value: chunks.size > 0 && chunks[0].type == "IHDR"
        display: { hidden: true }
      ihdr:
        value: chunks[0].body                               # ④ convenience alias for views/expressions
        display: { hidden: true }

  chunk:
    seq:
      - id: length
        type: u4
        valid: { max: 0x7FFFFFFF, message: "chunk length exceeds 2^31-1" }
        display: { role: length }
      - id: type
        type: str
        size: 4
        encoding: ASCII
        display: { role: header, highlight: true }
      - id: body
        size: length                                        # ⑤ sub-stream: body can never overrun the chunk
        type:
          switch-on: type
          cases:
            '"IHDR"': ihdr
            '"PLTE"': plte
            '"tEXt"': text_chunk
            '"zTXt"': ztxt_chunk
            '"tIME"': time_chunk
            '"pHYs"': phys
            _: bytes                                         #   unknown chunks stay raw (IDAT included)
        display: { role: data }
      - id: crc
        type: u4
        display: { role: checksum, format: hex }
    instances:
      crc_ok:
        value: crc32(type, body._raw) == crc                 # ⑥ _raw = bytes of a field before typing
        display: { role: checksum }
      critical:
        value: (type[0] & 0x20) == 0                         #   ancillary bit (bit 5 of first byte)
      crc_check:
        value: crc_ok
        valid: { eq: true, severity: warn, message: "CRC mismatch" }   # ⑦ warn: keep parsing damaged files
        display: { hidden: true }

  ihdr:
    seq:
      - { id: width,  type: u4, valid: { min: 1 } }
      - { id: height, type: u4, valid: { min: 1 } }
      - { id: bit_depth, type: u1, valid: { any-of: [1, 2, 4, 8, 16] } }
      - { id: color_type, type: u1, enum: color_type }
      - { id: compression_method, type: u1, valid: { eq: 0 } }
      - { id: filter_method, type: u1, valid: { eq: 0 } }
      - { id: interlace_method, type: u1, enum: interlace }

  plte:
    seq:
      - id: entries
        type: rgb24                                          # ⑧ primitive colour type → swatches in the tree
        repeat: eos

  text_chunk:
    seq:
      - { id: keyword, type: strz, valid: { expr: "keyword.length >= 1 && keyword.length <= 79" } }
      - { id: text, type: str, size-eos: true }

  ztxt_chunk:
    seq:
      - { id: keyword, type: strz }
      - { id: compression_method, type: u1, valid: { eq: 0 } }
      - id: text
        type: str
        size-eos: true
        process: zlib                                        # ⑨ decompress, then parse; tree shows decoded text,
                                                             #   hex view maps the field to its compressed bytes
  time_chunk:
    seq:
      - { id: year, type: u2 }
      - { id: month, type: u1, valid: { min: 1, max: 12 } }
      - { id: day, type: u1, valid: { min: 1, max: 31 } }
      - { id: hour, type: u1, valid: { max: 23 } }
      - { id: minute, type: u1, valid: { max: 59 } }
      - { id: second, type: u1, valid: { max: 60 } }

  phys:
    seq:
      - { id: pixels_per_unit_x, type: u4 }
      - { id: pixels_per_unit_y, type: u4 }
      - { id: unit, type: u1, enum: phys_unit }

enums:
  color_type: { 0: greyscale, 2: truecolor, 3: indexed, 4: greyscale_alpha, 6: truecolor_alpha }
  interlace:  { 0: none, 1: adam7 }
  phys_unit:  { 0: unknown, 1: meter }

checks:                                                      # ⑩ format-level rules → Structure panel "Problems"
  - expr: chunks[-1].type == "IEND"
    severity: warn
    message: "file does not end with IEND (truncated?)"
  - expr: "!(ihdr.color_type == color_type::indexed) || contains(chunks.map(type), \"PLTE\")"
    severity: error
    message: "indexed image without PLTE"

interesting:                                                 # ⑪ named offsets: Structure panel group, Go To completion
  - { id: image_header, name: "Image header", at: offsetof(chunks[0].body) }
  - { id: first_idat, name: "First IDAT", at: "offsetof(find(chunks, type, \"IDAT\"))", kind: data }

views:                                                       # ⑫ custom views (§6.7)
  - { id: preview, title: "Image preview", kind: image, source: { whole-file: true }, codec: png }
  - { id: palette, title: "Palette", kind: palette, source: "find(chunks, type, \"PLTE\").body.entries", if: "ihdr.color_type == color_type::indexed" }
```

Notes on the numbered marks:

- **①** Defaults cascade: format → type (`endian:` on a type) → field suffix (`u4le`).
- **②** `validate` turns "starts with the right 8 bytes" into "has a plausible IHDR". This matters because the classifier also uses format definitions to validate structure at arbitrary offsets.
- **③ ④ ⑥** These are plain HXE. Every field path is visible to Go To once the format is applied (`chunks[2].crc`).
- **⑤** `size:` on a typed field creates a bounded sub-stream. Overruns become positioned errors and never read neighbouring chunks.
- **⑦** `severity: warn` keeps damaged files fully navigable: the problem is listed and the field is tinted with the `error` role.
- **⑧** Typed primitives (colours, timestamps, GUIDs) render with rich previews and map to Data Inspector types.
- **⑨** Process chains keep a two-level mapping: tree nodes inside the decoded stream map back to the compressed range of the field (whole-field highlight), because decompressed offsets cannot map to individual compressed bytes.
- **⑩** Problems are clickable and jump to the failing field.
- **⑪** These offsets appear as Go To completions.
- **⑫** Each view appears as a tab in the *Format Views* dock.

### 6.6 Annotated example: PE/COFF (partial — DOS header, Rich header via Lua, NT headers, sections, imports)

```yaml
# formats/executable/pe.hnxfmt.yaml  (excerpt)
hnxfmt: 1
id: pe
name: Portable Executable (PE/COFF)
version: 0.4.0
license: CC0-1.0
category: executable
mime: [application/vnd.microsoft.portable-executable]
extensions: [exe, dll, sys, efi, ocx, scr, cpl]
references: ["https://learn.microsoft.com/windows/win32/debug/pe-format"]
endian: le
imports: [common/guid]
script: pe.lua                                               # ① Rich header and RVA mapping live in Lua
detect:
  priority: 70
  magic:
    - { at: 0, bytes: "4D 5A" }
    - { at: "u32le(0x3C)", bytes: "50 45 00 00", when: "u32le(0x3C) >= 0x40 && u32le(0x3C) < 0x10000" }
root: pe_file

types:
  pe_file:
    seq:
      - { id: dos, type: dos_header }
      - id: dos_stub
        size: dos.e_lfanew - _io.pos
        type: bytes
        display: { role: code, collapsed: true }
    instances:
      rich:
        pos: 0x80
        size: dos.e_lfanew - 0x80
        type: lua:parse_rich                                 # ② a type implemented by a script function
        if: lua.has_rich(dos.e_lfanew)
      nt:
        pos: dos.e_lfanew
        type: nt_headers
      sections:
        pos: dos.e_lfanew + 24 + nt.file_header.size_of_optional_header
        type: section_header
        repeat: expr
        repeat-expr: nt.file_header.number_of_sections
        display: { label: "{name} · RVA {virtual_address:x} · {size_of_raw_data} B" }
      imports:
        pos: lua.rva2off(nt.optional.data_directories[1].virtual_address)     # ③ script function in HXE
        type: import_descriptor
        repeat: until
        repeat-until: _.original_first_thunk == 0 && _.name_rva == 0
        if: nt.optional.data_directories.size > 1 && nt.optional.data_directories[1].size > 0
      entry_point:
        value: lua.rva2off(nt.optional.address_of_entry_point)
        display: { format: hex }

  dos_header:
    seq:
      - { id: e_magic, contents: "MZ", display: { role: magic } }
      - { id: e_cblp, type: u2 }
      - { id: e_cp, type: u2 }
      - { id: reserved, size: 0x36, display: { role: reserved, collapsed: true } }   # e_crlc … e_res2
      - id: e_lfanew
        type: u4
        target: { pos: e_lfanew, type: nt_headers }                                # ④ pointer → navigable child
        valid: { min: 0x40, message: "e_lfanew points into the DOS header" }
        display: { role: offset, highlight: true }

  nt_headers:
    seq:
      - { id: signature, contents: [0x50, 0x45, 0, 0], display: { role: magic } }
      - { id: file_header, type: coff_header }
      - id: optional
        size: file_header.size_of_optional_header
        type:
          switch-on: _io.size >= 2 ? u16le(_io.pos_abs) : 0  # ⑤ peek magic to choose PE32 vs PE32+
          cases:
            0x10b: optional_header(false)
            0x20b: optional_header(true)
            _: bytes

  coff_header:
    seq:
      - { id: machine, type: u2, enum: machine, display: { highlight: true } }
      - { id: number_of_sections, type: u2, valid: { max: 96, severity: warn } }
      - { id: time_date_stamp, type: unix32 }
      - { id: pointer_to_symbol_table, type: u4, display: { role: offset } }
      - { id: number_of_symbols, type: u4 }
      - { id: size_of_optional_header, type: u2, display: { role: length } }
      - { id: characteristics, type: u2, flags: file_characteristics }

  optional_header:
    params: [{ id: is_pe32plus, type: bool }]               # ⑥ Kaitai-style type parameters
    seq:
      - { id: magic, type: u2, enum: optional_magic }
      - { id: linker_version, type: u2 }
      - { id: size_of_code, type: u4 }
      - { id: size_of_initialized_data, type: u4 }
      - { id: size_of_uninitialized_data, type: u4 }
      - { id: address_of_entry_point, type: u4, display: { role: offset, highlight: true } }
      - { id: base_of_code, type: u4 }
      - { id: base_of_data, type: u4, if: "!is_pe32plus" }
      - { id: image_base, type: "is_pe32plus ? u8 : u4" }  # ⑦ conditional type via HXE
      - { id: section_alignment, type: u4 }
      - { id: file_alignment, type: u4 }
      - { id: versions, size: 16, display: { collapsed: true } }
      - { id: size_of_image, type: u4 }
      - { id: size_of_headers, type: u4 }
      - { id: checksum, type: u4, display: { role: checksum, format: hex } }
      - { id: subsystem, type: u2, enum: subsystem }
      - { id: dll_characteristics, type: u2, flags: dll_characteristics }
      - { id: stack_heap, size: "is_pe32plus ? 32 : 16", display: { collapsed: true } }
      - { id: loader_flags, type: u4 }
      - { id: number_of_rva_and_sizes, type: u4, valid: { max: 16, severity: warn } }
      - id: data_directories
        type: data_directory
        repeat: expr
        repeat-expr: min(number_of_rva_and_sizes, 16)
        display: { label: "{_index} · {lua.dir_name(_index)} · RVA {virtual_address:x}" }

  data_directory:
    seq:
      - { id: virtual_address, type: u4, display: { role: offset } }
      - { id: size, type: u4, display: { role: length } }

  section_header:
    seq:
      - { id: name, type: str, size: 8, encoding: ASCII, pad-right: 0, display: { highlight: true } }
      - { id: virtual_size, type: u4 }
      - { id: virtual_address, type: u4, display: { role: offset } }
      - { id: size_of_raw_data, type: u4, display: { role: length } }
      - id: pointer_to_raw_data
        type: u4
        target: { pos: pointer_to_raw_data, size: size_of_raw_data, type: bytes }
        display: { role: offset }
      - { id: relocs_and_lines, size: 12, display: { collapsed: true } }
      - { id: characteristics, type: u4, flags: section_characteristics }

  import_descriptor:
    seq:
      - { id: original_first_thunk, type: u4 }
      - { id: time_date_stamp, type: u4 }
      - { id: forwarder_chain, type: u4 }
      - { id: name_rva, type: u4 }
      - { id: first_thunk, type: u4 }
    instances:
      dll_name:
        pos: lua.rva2off(name_rva)
        io: _root._io
        type: strz
        if: name_rva != 0
    display: { label: "{dll_name}" }

enums:
  machine: { 0x14c: i386, 0x8664: amd64, 0x1c0: arm, 0x1c4: armnt, 0xaa64: arm64, 0x5064: riscv64, 0x200: ia64 }
  optional_magic: { 0x10b: pe32, 0x20b: pe32plus, 0x107: rom }
  subsystem: { 1: native, 2: windows_gui, 3: windows_cui, 10: efi_application, 11: efi_boot_service_driver }
flags:
  file_characteristics: { 0x0001: relocs_stripped, 0x0002: executable_image, 0x0020: large_address_aware, 0x2000: dll }
  dll_characteristics: { 0x0020: high_entropy_va, 0x0040: dynamic_base, 0x0100: nx_compat, 0x4000: guard_cf }
  section_characteristics: { 0x20: code, 0x40: initialized_data, 0x20000000: mem_execute, 0x40000000: mem_read, 0x80000000: mem_write }

interesting:
  - { id: entry, name: "Entry point", at: entry_point, kind: code }
  - { id: nt, name: "NT headers", at: dos.e_lfanew, kind: header }

exports:                                                       # ⑧ machine-readable tables for other subsystems
  sections:                                                    #   disassembly panel maps RVAs/VAs; carving uses ranges
    rows: sections
    columns: { name: name, file_offset: pointer_to_raw_data, file_size: size_of_raw_data,
               address: "nt.optional.image_base + virtual_address", flags: characteristics }

views:
  - { id: imports, title: "Imports", kind: table, rows: imports, columns: { DLL: dll_name, IAT: "first_thunk:x" } }
  - { id: entry_disasm, title: "Entry point", kind: disassembly, at: entry_point,
      arch: "nt.file_header.machine == machine::amd64 ? \"x86-64\" : nt.file_header.machine == machine::arm64 ? \"arm64\" : \"x86\"",
      address: "nt.optional.image_base + nt.optional.address_of_entry_point" }
```

```lua
-- formats/executable/pe.lua  (excerpt) — runs in the sandbox (§6.6.1, §8)
local M = {}

-- ③ RVA → file offset, used from HXE as lua.rva2off(rva)
function M.rva2off(ctx, rva)
  for _, s in ipairs(ctx.root.sections) do                 -- node access is lazy and read-only
    local va, vs = s.virtual_address, math.max(s.virtual_size, s.size_of_raw_data)
    if rva >= va and rva < va + vs then
      return s.pointer_to_raw_data + (rva - va)
    end
  end
  return rva                                               -- headers: RVA == offset
end

function M.has_rich(ctx, e_lfanew)
  local io = ctx.root_io
  for off = 0x80, e_lfanew - 8, 4 do
    if io:read_at(off, 4) == "Rich" then return true end
  end
  return false
end

local DIRS = { [0]="Export","Import","Resource","Exception","Security","BaseReloc","Debug","Architecture",
               "GlobalPtr","TLS","LoadConfig","BoundImport","IAT","DelayImport","CLR","Reserved" }
function M.dir_name(ctx, i) return DIRS[i] or "?" end

-- ② a script-defined type: emits fields so they get offsets, colours and tree rows like declarative ones
function M.parse_rich(ctx)
  local io = ctx.io                                         -- bounded to [0x80, e_lfanew)
  local rich_at
  for off = 0, io:size() - 8, 4 do
    if io:read_at(off, 4) == "Rich" then rich_at = off break end
  end
  if not rich_at then return ctx:error("no 'Rich' marker") end
  local key = io:u32le_at(rich_at + 4)
  ctx:emit{ id = "xor_key", at = rich_at + 4, type = "u4le", display = { role = "checksum", format = "hex" } }
  local entries = ctx:begin_array("entries", 16, "{product_id} build {build} × {count}")
  for off = 16, rich_at - 8, 8 do                           -- skip "DanS" + 3 padding dwords
    local a, b = io:u32le_at(off) ~ key, io:u32le_at(off + 4) ~ key
    entries:item{ at = off, size = 8, fields = {
      product_id = (a >> 16), build = (a & 0xFFFF), count = b } }  -- decoded (virtual) values, mapped to [off, off+8)
  end
  entries:finish()
end

return M
```

Notes on the numbered marks:

- **②** Script types are regular nodes: offsets, colouring, selection and Go To work unchanged. Values computed by the script (the XOR-decoded Rich entries) are marked "decoded" in the tree.
- **③** HXE can call exported script functions, so most of the file stays declarative.
- **⑤** `_io.pos_abs` is the absolute position, so the switch peeks without consuming bytes.
- **⑥ ⑦** Type parameters and conditional types cover PE32 vs PE32+ without duplicating the whole header.
- **⑧** `exports` is how formats feed other subsystems:
  - `partitions` → disk mode (§4.12).
  - `sections` and `symbols` → disassembly and the classifier.
  - `files` → archive/carving lists.

#### 6.6.1 Script API surface (Lua 5.4, API v1)

The sandbox itself (allocator cap, instruction budget, removed libraries) is specified in §8.6. Script authors see the following.

| Area | API |
|---|---|
| Module | The script returns a table `M`. Exported functions take `ctx` first. Kinds: type parsers (`type: lua:<fn>`), value functions (`lua.<fn>(…)` in HXE), process transforms (`process: lua:<fn>`), validators (`valid: { lua: <fn> }`) and detectors (§6.8). |
| `hnx.api_version` | `1`. Scripts may require a minimum: `if hnx.api_version < 1 then … end`. |
| `ctx.io` (stream bounded to the current field or type) | `:size()`, `:pos()`, `:seek(n)`, `:eof()`, `:read(n)` → Lua string of bytes, `:read_at(off, n)`, `:peek(n)`. Integers: `:u8() :u16le() :u16be() :u32le() :u32be() :u64le() :u64be() :s8() … :s64be()`, plus `_at(off)` variants. Floats: `:f32le() :f64le()` (+ be). Varints: `:uleb128() :sleb128()`. Bits: `:bits(n)`. `:substream(off, len)`. |
| `ctx.root_io`, `ctx.parent_io` | The same API over the whole document and over the parent's stream |
| Node access | `ctx.root`, `ctx.parent` and `ctx.this` give lazy read-only views of parse nodes. Fields are reached by name (`ctx.root.nt.file_header.machine`); arrays index from 1 with `#arr` as length (Lua convention, documented). `node:_offset()`, `node:_size()`, `node:_path()`, `node:_raw()`. |
| Emitting structure | `ctx:emit{ id, type, at?, size?, enum?, flags?, display?, doc? }` parses and adds a field (`type` may be any primitive or user type). `ctx:emit_value{ id, value, at, size }` adds a virtual decoded field. `ctx:begin_array(id, max, label)` → `arr:item{…}`, `arr:finish()`. `ctx:error(msg)` and `ctx:warn(msg)` give positioned diagnostics. |
| Utilities | Checksums: `hnx.crc32(s, init?)`, `hnx.crc(name, s)` (any reveng catalogue name, e.g. `"CRC-16/XMODEM"`), `hnx.adler32(s)`, `hnx.hash(alg, s)` (`md5 sha1 sha256 …`). Decoding: `hnx.decompress(codec, s, max_out)` and `hnx.decode(codec_name, s)` (text → UTF-8). Packing: `string.unpack/pack` (64-bit integers work natively in Lua 5.4). Logging: `hnx.log(level, msg)` (→ Log panel). |
| Not available | `io`, `os` (except `os.clock`), `package`, `require` (scripts are single-module; shared helpers live in `formats/common/*.lua` and are loaded with `hnx.import("common/pe_util")`, resolved by the registry), `load` of bytecode, `debug`, `collectgarbage` options other than `count`, coroutines across yields into C. |
| Budgets (defaults, per call) | 50 ms wall time. 10 M VM instructions (count hook every 10 000). 64 MiB allocator cap per Lua state. 10 000 emitted nodes per call. Exceeding any budget raises `budget exceeded (time\|instructions\|memory\|nodes)` as a positioned error. The rest of the tree stays usable. |

Why Lua 5.4 (full table in §3):

- **Sandboxing.** A custom `lua_Alloc` caps memory, `lua_sethook` counts instructions, and the standard libraries can be removed piece by piece.
- **Bytes.** Native 64-bit integers and bit operators (`~ & | << >>`) make binary parsing natural; Lua 5.3+ fixed the old double-only numbers.
- **Integration.** About 250 KB of C and trivial embedding.
- **LLM familiarity.** LLMs write good Lua from game modding and Neovim corpora.

Luau was the runner-up for its sandbox model but lacks 64-bit integers. QuickJS-ng was rejected because JS numbers make byte maths error-prone (BigInt is awkward).

### 6.7 View API

Views are **data-only descriptions** (`src/format/views/ViewSpec.hpp`). A format cannot run UI code: the UI owns the renderers, which keeps the attack surface small and makes views work in the CLI (`hnxhex-fmt parse --views` emits view data as JSON).

```yaml
views:
  - id: <unique within format>
    title: <tab title>
    kind: image | raw-pixels | table | string-table | disassembly | waveform | palette | hex | text
    if: <HXE, optional>          # view offered only when true
    # kind-specific keys:
```

| Kind | Keys | Renderer (UI) |
|---|---|---|
| `image` | `source` (`{whole-file: true}` \| field path \| `lua:<fn>` returning bytes), `codec` (`png`, `jpeg`, `gif`, `bmp`, `webp`, `tiff`, `ico`) | Decodes through Qt image plugins **in a separate, short-lived child process** (`hnxhex --decode-image`, seccomp-restricted, 256 MiB / 2 s limits). Image decoders are a classic attack surface, so they never run in the main process. Max 16 384² pixels. |
| `raw-pixels` | `source`, `width`, `height`, `stride`, `pixel-format` (`gray8`, `rgb565`, `rgb24`, `bgra32`, `indexed8` + `palette:`), `bottom-up` | The same bitmap renderer as the Visualization panel's bitmap view (§5) |
| `table` / `string-table` | `rows` (array path or `lua:<fn>` returning a list of tables), `columns` (`{ title: expr }`, with format suffixes `:x` hex, `:d`, `:s`), `jump` (expr giving the offset for double-click; default the row node's offset) | `QTableView` with sorting, filter box and copy-as-CSV |
| `disassembly` | `at` (file offset), `size` (default 4 KiB), `arch` (`x86`, `x86-64`, `arm`, `thumb`, `arm64`, `riscv32`, `riscv64`, `mips32`, `mips64` + endianness), `address` (virtual address of `at`) | The Disassembly panel engine (Capstone) in an embedded view, synchronised with the hex view |
| `waveform` | `source` (field), `channels`, `sample-format` (`u8`, `s16le`, `s24le`, `s32le`, `f32le`, + be variants), `rate` | Min/max envelope per pixel column, zoomable, cursor sync. No audio playback in 1.0. |
| `palette` | `source` (array of colour-typed fields or raw bytes + `pixel-format`) | Swatch grid; hovering shows the index and value; clicking jumps |
| `hex` | `source` (field, typically a `process`ed one) | A nested read-only HexView over the decoded bytes (`MemorySource`), with *Open as new tab* |
| `text` | `source`, `encoding`, `syntax` (`none`, `xml`, `json`, `ini`) | Read-only text viewer with line numbers |

Views are listed in the Structure panel (*Views ▸*) and open as tabs inside the **Format Views** dock. View data is computed on the CPU pool under the same budgets as parsing.

### 6.8 Detector API (classifier plugins)

Detectors share the loader, HXE, Lua sandbox, registry and hot reload with formats. They are what the classifier (§4.11) uses to produce verdicts.

```yaml
# detectors/zlib_stream.hnxdet.yaml
hnxdet: 1
id: zlib_stream
label: "zlib stream"
category: compressed             # compressed | encrypted_random | executable_code | text | encoding | image | audio |
                                 # structure | padding | crypto_constant | container
license: CC0-1.0
verdicts: [zlib]                 # verdict ids from the catalogue (§6.8.1)
carvable: true
when:                            # cheap gates (any failing gate → score 0, no further work)
  magic: [{ at: 0, bytes: "78 (01|5E|9C|DA)" }]          # byte alternatives allowed in detectors
  expr: "(u16be(0) % 31) == 0"                            # FCHECK
  features: { entropy: { min: 5.5 } }                     # bits/byte over the window
evidence:                        # each item produces evidence text + a sub-score
  - trial-decode: { codec: zlib, max-in: 64K, min-out: 32, max-ratio: 1000 }
  - expr: { test: "((u8(1) >> 5) & 1) == 0", text: "no preset dictionary" }
score:
  base: 0.2
  weights: { trial-decode: 0.7, expr: 0.1 }
range:
  start: 0
  end: decoder                   # decoder | format | expr:<HXE> | stats (CUSUM segment end)
```

- **Signals available to `features:`** (computed once per window by `BlockStats`):
  - `entropy`, `chi2`, `serial_correlation`
  - `printable_ratio`, `zero_ratio`, `ff_ratio`
  - `utf8_valid_ratio`, `utf16le_valid_ratio`, `utf16be_valid_ratio`
  - `base64_ratio`, `hex_ratio`, `longest_run`
  - `histogram[n]`, `distinct_bytes`
  - `code_x86_64`, `code_arm64`, `code_thumb`, `code_riscv` (Capstone valid-decode coverage, §4.11)
- **Evidence kinds:**
  - `trial-decode` (codecs from §3 D14).
  - `format` (`{ id: pe, budget: 10ms }`: structural validation through a format definition).
  - `expr`, `yara` (M7), `lua: <fn>`.
- **Lua detectors** implement `function M.detect(ctx) return score, { "evidence line", … }, range_end end`, with `ctx.io` over the window.
- **Calibration.** `score.weights` are starting values. `hnxhex-fmt classify --calibrate tests/golden/classifier/` fits logistic weights per detector on the labelled corpus and writes them to `detectors/_calibration.json`, which is versioned.

#### 6.8.1 Verdict catalogue

The catalogue covers every verdict the prompt lists. Each verdict id has a label, a category and a "specificity" used for tie-breaking: specific structures outrank generic statistical classes.

- **M4 core set** (shipped with the classifier):
  - Compressed streams: `zlib`, `deflate_raw`, `gzip`, `zstd`, `lz4_frame`, `xz`, `lzma_alone`, `bzip2`
  - Statistical: `random_or_encrypted`
  - Executable structure and code: `pe_dos_header`, `elf_program_headers`, `x86_64_code`, `arm64_code`
  - Text and encodings: `utf16le_text`, `ascii_text`, `base64_text`
  - Fill patterns: `zero_padding`, `erased_flash_ff`, `repeating_pattern`
  - Crypto and tables: `der_asn1`, `aes_sbox`, `sha256_k`, `crc32_table`
- **M8 completes the catalogue:**
  - Executable structure: `pe_section_table`, `elf_section_headers`, `mach_o_header`
  - Code: `x86_32_code`, `arm_thumb_code`, `riscv_code`
  - Text: `utf8_text`, `utf16be_text`, `hex_text`
  - Media payloads: `image_pixel_data` (via bitmap heuristics: row-periodic autocorrelation), `audio_pcm` (sample-delta smoothness)
  - Crypto and certificates: `x509_certificate`, `private_key_pem`
  - Archives and filesystems: `compressed_archive_member` (ZIP local header + valid stream), `filesystem_superblock`
  - Generic structure: `pointer_table` (monotonic aligned values within file size), `string_table`
  - Crypto constants: `crypto_constant_*` (MD5 T, SHA-1 K, ChaCha "expand 32-byte k", Blowfish P-array)

### 6.9 Errors (field path + offset, always)

All diagnostics use one format, shared by the CLI, Structure panel *Problems* list and Log panel:

```
<format-id>: <field.path> @ 0x<abs-offset> [<type>]: <message>
png: chunks[3].crc @ 0x0000021D [u4]: CRC mismatch (computed 0x1A2B3C4D, stored 0x00000000)
pe: sections[5].pointer_to_raw_data @ 0x000001F4 [u4]: target 0x7FFF0000 is beyond end of file (size 0x0004C000)
zip: entries[1022].body @ 0x01A3F000 [process zlib]: decompressed size exceeds limit 512 MiB (ratio 1:1000)
pe: rich @ 0x00000080 [lua:parse_rich]: budget exceeded (instructions) in pe.lua:31
```

Definition-load errors carry file, line and column from the YAML mark plus the schema path. Typos get a "did you mean" suggestion (Damerau-Levenshtein distance ≤ 2 against names in scope):

```
formats/image/png.hnxfmt.yaml:42:15: error: types.chunk.seq[2].size: unknown name 'lenght' (did you mean 'length'?)
formats/image/png.hnxfmt.yaml:12:3: error: detect.magic[0]: expected key 'bytes' or 'text', found 'byte'
```

The parse continues past errors where it can. A failing field becomes an error node covering the bytes it would have occupied (when the size is known) or a zero-size marker. Siblings that do not depend on it still parse.

### 6.10 Discovery, precedence and hot reload

Search paths, in increasing precedence:

1. Built-in: `${prefix}/share/hnxhex/formats` and `${prefix}/share/hnxhex/detectors`; inside Flatpak `/app/share/…`.
2. `$XDG_DATA_DIRS/hnxhex/formats` (system-wide add-ons).
3. User: `$XDG_DATA_HOME/hnxhex/formats` (default `~/.local/share/hnxhex/formats/`) and `…/detectors/`.
4. Project-local: `.hnxhex/formats/` and `.hnxhex/detectors/` in the target file's directory or the directory of its `.hnxproj`. These are **untrusted by default**. On first use an info bar asks *"This folder contains 3 format definitions (1 with scripts). Trust this folder?"*, and the answer is remembered per canonical path in settings. Without trust, declarative parts load but scripts are disabled.
5. Extra paths from Settings ▸ Formats and `HNXHEX_FORMAT_PATH` (colon-separated, for agents and CI).

Reload behaviour:

- **Watching.** `FormatRegistry` watches all paths with inotify (`IN_CLOSE_WRITE | IN_MOVED_TO | IN_DELETE | IN_CREATE`) and debounces for 200 ms.
- **Reload.** It re-validates the changed file and swaps the new `FormatDef` atomically (registry generation counter).
- **Re-parse.** Every document currently using that format re-parses in the background. It keeps the Structure panel's expansion state and selection by field path.
- **Invalid edits.** The previous version stays active and the errors appear in a Structure panel banner with *Show errors*.

This edit-save-see loop is what makes AI authoring fast: an agent edits the file and a human watching the window sees the tree update within ~300 ms.

### 6.11 CLI: `hnxhex-fmt`

Exit codes: `0` success, `1` validation/test failures, `2` usage error, `3` I/O error, `4` internal error. Output is JSON by default when stdout is not a TTY; `--json` forces JSON, `--quiet` suppresses informational lines, and `--color auto|always|never` controls colour. Argument parsing uses CLI11 ≥ 2.4. Every command accepts `--format-path <dir>` (repeatable) and `--no-builtin`.

| Command | Purpose | Output (JSON shape) |
|---|---|---|
| `hnxhex-fmt validate <def>…` | Schema (JSON Schema draft-07) + semantic checks (unknown names, type cycles, unreachable cases, missing `size` on `bytes`, expression type errors, script syntax via `luaL_loadbuffer`) | `{"file", "ok", "errors": [{"line","col","path","message","hint"}]}` |
| `hnxhex-fmt parse <def\|id> <sample> [--path a.b[2]] [--max-depth N] [--max-nodes N] [--no-offsets] [--partial] [--views] [--raw]` | Parses and prints the tree (or the subtree at `--path`) | `{"format","sample","size","root":{"name","type","offset","size","value","valid","enum","children":[…]},"errors":[{"path","offset","message"}],"truncated"}`, keys in fixed order. Values: integers as numbers (or as strings when > 2^53), bytes as hex strings (truncated to 64 B unless `--raw`). |
| `hnxhex-fmt detect <sample> [--all]` | Runs detection | `[{"id","score","evidence":[…]}]` sorted |
| `hnxhex-fmt classify <sample> [--range A:B] [--scan] [--calibrate DIR]` | Classifier at a range or whole-file scan (M4) | `{"candidates":[{"label","confidence","evidence","range"}]}` or `{"regions":[…]}` |
| `hnxhex-fmt test <def\|dir>… [--update] [--filter GLOB]` | Golden tests: for each `<id>.tests/<sample>`, parse and compare with `<sample>.expected.json` (exact by default; subset mode when the expected file has `"$match": "subset"`); also runs `<sample>.test.yaml` assertions (`expect: { "chunks[0].body.width": 1, problems: 0 }`) | TAP-like text or `{"passed","failed","results":[{"sample","ok","diff"}]}`; `--update` rewrites expected files (refuses if validation fails) |
| `hnxhex-fmt import-ksy <file.ksy>… [-o DIR] [--license-check]` | Translates Kaitai to `.hnxfmt.yaml` (§6.12), records `source:` and licence, prints unsupported constructs as warnings with `.ksy` line numbers | Written files + report |
| `hnxhex-fmt schema [--detector]` | Prints the JSON Schema (for editors: `# yaml-language-server: $schema=…`) | Schema JSON |
| `hnxhex-fmt list [--detectors] [--paths]` | Lists loaded formats/detectors with source path and override status | Table / JSON |

The CLI links `hnxcore`, `hnxformat` and (for `classify`) `hnxanalysis` only, so it runs in CI containers and agent sandboxes without a display.

### 6.12 Third-party definition compatibility and licensing

| Source | Decision | How | Licensing |
|---|---|---|---|
| **Kaitai Struct `.ksy`** | **Import (static translation)** in M3; bundle a curated subset | `KsyImporter` maps `meta` → top-level keys, `seq`/`instances`/`types`/`enums`/`params`/`switch-on`/`repeat*`/`process` (zlib, xor, rotate) / `valid` / `contents` / `doc` / `-webide-representation` → `display.label`, and bit-sized ints. Kaitai expressions are rewritten into HXE (method calls → built-ins). Unsupported: `process` with custom classes (→ Lua stub `lua:<name>` with a `TODO` and a warning), `ks-opaque-types` (→ error), and `to-string` (→ ignored). Coverage target: ≥ 85 % of gallery files translate and pass `validate` without manual edits; measured in CI by `tools/fetch_ksy.py --check` against a pinned gallery commit. | Gallery files carry per-file licences in `meta/license`. Only files with GPL-3.0-compatible licences (CC0-1.0, MIT, Apache-2.0, BSD-2/3-Clause, Unlicense, Zlib, GPL-3.0-or-later) are bundled. Each imported file records `source: {kind: ksy, url, commit, license}`, and the SPDX id goes into `license:` and `REUSE.toml`. GPL-2.0-only and unknown-licence files are skipped and listed in the import report. Users can still import anything locally for their own use. |
| **010 Editor Binary Templates (`.bt`)** | **Not imported (non-goal for 1.0)** | `.bt` is a C-like imperative language: arbitrary loops, function calls, interactive functions (`InputNumber`, `MessageBox`), and the template drives the reading cursor. A faithful translation would require an interpreter, and a partial translator produces wrong structures silently. `AUTHORING.md` instead has a *"Porting from 010 templates"* section mapping common idioms (`struct`, `FSeek`, `local` variables, `while(!FEof())`) to `seq`/`instances`/`repeat`/Lua. LLM agents port templates well with that guide plus `hnxhex-fmt test`. | Repository templates are per-author with no uniform licence (unverified), so none are bundled. |
| **ImHex Pattern Language (`.hexpat`)** | **Not embedded in 1.0**; evaluate a subset translator post-1.0 (open question §12) | The language is close to C++ (structs, unions, bitfields, pointers `u32 *ptr : u32`, attributes `[[color("…")]]`, functions, namespaces, `std::` library). Declarative structs, enums, bitfields and pointer syntax map well. Functions and `std::` calls would map to Lua by hand. Embedding `libpl` was rejected: it is a second runtime with its own sandbox and its own error model. | ImHex and ImHex-Patterns are GPL-2.0 (verify per file). GPL-2.0-only content cannot be combined into a GPL-3.0-or-later distribution, so **no ImHex-Patterns files are bundled**, and any future translator runs only on the user's local files. |

### 6.13 Authoring guide outline (`docs/formats/AUTHORING.md`)

Written for LLM agents first. Short imperative sentences, one complete runnable example per concept, and every example covered by a golden test in `tests/golden/authoring/`, so the guide cannot rot.

1. **Quick start (5 commands):**
   - `cp formats/_template.hnxfmt.yaml ~/.local/share/hnxhex/formats/foo.hnxfmt.yaml`
   - edit the file
   - `hnxhex-fmt validate foo.hnxfmt.yaml`
   - `hnxhex-fmt parse foo.hnxfmt.yaml sample.foo | head`
   - `hnxhex-fmt test foo.hnxfmt.yaml --update`, then review the diff
2. **The template:** every top-level key with a one-line comment, including `# yaml-language-server: $schema=` for editor validation.
3. **The loop for agents:** the same 6 steps as in `AGENTS.md` (§11.8), each expanded with what to check:
   1. Copy the template.
   2. Edit: write the detection rules and the header type first, from the spec's structure list.
   3. `validate`.
   4. `parse` a real sample and compare the output against the spec by hand.
   5. Add golden tests (≥ 1 valid sample, ≥ 1 truncated or corrupt sample).
   6. Run `test` and fix until green. Never `--update` without reading the diff.
4. **Concepts, each with an example:** types and `seq`; endianness cascade; sizes and sub-streams; strings and encodings; arrays (`repeat` kinds); conditionals; switch types; instances and pointers (`pos`, `io`, `target`); enums, flags and bit-fields; computed values; validation and severities; `process` transforms; display roles and labels; interesting offsets; exports; views; detection and `validate`.
5. **Expressions (HXE) reference card:** operators, names, built-ins, and the Kaitai compatibility methods.
6. **Scripting:** when to use Lua (decision list: variable layouts that depend on scanning, checksums over non-contiguous ranges, decoding tables), the API table, budgets, and three worked examples (Rich header, RVA mapping, a custom decompressor).
7. **Detectors:** writing a `.hnxdet.yaml`, evidence kinds, calibration.
8. **Testing:** golden files, subset matching, `.test.yaml` assertions, and producing minimal samples. Samples must be self-made or have redistributable provenance recorded in `tests/samples/PROVENANCE.md`.
9. **Common pitfalls:**
   - Forgetting `size` on `bytes`.
   - Using `pos` in `seq` (only valid in instances).
   - Off-by-one in `repeat-until` (the element is already read).
   - Signed vs unsigned comparisons.
   - Absolute vs relative offsets (`_io` of a sub-stream).
   - Quoting string cases in `switch-on` (`'"IHDR"'`).
   - YAML gotchas: octal-looking values, unquoted `on`, colons in strings.
   - Huge `repeat` without a limit.
   - Validation `eq` on fields that legitimately vary.
   - Not marking damaged-file checks as `warn`.
10. **Porting guides:** from Kaitai (`import-ksy` + fix-ups), from 010 `.bt`, from ImHex `.hexpat`, and from C struct headers.
11. **Licensing and provenance:** SPDX header comment, CC0 for in-repo files, and recording imported sources.
12. **Checklist before submitting a PR (copy into the PR description):**
    - validate clean
    - ≥ 2 golden tests, including a corrupt one
    - no `color:` literals
    - `interesting` offsets set
    - `doc` on non-obvious fields
    - detection priority justified
    - parse time < 50 ms on the largest sample
    - licence recorded

`docs/formats/REFERENCE.md` is **generated** from `schemas/hnxfmt.schema.json` descriptions by `tools/gen_schema_docs.py` (M3.23; CI fails when the checked-in file is stale), so the key reference and the schema never drift.

### 6.14 Shipping plan for formats

| Batch | Milestone | Formats |
|---|---|---|
| A (engine proving set) | M3 | PNG, BMP, GIF, JPEG/JFIF/EXIF, ZIP (+ZIP64), gzip, tar, ELF (header, program + section headers), PE/COFF (DOS, Rich, NT, optional, data dirs, sections, imports, exports), RIFF/WAV, SQLite header, Intel HEX |
| Classifier support | M4 | Detectors for the M4 verdict set; `common/asn1_der` |
| Disk, filesystem, container | M5 | MBR (+EBR), GPT; filesystems: ext2/3/4, XFS, btrfs, FAT12/16/32, exFAT, NTFS, ISO 9660/UDF, HFS+/APFS, F2FS, LUKS1/2, LVM2 PV, Linux swap; containers: qcow2, VHD, VHDX, VMDK (sparse + descriptor), VDI, E01 header |
| B (breadth) | M8 | TIFF, WebP, ICO/CUR, PSD, bzip2, xz, zstd, lz4 frame, 7z, RAR4/5, cpio, ar; PE rest (resources, relocations, TLS, debug/PDB, .NET CLR); ELF rest (symbols, dynamic, notes); Mach-O + fat; DEX; Java class; WebAssembly; LNK; PDF (xref + objects); OLE2/CFB; OOXML (ZIP + content types); SQLite (pages, B-tree); AVI; MP3/ID3v2; FLAC; Ogg; ISO BMFF/MP4/MOV; Matroska/EBML; TTF/OTF/WOFF/WOFF2; pcap/pcapng; DER/ASN.1/X.509; UEFI firmware volumes |
| Kaitai bundle | M8 | Licence-checked gallery imports (only where no native definition exists), tagged `source: ksy` |

## 7. Performance plan

Performance is a feature gate, not a polish item: every milestone from M1 on carries benchmark acceptance criteria (R10.8), and `bench.yml` (§11.6) blocks regressions. Numbers below are binding and identical to the budgets used elsewhere in this plan.

### 7.1 Budgets

Reference machine: **8-core Zen 4 / Raptor Lake class CPU, NVMe SSD, 32 GiB RAM, iGPU** (e.g. Ryzen 7 7840U-class, Intel Xe). Low-end machine: **4-core x86-64 (AVX2, no SHA-NI required), SATA SSD, 8 GiB RAM, iGPU**. Budgets are mandatory on the reference machine; low-end values are "must stay usable" targets, checked manually per release (§9.9) and reported, not gated.

| Metric | Reference budget | Low-end target | Percentiles | Measured by |
|---|---|---|---|---|
| Cold start to first presented frame | ≤ 300 ms (warm disk cache); ≤ 600 ms (cold cache, after `echo 3 > drop_caches`) | ≤ 500 ms warm, ≤ 1000 ms cold | p50 ≤ 220 ms, p95 ≤ 300 ms, p99 ≤ 360 ms (30 runs) | `hnxhex-bench startup` |
| Open + first page, any size (1 MiB, 1 GiB, 100 GiB sparse, 4 TiB sparse/loop/`dm-zero`) | ≤ 100 ms | ≤ 150 ms | p50 ≤ 40 ms, p95 ≤ 100 ms, p99 ≤ 120 ms; size-independent (slope test: 100 GiB p95 ≤ 1.5 × 1 MiB p95) | `hnxhex-bench open` |
| Scroll frame time (wheel + PageDown over 10 000 rows) at 2560×1440 @1.5 and 3840×2160 @2.0 | p99 ≤ 6.9 ms (144 Hz); p50 ≤ 3 ms | p99 ≤ 16.6 ms at 1920×1080 @1.0 | p50 / p95 ≤ 5 ms / p99 | `hnxhex-bench scroll` |
| Resize (drag across 1000 px, 60 steps) | p99 frame ≤ 8.3 ms | ≤ 16.6 ms | p50/p95/p99 | `hnxhex-bench scroll --scenario resize` |
| Literal search, page-cached, single pattern | ≥ 1.0 GB/s/thread; ≥ 3 GB/s on 8 cores | ≥ 0.7 GB/s; ≥ 1.5 GB/s on 4 cores | median of 5 | `bench_search` |
| Hashing | SHA-256 ≥ 1.5 GB/s (SHA-NI), BLAKE3 ≥ 4 GB/s MT, CRC32 ≥ 8 GB/s, xxh3 ≥ 10 GB/s | SHA-256 ≥ 0.4 GB/s (software), CRC32 ≥ 4 GB/s | median of 5 | `bench_hash` |
| Edit ops in a 100 GiB document | insert/delete ≤ 50 µs p99; undo/redo ≤ 1 ms | ≤ 100 µs / 2 ms | p50 ≤ 8 µs, p99 ≤ 50 µs | `bench_edit` |
| Keystroke-to-pixel (typing a hex digit) | ≤ 16 ms p99 | ≤ 33 ms | p99 | `hnxhex-bench scroll --scenario type` |
| Memory | RSS ≤ 150 MiB + caches; PageCache 256 MiB default (32 MiB–4 GiB); glyph atlas ≤ 2 × 4 MiB; parse-node cap 200 000/doc; RegionMap ≤ 1 M blocks; search hits ≤ 1 M stored then count-only; undo warns at 1 GiB | RSS ≤ 150 MiB + caches (PageCache auto-capped to 128 MiB when MemAvailable < 4 GiB) | max RSS over scenario | `hnxhex-bench memory` |
| CI gate | any benchmark > 10 % slower than `master` baseline (median of 5) or beyond absolute budget fails | – | – | `bench.yml` |

### 7.2 How each budget is achieved

- **Open + first page ≤ 100 ms (R10.2).** `FileSource::open` does `open(2)` + `fstat` + `mmap` of the first window only; size comes from `st_size` / `BLKGETSIZE64`, never from scanning. `PageCache` async fill issues the first 64 KiB page read on the `TaskScheduler` I/O lane; `HexView` renders `··` placeholders if the page is not ready and the first paint waits ≤ 50 ms. Sparse holes are discovered lazily with `lseek(SEEK_DATA/SEEK_HOLE)` per visible range, never for the whole file. The `PieceTree` for an unmodified file is a single piece `{Original, 0, size}` — O(1) construction regardless of size. Classifier, format auto-detect and minimap layers start *after* the first frame (7.3).
- **Refresh-rate scrolling (R10.3).** `ViewLayout` computes a `FrameModel` for visible rows only (≈ 60–120 rows); a `FrameModel` diff against the previous frame yields the dirty row set, so a one-row scroll repaints with a blit plus the new row. `GlyphAtlas` (RhiRenderer; `GlyphCache` pixmaps for RasterRenderer) is keyed by `(font, size×dpr, glyph index, colour-agnostic)` with tinting done in the fragment shader, so colour changes (selection, byte class) never re-rasterise. **No text shaping per frame:** the 256 hex-digit pairs and 16 hex digits are pre-shaped once at font load into glyph runs; text-column glyphs resolve via a per-font `codepoint → QRawFont glyph index` cache (flat table for U+0000–U+24FF, hash map beyond) and are positioned on the cell grid arithmetically (monospace advance × column), bypassing `QTextLayout`/HarfBuzz entirely. Cells that need a fallback font (CJK from multi-byte codecs) go through a separate small shaped-run cache with a 4096-entry LRU. Offset-column strings are formatted with a table-driven integer-to-hex routine into a reusable `char` buffer (no `QString` allocation per row).
- **Scrollbar (D10).** `MinimapScrollBar` takes a `uint64_t` row index; thumb geometry is computed in `double` with a minimum 24 px thumb. Minimap layers (entropy, byte class, hits, bookmarks, modified) are pre-rendered by background tasks into fixed-size 1×H textures (H = widget height in device px; tile size 4 KiB-aligned buckets) and invalidated per region on edit.
- **Persistent PieceTree (R10.5).** Insert/delete = O(log₃₂ n) path copy of ≤ 6 nodes for 10⁹ pieces (fanout 32); undo/redo = swap one root pointer (O(1)) plus selection restore; nodes are refcounted with `std::atomic` so `Snapshot` handoff to background tasks is lock-free. Typing runs coalesce into one `EditOp`, so a 10 000-keystroke session is ≈ 10 undo entries.
- **Deferred panel updates.** Panels never recompute on each caret move. Cursor/selection changes post a coalesced `PanelRefresh` event on a 30 Hz `QTimer` (33 ms); visible panels only (hidden docks unsubscribe). Inspector decodes ≤ 16 bytes (trivial); Structure panel, Classifier, Disassembly and Strings recompute in `TaskScheduler` tasks keyed by `(docId, generation, range)`, cancelled via `std::stop_token` when superseded; results are posted to the UI thread in batches (≤ 1 per 33 ms per panel).
- **Lazy parse tree.** `fmt::Parser` produces `ParseNode` children on demand when the Structure panel expands a node or the view needs a colour span; materialisation cap 200 000 nodes/doc with LRU subtree eviction. Format colouring uses a span index (sorted `Range` + `fieldId`) built only for the visible window ± 1 MiB.
- **Search (R10.4).** The literal engine is memory-bandwidth bound: packed-pair rare-byte prefilter with AVX2 (`_mm256_cmpeq_epi8` on two byte positions, 64 B per iteration), SSE2 and NEON variants, scalar fallback, runtime dispatch via `__builtin_cpu_supports`/`getauxval(AT_HWCAP)`. Files are split into 4 MiB chunks across `TaskScheduler` workers with `pattern_len − 1` overlap; results stream to the UI in batches of ≤ 256 hits per 33 ms. Reads use `madvise(MADV_SEQUENTIAL|MADV_WILLNEED)` on the active window and `posix_fadvise(POSIX_FADV_SEQUENTIAL)` on pread fallback.
- **Hashing.** Hashers consume 1 MiB buffers; multi-hash selection runs one read pass feeding N hashers on N threads (ring of 4 buffers); BLAKE3 uses its own multithreaded tree mode; CRC uses PCLMUL/PMULL folding (D13) with slicing-by-8 fallback; SHA-256 uses OpenSSL EVP (SHA-NI when present).
- **Resize.** The renderer reallocates only the frame texture; `ViewLayout` recomputes bytes-per-row in O(1) from font metrics; atlas is untouched.
- **SIMD stats.** `analysis/stats` histogram/entropy use 4-way split counters (avoid store-forwarding stalls) and AVX2 byte-class counting; BlockStats at ≥ 2 GB/s per core.

### 7.3 Cold start plan (≤ 300 ms)

Not done at startup: format registry does **not** parse YAML — it reads a pre-built index (`$XDG_CACHE_HOME/hnxhex/registry.idx`, regenerated by mtime check) and builds `MagicIndex` (Aho-Corasick) **lazily on first file open**, off the UI thread; individual `.hnxfmt.yaml` files are parsed only when selected. **Lua is not initialised** until the first script runs (`LuaSandbox` constructed on demand). **Capstone** (`dlopen`-style lazy init in `Disassembler`) and **libyara** (`yr_initialize`) load when their panels first activate. **KDDockWidgets layout restore runs after the first frame** (`QTimer::singleShot(0)` after `frameSwapped`/first `paintEvent`; the main window first shows a default skeleton with the central hex view). ICU converters are opened per codec on first use. Settings via `QSettings` INI, read once. No network access at all (§8.10). No font enumeration (`QFontDatabase::families`) at startup: the configured monospace font is resolved by name; the full list loads when the Settings dialog opens. Dynamic linking: `-Wl,-O1,--as-needed,-z,now`; prelink-style cost kept low by linking Qt modules `Core Gui Widgets DBus` only (no QtNetwork, QtQml, QtSvg at startup).

Startup trace points (emitted as `HNX_TRACE_POINT(name)` to the chrome-trace file when `--bench-trace` is set, otherwise compiled to a single relaxed atomic increment):

| # | Trace point | Budget (cumulative, warm) |
|---|---|---|
| 1 | `main_enter` | 0 ms |
| 2 | `qapp_ready` (QApplication constructed, platform plugin loaded) | ≤ 90 ms |
| 3 | `settings_loaded` | ≤ 100 ms |
| 4 | `mainwindow_constructed` (menus/toolbar/actions; actions built from static table) | ≤ 160 ms |
| 5 | `window_shown` (`show()` returned) | ≤ 190 ms |
| 6 | `first_frame_presented` | ≤ 300 ms |
| 7 | `file_first_page` (when a file is passed on the command line) | ≤ 100 ms after #5 |
| 8 | `layout_restored`, `registry_indexed`, `session_restored` | background, no budget |

Single-instance forwarding (D-Bus `org.freedesktop.Application` activation) is checked before `MainWindow` construction so the second launch exits in ≤ 60 ms.

### 7.4 Memory model and cache caps

RSS is O(visible + edits + capped caches); nothing scales with file size (R3.6, R10.7).

| Consumer | Default cap | Configurable | Notes |
|---|---|---|---|
| Base RSS (Qt + libs + UI) | ≤ 150 MiB | – | measured by `hnxhex-bench memory` with one empty tab |
| `PageCache` | 256 MiB | 32 MiB – 4 GiB | 64 KiB pages, sharded LRU (16 shards), `CacheBudget` member |
| mmap windows | max 8 windows × 256 MiB = 2 GiB **virtual address space** | window size 64–512 MiB | VA, not RSS; pages are `MADV_DONTNEED`-ed when a window is evicted; `MmapGuard` SIGBUS handler converts truncation faults into `Unreadable` regions |
| `AddBuffer` | RAM until 64 MiB per paste, then `memfd_create` spill | spill threshold | appended 1 MiB chunks; spilled chunks are `mmap`-ed |
| Undo stack | no hard cap; warning toast at 1 GiB of retained `Add` data; "Compact history" action | warn threshold | piece-tree nodes ≈ 64 B/piece; typing runs coalesced |
| Parse nodes | 200 000 / document | yes | LRU subtree eviction |
| `RegionMap` | ≤ 1 M blocks (block = max(64 KiB, size/1 M)) | – | 16 B/block ⇒ ≤ 16 MiB |
| Search hits | 1 M stored (16 B each = 16 MiB), then count-only with "refine" prompt | yes | |
| Glyph atlas | 2 × 4 MiB (RGBA8 2048×512, one grayscale + one colour/fallback) | – | LRU slot eviction |
| Minimap / visualization textures | 32 MiB total (≤ 8 MiB per visual panel; digram 256×256 R32F = 256 KiB, Hilbert 2048² R8 = 4 MiB) | – | freed when panel hidden |
| Thumbnails / bitmap view | ≤ 16 MiB decoded | – | |
| Lua | **64 MiB per script** via `lua_Alloc`, 256 MiB total | per-script | §8.6 |
| YARA | compiled rules ≤ 64 MiB; scan buffers 4 MiB × workers | – | |
| Diff engine | anchor index ≤ 128 MiB, chunked | yes | |
| Strings results | 1 M entries then count-only | yes | |

**Global `CacheBudget` arbitration.** All consumers register with `CacheBudget` (a thread-safe accounting object: `reserve(bytes)`, `release(bytes)`, `shrink(target)` callbacks). Total managed cache budget default = `min(1 GiB, MemAvailable / 8)`. When a consumer exceeds its share, `CacheBudget` calls `shrink()` on consumers in priority order: thumbnails → visualization → search hits (to count-only) → parse nodes → PageCache (down to 32 MiB) → mmap windows. Visible-page data is pinned and never evicted.

**Memory-pressure handling.** The app reads `/proc/meminfo` `MemAvailable` every 5 s while idle. If PSI is available (`/proc/pressure/memory`, optional, kernel ≥ 4.20 with `CONFIG_PSI`), it registers a trigger (`some 150000 1000000`, i.e. 150 ms stall per 1 s) via `poll(POLLPRI)`; on trigger or `MemAvailable < 5 %` it calls `CacheBudget::shrink(50 %)` and shows a non-modal log entry. Under cgroup limits (Flatpak/systemd scope) it additionally reads `memory.high`/`memory.max` from `/sys/fs/cgroup`.

### 7.5 Benchmark suite

**Micro (`tests/bench/`, Google Benchmark ≥ 1.9, target `hnx_bench_micro`):** `bench_edit` (PieceTree insert/delete/undo on 100 GiB virtual tree, random and typing-run patterns), `bench_search` (literal, wildcard, regex; 1 GiB cached; 1/2/4/8 threads), `bench_hash` (every hasher; 256 MiB buffer), `bench_codec` (text codecs → `CellGlyph`, transform codecs, export formats), `bench_layout` (`ViewLayout` → `FrameModel`, diffing, 16/32/64 bytes/row), `bench_classifier` (per-signal and full pipeline on 1 MiB mixed), `bench_parse` (format engine on PNG/ZIP/ELF/PE goldens, lazy vs full materialisation). Output: `--benchmark_format=json --benchmark_out=build/bench/micro.json --benchmark_repetitions=5 --benchmark_report_aggregates_only=true`.

**Macro (`hnxhex-bench`, in `src/cli/`, links `hnxui` offscreen):**

```
hnxhex-bench startup  [--runs 30] [--cold] [--json out.json] [--bench-trace=trace.json]
hnxhex-bench open     --file <path>|--device <path> [--runs 20] [--json out.json]
hnxhex-bench scroll   --file <path> [--scenario wheel|pagedown|resize|type] [--size 2560x1440] [--scale 1.5]
                      [--rows 10000] [--renderer raster|rhi] [--json out.json]
hnxhex-bench search-ui --file <path> --pattern "4D 5A ?? ?? 50 45" [--threads N] [--json out.json]
hnxhex-bench memory   --file <path> [--script edits.json] [--json out.json]
```

All emit one JSON document: `{"schema":1,"scenario","host":{cpu,cores,ram,kernel,qt,gpu},"runs":[{"wall_ms","frames_ms":[...],"rss_kib_max"}],"stats":{"p50","p95","p99","min","max","median"}}`. Frame timestamps come from `QRhi::endFrame` / `frameSwapped` deltas; `--renderer rhi` uses llvmpipe (`LIBGL_ALWAYS_SOFTWARE=1`) in CI and the real GPU locally. Macro scenarios run under `QT_QPA_PLATFORM=offscreen` for CI and `wayland` for manual runs.

**Datasets** are generated by `tools/gen_bench_data.py --out $HNX_BENCH_DATA --seed 0x484E58` (all deterministic via `numpy.random.Generator(PCG64(seed))`; SHA-256 manifest `MANIFEST.sha256` verified before use):

| Dataset | Generation | Size on disk |
|---|---|---|
| `random-1g.bin` | PCG64 bytes, 1 GiB | 1 GiB |
| `zeros-1g.bin` | `truncate -s 1G` (sparse) | ≈ 0 |
| `mixed-512m.bin` | concatenation of ELF/PNG/ZIP/gzip/text/PE blobs built from `tests/samples/` and generator scripts, random-length padding, repeated to 512 MiB | 512 MiB |
| `sparse-100g.bin` | `truncate -s 100G` + 4 096 data islands (4 KiB–4 MiB, seeded offsets, mixed content) | ≈ 512 MiB |
| `device-4t.img` | `truncate -s 4T` on btrfs/ext4/xfs (max file size ≥ 4 TiB; tmpfs/ext4-with-small-blocksize are refused with a clear message); with root, optionally attached via `losetup -f --show` and used as `--device`; alternative `dm-zero` (`dmsetup create z --table "0 8589934592 zero"`) | ≈ 0 |
| `text-256m.txt` | seeded lorem + log lines + JSON, highly compressible | 256 MiB |
| `typing.json` | seeded edit script (inserts/overwrites/undos) for `memory` | 1 MiB |

CI avoids large disk usage: only `sparse-100g.bin`, `device-4t.img` (sparse) and a reduced `random-256m.bin` are created on GitHub runners (≈ 1 GiB real); the 1 GiB+ datasets are generated on the pinned runner only. Datasets are never committed.

### 7.6 Profiling approach

- **CPU:** `perf record -F 999 -g --call-graph dwarf` + `hotspot` (KDAB) for flame graphs; builds use the `bench` preset (`-O2 -g -fno-omit-frame-pointer`, LTO off) so stacks are usable.
- **Heap:** `heaptrack` for allocation hot spots; `valgrind --tool=massif` (optional) for peak composition on small inputs.
- **Tracy (optional):** `-DHNX_TRACY=ON` (FetchContent, pinned tag v0.11.1 + SHA256) enables `HNX_ZONE("name")` / `HNX_ZONE_N(...)` macros (compile to nothing when off) in PieceTree, PageCache, search, ViewLayout, renderers, TaskScheduler. Zone names follow `module::Class::method`.
- **Frame stats overlay:** `Ctrl+Alt+Shift+F` toggles a debug overlay in the hex view: frame time (EMA + max of last 120 frames via `QElapsedTimer`), dirty rows, atlas occupancy, PageCache hit rate, queue depths of `TaskScheduler` lanes. Hidden unless `HNX_DEBUG_UI=1` or the shortcut is used.
- **Trace file:** `--bench-trace=out.json` (any launch, not only `hnxhex-bench`) writes Chrome Trace Event JSON (`ph:"X"` complete events from `HNX_ZONE`, `ph:"i"` for trace points) viewable in `chrome://tracing` or Perfetto.
- **Rule:** a performance fix lands with a benchmark that fails without it.

### 7.7 CI regression gate

`bench.yml` (§11.6) runs on PRs touching `src/**`, `tests/bench/**` or `cmake/**`, and nightly on `master`.

- **Noise strategy on GitHub-hosted runners:** wall time is unreliable there (shared vCPUs, ±20–30 %). Micro benchmarks are therefore gated on **instruction counts** measured with `valgrind --tool=callgrind --toggle-collect='hnx::*' ` on a reduced input (64 MiB, 1 repetition) using `iai-callgrind`-style harnessing (`tests/bench/callgrind_runner.sh` extracts `Ir` per benchmark); instruction-count noise is < 0.5 %. Macro scenarios record wall time as **median of 5 runs** with the first run discarded, pinned with `taskset -c 2,3`, and are *informational* on hosted runners.
- **Absolute budgets (§7.1)** are enforced only on a pinned self-hosted runner labelled `hnx-bench` (reference-class machine) when available; otherwise they are posted as warnings in the job summary (`$GITHUB_STEP_SUMMARY` table). The pinned runner is optional and never required for merge.
- **Thresholds:** fail if a benchmark's `Ir` (hosted) or median wall time (pinned) is **> 10 % worse** than baseline; warn at > 5 %; also fail on any absolute-budget breach on the pinned runner. Improvements > 10 % are reported so the baseline can be refreshed.
- **Baseline storage:** the nightly `master` run uploads `bench-baseline-<arch>.json` (micro `Ir` + macro medians + host info) as a workflow artifact (90-day retention) and the latest is mirrored to the orphan branch `bench-baselines` (single commit force-updated by the workflow, never merged); PR runs download the latest from `master` via `gh run download`. A PR with a missing baseline passes with a warning.
- **Updating baselines:** an intentional regression requires the PR description line `Bench-Baseline: update <benchmark> <reason>` and a maintainer-applied label `bench-accepted`; the next nightly `master` run replaces the baseline. Manual refresh: `gh workflow run bench.yml -f update_baseline=true` on `master`.

## 8. Security

HNxHex opens hostile bytes by design and, in disk/memory mode, asks for the most dangerous capabilities on a Linux desktop (raw devices, other processes' memory). Security rules therefore apply from M0 (hardening flags, sanitizers) and are formally reviewed in M10 (R7.9).

### 8.1 Threat model

| Asset / boundary | Attacker | Threat | Primary mitigations |
|---|---|---|---|
| Files, disk images, containers (qcow2/VHD/VMDK…), process dumps opened in the GUI | Remote (crafted file) | memory corruption, DoS (decompression bomb, huge allocations, infinite loops), path/offset cycles | bounds-checked `Stream`, caps (§8.7), libFuzzer per parser (§8.8), ASan/UBSan (§8.9), hardening flags |
| Block devices and live media | Malicious device contents (USB stick) | same as files; plus filesystem-structure parsers reading attacker-chosen offsets | read-only default, §8.7 rules apply to `hnxdisk` parsers |
| Format definitions (`.hnxfmt.yaml`), detectors (`.hnxdet.yaml`), `.ksy` imports | Third-party definition author | resource exhaustion in the engine, malicious Lua | strict YAML subset, schema validation, expression step caps, Lua sandbox (§8.6), workspace-trust prompt (§8.10) |
| Lua scripts | Script author | file/network/process access, infinite loop, memory bomb | whitelist environment, instruction hook, `lua_Alloc` cap (§8.6) |
| YARA rules | Rule author | catastrophic regex, huge rule sets, `import` modules touching the host | user-provided only; disable `console`/`cuckoo`/`dotnet` network-ish modules; per-scan timeout (`yr_rules_scan_mem` timeout param) and size caps |
| `.hnxproj` sidecar / session / layout JSON | Another local user or downloaded project | malformed JSON, path injection (`format` dirs), huge arrays | JSON Schema validation, size cap 64 MiB, relative-path rules, trust prompt |
| Privilege boundary GUI ↔ `hnxhex-helper` | Compromised or malicious unprivileged process (the GUI itself must be treated as untrusted by the helper) | confused deputy: open arbitrary device/process, write to system files, PID reuse races, TOCTOU on paths | polkit per action, strict argument validation, fd passing instead of proxying, pid+starttime, rate limit, audit log (§8.2) |
| Local attacker on the same machine | Other local user/process | spoofing the helper on the bus, reading cached project files, symlink races in `$XDG_*`/`/tmp` | helper owns its well-known name only as root (bus policy), `O_NOFOLLOW`, `0600/0700` modes, `XDG_RUNTIME_DIR` for sockets |
| Supply chain | Compromised dependency/Action/format | malicious code in build | system packages first (Arch signed), `FetchContent` pinned by tag + SHA256, Actions pinned by commit SHA, lock of vendored sources, SBOM (`cyclonedx-cmake`) attached to releases, checksums + detached signatures on releases |
| Network | – | exfiltration, update checks | the app makes **no network connections at all** (§8.10); `QtNetwork` is not linked into `hnxui`/`hnxcore` |

Out of scope: a root attacker, a malicious kernel, hardware attacks, and protecting data on devices the user has unlocked for writing against the user's own mistakes (mitigated by confirmations, not prevented).

### 8.2 Privileged helper design

**Why a D-Bus system service with polkit and fd passing (D8):**

| Option | Verdict |
|---|---|
| Run the GUI as root / `sudo hnxhex` | Rejected: Wayland compositors refuse root clients, and Qt, ICU, Lua, YARA, 100 parsers would all run as root. |
| setuid helper | Rejected: setuid binaries inherit a hostile environment, bypass polkit/audit integration, and are discouraged by distros and unusable in Flatpak. |
| `pkexec` per operation | Rejected as the primary path: no session caching of authentication, a new auth dialog per device open, pkexec sanitises the environment and breaks fd return. Kept as the non-installed fallback (§8.3). |
| **D-Bus system service + polkit + `h` (UNIX_FD) return** | **Chosen.** Authorisation is per-action with `auth_admin_keep` caching, the helper is tiny, hardened by systemd, started on demand, and returns an open fd so the privileged process never sees or proxies a single data byte; the GUI reads/writes at full speed through the fd. |

Block devices prefer `org.freedesktop.UDisks2.Block.OpenDevice` (polkit actions `org.freedesktop.udisks2.open-device` / `open-device-system`); the helper's `OpenDevice` exists for hosts without udisks2 and for loop devices not managed by it. Process and system memory always use the helper.

**Lifecycle.** `dbus-daemon` activates `hnxhex-helper.service` (Type=dbus, `BusName=io.github.hydranix.HNxHex.Helper1`) on the first method call. The helper runs a single-threaded `sd_event` loop, tracks `last_activity`, and **exits after 60 s idle** (no in-flight method calls, no pending polkit checks). Fds already returned belong to the client and survive helper exit. The helper handles `SIGTERM` with a clean exit and ignores `SIGPIPE`.

**Caller identification.** For every call the helper obtains the sender's credentials with `sd_bus_query_sender_creds(SD_BUS_CREDS_PID|UID|EUID|PID_STARTTIME|UNIQUE_NAME)` and passes a polkit `system-bus-name` subject (`{"system-bus-name", {"name": <unique name>}}`) to `org.freedesktop.PolicyKit1.Authority.CheckAuthorization` with flag `AllowUserInteraction (1)` and `details = {"target": <canonical path or pid>}`. Authorisation happens **before** the target is opened.

**Method-by-method validation rules** (all failures return the typed errors of §8.4 and an audit-log entry):

| Method | Polkit action | Validation |
|---|---|---|
| `GetCapabilities` | none | returns static facts: protocol version, `kcore`/`devmem` availability (`/proc/kcore` exists and readable by root; `CONFIG_STRICT_DEVMEM` from `/proc/config.gz` or probe; `lockdown` from `/sys/kernel/security/lockdown`), yama `ptrace_scope`. No path or pid input. |
| `ListProcesses` | none (data is world-readable in `/proc` unless `hidepid`) | enumerates `/proc/[0-9]*`; returns `(pid, uid, starttime, comm, cmdline)`; `cmdline` truncated to 4096 bytes; never returns environ. Rate limit 2 calls/s per sender. |
| `ReadMaps(pid, starttime)` | `process-read` | `pid > 1`; open `/proc/<pid>` as dirfd with `O_PATH\|O_DIRECTORY\|O_CLOEXEC`, verify `starttime` (field 22 of `stat`, parsed after the last `)`), read `maps` through `openat(dirfd, "maps", O_RDONLY\|O_CLOEXEC)`, re-check `starttime`; output capped at 16 MiB. |
| `OpenProcessMemory(pid, starttime, writable)` | `process-read` or `process-write` (writable) | pid not 0/1, not the helper's own pid, not a kernel thread (`/proc/<pid>/cmdline` empty **and** `stat` flags `PF_KTHREAD (0x200000)` set — kthreads refused for read and write); for `writable=true` additionally refuse pid 1 and the pids of `systemd*`, `dbus-daemon`, `polkitd`, `hnxhex-helper` (by `/proc/<pid>/exe` realpath match list) and the **caller's own pid**; `openat(dirfd,"mem", O_RDWR\|O_CLOEXEC)` (or `O_RDONLY`); re-verify `starttime` **after** open (PID-reuse race); the resulting fd is bound to the target's `mm` at open time (kernel semantics), so a later PID reuse cannot redirect it. Yama `ptrace_scope` is bypassed by `CAP_SYS_PTRACE` — documented in the unlock dialog. |
| `OpenDevice(path, writable)` | `device-read` or `device-write` | path must be absolute, ≤ 4096 bytes, no NUL; `realpath`-style canonicalisation with `openat2(RESOLVE_NO_SYMLINKS\|RESOLVE_NO_MAGICLINKS)` after resolving **one** permitted symlink level for `/dev/disk/by-*` and `/dev/mapper/*` using `readlink` and re-validating the target; resulting path must start with `/dev/` and not be below `/dev/pts`, `/dev/shm`, `/dev/mqueue`; `open(O_NOFOLLOW\|O_CLOEXEC\|O_NONBLOCK\|O_RDONLY)`; `fstat` must show `S_ISBLK`; **never** char devices, directories, regular files, FIFOs. For writable: refuse if any partition or the device itself has a **mounted rw filesystem** (match `/proc/self/mountinfo` major:minor against the device and all its partitions and holders in `/sys/dev/block/<maj:min>/{holders,partition}`), refuse if in use as swap or by an active `dm`/`md` holder, unless the caller passes the explicit force option (`options a{sv}` future extension; v1 uses a polkit `details` key `force=true` and a **second** confirmation in the GUI unlock dialog typed by the user: device name must be retyped). Writable open uses `O_RDWR\|O_EXCL` first (kernel refuses if mounted/claimed) and retries without `O_EXCL` only when force is set. |
| `OpenSystemMemory(kind)` | `system-memory` | `kind ∈ {"kcore","devmem"}` enum only; `kcore` → `open("/proc/kcore", O_RDONLY\|O_CLOEXEC)`; `devmem` → `open("/dev/mem", O_RDONLY\|O_CLOEXEC\|O_SYNC)` and only if `GetCapabilities` says usable; always read-only; refused when `lockdown` is `confidentiality` or `integrity`. |

**Rate limiting.** Per sender unique name: ≤ 5 authorisation-requiring calls per 10 s and ≤ 2 concurrent pending polkit checks; excess returns `Busy`. Global: ≤ 20 pending checks. Failed authorisations back off exponentially (1 s, 2 s, 4 s … 30 s) per sender.

**Audit logging.** Every call (allowed or denied) emits one structured journal entry via `sd_journal_send("MESSAGE=...", "MESSAGE_ID=<fixed UUIDv4 for HNxHex helper>", "PRIORITY=%i", "HNX_ACTION=%s", "HNX_TARGET=%s", "HNX_WRITABLE=%i", "HNX_RESULT=allowed|denied|error", "HNX_REASON=%s", "HNX_CALLER_UID=%u", "HNX_CALLER_PID=%u", "HNX_CALLER_EXE=%s", NULL)`; priority `LOG_NOTICE` for opens, `LOG_WARNING` for denials and writable opens. `journalctl -t hnxhex-helper` shows the trail. No file contents or process memory are ever logged.

### 8.3 Polkit policy, D-Bus policy, service and unit files

`packaging/polkit/io.github.hydranix.hnxhex.policy` → `/usr/share/polkit-1/actions/`. Defaults: remote sessions (`allow_any`) and inactive local sessions are denied; active local sessions need admin authentication; read actions are cached (`auth_admin_keep`), write actions never are.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE policyconfig PUBLIC "-//freedesktop//DTD PolicyKit Policy Configuration 1.0//EN"
 "http://www.freedesktop.org/standards/PolicyKit/1.0/policyconfig.dtd">
<policyconfig>
  <vendor>HNxHex</vendor>
  <vendor_url>https://github.com/hydranix/HNxHex</vendor_url>
  <icon_name>io.github.hydranix.HNxHex</icon_name>

  <action id="io.github.hydranix.hnxhex.device-read">
    <description>Read a block device in HNxHex</description>
    <message>Authentication is required to read raw disk contents</message>
    <defaults>
      <allow_any>no</allow_any>
      <allow_inactive>no</allow_inactive>
      <allow_active>auth_admin_keep</allow_active>
    </defaults>
  </action>

  <action id="io.github.hydranix.hnxhex.device-write">
    <description>Write to a block device in HNxHex</description>
    <message>Authentication is required to modify raw disk contents. This can destroy data.</message>
    <defaults>
      <allow_any>no</allow_any>
      <allow_inactive>no</allow_inactive>
      <allow_active>auth_admin</allow_active>
    </defaults>
    <annotate key="org.freedesktop.policykit.imply">io.github.hydranix.hnxhex.device-read</annotate>
  </action>

  <action id="io.github.hydranix.hnxhex.process-read">
    <description>Read the memory of another process in HNxHex</description>
    <message>Authentication is required to read the memory of other processes</message>
    <defaults>
      <allow_any>no</allow_any>
      <allow_inactive>no</allow_inactive>
      <allow_active>auth_admin_keep</allow_active>
    </defaults>
  </action>

  <action id="io.github.hydranix.hnxhex.process-write">
    <description>Modify the memory of another process in HNxHex</description>
    <message>Authentication is required to modify the memory of another process. This can crash it.</message>
    <defaults>
      <allow_any>no</allow_any>
      <allow_inactive>no</allow_inactive>
      <allow_active>auth_admin</allow_active>
    </defaults>
    <annotate key="org.freedesktop.policykit.imply">io.github.hydranix.hnxhex.process-read</annotate>
  </action>

  <action id="io.github.hydranix.hnxhex.system-memory">
    <description>Read system memory in HNxHex</description>
    <message>Authentication is required to read kernel and physical memory</message>
    <defaults>
      <allow_any>no</allow_any>
      <allow_inactive>no</allow_inactive>
      <allow_active>auth_admin</allow_active>
    </defaults>
  </action>

  <!-- Non-installed fallback: pkexec of the helper in stdio mode -->
  <action id="io.github.hydranix.hnxhex.helper-exec">
    <description>Run the HNxHex privileged helper</description>
    <message>Authentication is required to start the HNxHex privileged helper</message>
    <defaults>
      <allow_any>no</allow_any>
      <allow_inactive>no</allow_inactive>
      <allow_active>auth_admin_keep</allow_active>
    </defaults>
    <annotate key="org.freedesktop.policykit.exec.path">/usr/lib/hnxhex/hnxhex-helper</annotate>
    <annotate key="org.freedesktop.policykit.exec.argv1">--stdio</annotate>
    <annotate key="org.freedesktop.policykit.exec.allow_gui">false</annotate>
  </action>
</policyconfig>
```

`packaging/dbus/io.github.hydranix.HNxHex.Helper1.conf` → `/usr/share/dbus-1/system.d/`. Only root may own the name; everyone may call (authorisation is polkit's job, not the bus's):

```xml
<!DOCTYPE busconfig PUBLIC "-//freedesktop//DTD D-BUS Bus Configuration 1.0//EN"
 "http://www.freedesktop.org/standards/dbus/1.0/busconfig.dtd">
<busconfig>
  <policy user="root">
    <allow own="io.github.hydranix.HNxHex.Helper1"/>
  </policy>
  <policy context="default">
    <allow send_destination="io.github.hydranix.HNxHex.Helper1"
           send_interface="io.github.hydranix.HNxHex.Helper1"/>
    <allow send_destination="io.github.hydranix.HNxHex.Helper1"
           send_interface="org.freedesktop.DBus.Introspectable"/>
    <allow send_destination="io.github.hydranix.HNxHex.Helper1"
           send_interface="org.freedesktop.DBus.Properties"/>
    <allow send_destination="io.github.hydranix.HNxHex.Helper1"
           send_interface="org.freedesktop.DBus.Peer"/>
  </policy>
</busconfig>
```

`packaging/dbus/io.github.hydranix.HNxHex.Helper1.service` → `/usr/share/dbus-1/system-services/`:

```ini
[D-BUS Service]
Name=io.github.hydranix.HNxHex.Helper1
Exec=/bin/false
User=root
SystemdService=hnxhex-helper.service
```

`packaging/systemd/hnxhex-helper.service` → `/usr/lib/systemd/system/`:

```ini
[Unit]
Description=HNxHex privileged helper (device and process memory access)
Documentation=https://github.com/hydranix/HNxHex

[Service]
Type=dbus
BusName=io.github.hydranix.HNxHex.Helper1
ExecStart=/usr/lib/hnxhex/hnxhex-helper
User=root
# Capabilities (each justified):
#  CAP_SYS_PTRACE       open /proc/<pid>/mem and read /proc/<pid>/maps of other users (ptrace access check, bypasses yama)
#  CAP_DAC_OVERRIDE     open block devices and /proc/<pid>/mem regardless of mode/owner
#  CAP_DAC_READ_SEARCH  traverse /proc/<pid>/ and /sys/dev/block of other users, read their stat/maps
#  CAP_SYS_RAWIO        open /proc/kcore and /dev/mem
# CAP_SYS_ADMIN is NOT granted: the helper never calls BLKRRPART, mount, ioctl(BLKPG) or any namespace/admin operation.
CapabilityBoundingSet=CAP_SYS_PTRACE CAP_DAC_OVERRIDE CAP_DAC_READ_SEARCH CAP_SYS_RAWIO
AmbientCapabilities=
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=read-only
PrivateTmp=yes
PrivateNetwork=yes
PrivateUsers=no
ProtectProc=default
ProcSubset=all
# /proc/kcore is blocked by ProtectKernelTunables, so it is intentionally not set.
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
RestrictAddressFamilies=AF_UNIX
RestrictNamespaces=yes
RestrictRealtime=yes
RestrictSUIDSGID=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
SystemCallArchitectures=native
SystemCallFilter=@system-service
SystemCallFilter=~@privileged @resources @mount @swap @reboot @module @obsolete @debug
SystemCallErrorNumber=EPERM
DevicePolicy=closed
DeviceAllow=block-* rw
DeviceAllow=/dev/mem r
UMask=0077
MemoryMax=64M
TasksMax=16
LimitNOFILE=256
# Idle exit is implemented in the helper (60 s); this is a safety net.
RuntimeMaxSec=1h
```

`SystemCallFilter` is validated in M5 with `strace -f -c` on the full method set and `systemd-analyze security hnxhex-helper.service` (target exposure ≤ 2.5 "OK"); the allowed set is widened only with a written justification in the PR.

**Stdio pkexec fallback (the D-Bus service is not installed or not activatable — e.g. a GUI running from a build tree — but the root-owned helper binary is installed at `/usr/lib/hnxhex/hnxhex-helper`; without it there are no privileged features).** The GUI creates `socketpair(AF_UNIX, SOCK_SEQPACKET|SOCK_CLOEXEC)` and spawns `pkexec /usr/lib/hnxhex/hnxhex-helper --stdio` with the peer end inherited as fd 3 (pkexec preserves open fds; it does not preserve the environment). Rules: (1) `--stdio` refuses to run unless `getuid()==0` **and** `PKEXEC_UID` is set; the peer credentials from `SO_PEERCRED` on fd 3 must match `PKEXEC_UID`; (2) exactly one client, the inherited socket; EOF = exit; (3) the same validation table as above applies unchanged; (4) polkit per-method checks are attempted via the system bus if reachable (unix-process subject `{pid, starttime}` of the peer) and otherwise the pkexec authentication itself is the only authorisation — **this weaker mode is announced in the unlock dialog** ("authorised once for this session"); (5) the 60 s idle exit is disabled in stdio mode (lifetime = socket); (6) Flatpak and AppImage never use this path (sandbox forbids `pkexec`); Flatpak uses `--system-talk-name=io.github.hydranix.HNxHex.Helper1` and `--system-talk-name=org.freedesktop.UDisks2` plus `--device=all` only if the user opts in; the host-side helper package is required.

### 8.4 IPC protocol spec

**Interface version.** The interface name carries the major version (`Helper1`); incompatible changes create `Helper2` side-by-side (new bus name, object path, policy and service file). Compatible additions (new methods, new `a{sv}` keys, new properties) keep `Helper1`; clients call `GetCapabilities` and check `protocol` (u) and `features` (`as`).

`HelperProtocol.hpp` (shared by helper and `HelperClient`) is the single source of truth; this XML is generated from it (`tools/` check in CI) and installed to `packaging/dbus/io.github.hydranix.HNxHex.Helper1.xml`:

```xml
<!DOCTYPE node PUBLIC "-//freedesktop//DTD D-BUS Object Introspection 1.0//EN"
 "http://www.freedesktop.org/standards/dbus/1.0/introspect.dtd">
<node name="/io/github/hydranix/HNxHex/Helper1">
  <interface name="io.github.hydranix.HNxHex.Helper1">
    <property name="Version" type="u" access="read"/>
    <method name="GetCapabilities">
      <arg name="capabilities" type="a{sv}" direction="out"/>
    </method>
    <method name="ListProcesses">
      <!-- (pid, uid, starttime in clock ticks since boot, comm, cmdline) -->
      <arg name="processes" type="a(uutss)" direction="out"/>
    </method>
    <method name="ReadMaps">
      <arg name="pid" type="u" direction="in"/>
      <arg name="starttime" type="t" direction="in"/>
      <arg name="maps" type="s" direction="out"/>
    </method>
    <method name="OpenProcessMemory">
      <arg name="pid" type="u" direction="in"/>
      <arg name="starttime" type="t" direction="in"/>
      <arg name="writable" type="b" direction="in"/>
      <arg name="fd" type="h" direction="out"/>
    </method>
    <method name="OpenDevice">
      <arg name="path" type="s" direction="in"/>
      <arg name="writable" type="b" direction="in"/>
      <arg name="fd" type="h" direction="out"/>
    </method>
    <method name="OpenSystemMemory">
      <arg name="kind" type="s" direction="in"/>
      <arg name="fd" type="h" direction="out"/>
    </method>
  </interface>
</node>
```

Errors (D-Bus error names; stdio uses the final component as `error.code`):

| Name | When |
|---|---|
| `io.github.hydranix.HNxHex.Helper1.Error.NotAuthorized` | polkit denied/cancelled, caller not permitted, target on the refusal list (own pid, kernel thread, pid 1 for write, mounted rw device without force) |
| `io.github.hydranix.HNxHex.Helper1.Error.InvalidArgument` | malformed path, not `S_ISBLK`, bad enum, starttime mismatch, pid ≤ 1 |
| `io.github.hydranix.HNxHex.Helper1.Error.NotFound` | pid/device does not exist (or vanished between check and open) |
| `io.github.hydranix.HNxHex.Helper1.Error.Busy` | rate limit hit, too many pending checks, device claimed (`EBUSY` from `O_EXCL`) |
| `io.github.hydranix.HNxHex.Helper1.Error.Unsupported` | `kcore`/`devmem` not available (lockdown, STRICT_DEVMEM, kernel config) with explanation text in the message |

The error message string is human-readable English; the GUI maps the error name (not the message) to localised text.

**Stdio framing.** A `SOCK_SEQPACKET` socketpair; each datagram is **one UTF-8 JSON object terminated by `\n`**, max 1 MiB. Request: `{"id": 7, "method": "OpenDevice", "params": {"path": "/dev/sdb", "writable": false}}` where `params` is an object keyed by the D-Bus argument names above. Response: `{"id": 7, "result": {"fd": 0}}` — `fd` is the **index into the SCM_RIGHTS array** attached via `sendmsg` to the *same datagram* (exactly one fd per fd-returning response; `ControlMessage` size `CMSG_SPACE(sizeof(int))`, receiver uses `MSG_CMSG_CLOEXEC`). Non-fd results are plain JSON (`ListProcesses` → array of `[pid,uid,starttime,comm,cmdline]`, `GetCapabilities` → object). Error: `{"id": 7, "error": {"code": "NotAuthorized", "message": "..."}}`. The first message must be `{"id":0,"method":"Hello","params":{"protocol":1}}`; the helper answers with `{"id":0,"result":{"protocol":1,"features":[...]}}`. Unknown methods return `Unsupported`; requests are processed strictly in order, one at a time. Malformed JSON, a line > 1 MiB, or an unexpected fd attached to a request closes the connection. `fuzz_helper_protocol` (§8.8) feeds this parser.

### 8.5 Security review checklist for the helper (sign-off in M10)

Each item has an owner-signed checkbox in `docs/architecture/helper-security-review.md`; M10 cannot close until all are ticked with a commit reference.

1. Helper binary built with PIE, full RELRO, `-fstack-protector-strong`, `-fcf-protection`, `_FORTIFY_SOURCE=3` (checked with `checksec`/`readelf` in CI).
2. Helper links only `libsystemd` (+ libc/libstdc++ statically or minimal); `ldd` output reviewed, no Qt, no ICU, no Lua, no OpenSSL.
3. No `system()`, `popen()`, `exec*()`, no shell-outs anywhere in `src/helper/` (CI `grep` gate).
4. Every D-Bus method authorises via polkit **before** any filesystem access to the target; no method returns data derived from the target before authorisation.
5. Polkit subject is `system-bus-name` of the actual sender (not a caller-supplied pid); the unique name is checked against the connection that received the message.
6. All path inputs: absolute, ≤ 4096 bytes, no NUL, canonicalised with `openat2` flags, resolved target re-validated, prefix `/dev/`.
7. `O_NOFOLLOW|O_CLOEXEC` on every `open`; no `O_CREAT` ever.
8. Device opens verify `S_ISBLK` via `fstat` on the **opened fd** (not a path `stat`), eliminating TOCTOU.
9. Writable opens: mounted-rw, swap and holder/partition checks implemented via `/proc/self/mountinfo` and `/sys/dev/block`, with tests using loop devices in a user-namespace-less root CI job.
10. Writable opens use `O_EXCL` first; force path requires the explicit flag **and** the GUI's retype-device-name confirmation recorded in the audit log.
11. Process opens: `starttime` verified before and after open; pid reuse test (fork/exit loop) in tests.
12. Refusal list enforced for write: pid 1, kernel threads (`PF_KTHREAD`), own helper pid, caller's own pid, polkit/dbus/systemd daemons.
13. `/proc/<pid>/mem` opened through a dirfd (`openat`), never by building a path string from an integer after validation.
14. `OpenSystemMemory` is read-only, enum-only, refuses when lockdown is `integrity`/`confidentiality`.
15. Only fds are returned; no data bytes cross the bus; no method accepts a "length" or "offset" that the helper acts upon.
16. Returned fds are `O_CLOEXEC` in the helper and sent with `SCM_RIGHTS` exactly once; the helper closes its copy immediately after reply.
17. Rate limits and pending-check limits enforced and unit-tested; 1 000-call flood test cannot exhaust fds or memory (`LimitNOFILE=256`, `MemoryMax=64M`).
18. Idle exit at 60 s verified; no timer/inotify leak keeps the process alive; activation after exit verified.
19. Audit log entry for every call with caller uid/pid/exe, action, target, result; verified with `journalctl`; no secrets logged.
20. All integer parsing (`/proc` stat, pids, starttime) uses checked conversions (`std::from_chars`), rejects overflow and trailing garbage; `/proc/<pid>/stat` parsed from the **last** `)`.
21. Input size caps: `ReadMaps` output ≤ 16 MiB, `cmdline` ≤ 4096, JSON line ≤ 1 MiB, bus message ≤ default `max_message_size`.
22. systemd unit scored with `systemd-analyze security`; each capability and syscall group justified; CAP_SYS_ADMIN absent; `strace` run shows no denied syscalls on the golden path.
23. `fuzz_helper_protocol` ran ≥ 24 h clean; method argument fuzzing via `busctl`-driven script ran clean under ASan build of the helper.
24. Stdio mode refuses to run unless started by `pkexec` (`PKEXEC_UID` + `SO_PEERCRED` match) and serves exactly one client.
25. Policy file validated with `polkit-policy-validate` (`pkaction --verbose --action-id …` for each ID); defaults reviewed: `allow_any=no`, writes never `_keep`.
26. D-Bus policy allows only root to own the name; checked that an unprivileged process cannot claim the name (test with `dbus-send` as a normal user).
27. Flatpak manifest permissions reviewed (no `--talk-name` to session bus beyond need; `--device=all` optional, documented).
28. GUI side: `HelperClient` never trusts returned fds blindly — `fstat` check (`S_ISBLK` for devices, regular `/proc` file for memory) before wrapping in a `ByteSource`.
29. Threat-model table (§8.1) re-read against the final implementation; deviations recorded.
30. Reproducible build + signed release checksums; helper installed `0755 root:root`, not writable by anyone else (`namcap`/package lint passes).

### 8.6 Script sandbox (Lua 5.4)

- **Environment whitelist.** A fresh `lua_State` per script, loaded with `luaL_requiref` only for: `_G` (restricted), `string`, `table`, `math`, `utf8`, `coroutine`. Base functions kept: `assert, error, ipairs, next, pairs, pcall, xpcall, select, tonumber, tostring, type, rawequal, rawget, rawset, rawlen, setmetatable, getmetatable`. **Removed/never opened:** `io`, `os`, `package`, `debug`, `require`, `dofile`, `loadfile`, `load` with binary chunks (`load` is replaced by a wrapper accepting only text mode `"t"` and an explicit fresh environment, chunk size ≤ 64 KiB), `collectgarbage` (replaced by a read-only `collectgarbage("count")` stub), `string.dump`, `os.exit`. `math.random` seeded deterministically (`hnx.seed`), so results are reproducible.
- **Memory cap:** custom `lua_Alloc` counting bytes, **64 MiB per script** (256 MiB total across scripts); exceeding returns NULL → Lua raises `not enough memory` → parse error `E_SCRIPT_MEMORY`.
- **CPU cap:** `lua_sethook(L, hook, LUA_MASKCOUNT, 10000)`; the hook checks a `std::stop_token` (cancellation) and a monotonic deadline: **2 s wall time per top-level call** by default (`script_timeout_ms`, settable 100–60000 in Settings and per format via `limits:`); on expiry it raises a non-catchable error (the hook sets a flag; `pcall` handlers rethrow when the flag is set).
- **Size caps:** `string.rep` and string concatenation results ≤ 16 MiB (wrapped `string.rep`; concat checked via the allocator cap), tables ≤ 1 M array elements per `hnx.array` result, `hnx.read` ≤ 1 MiB per call, total bytes read per call ≤ 256 MiB, recursion depth ≤ 200 (`LUAI_MAXCCALLS` lowered).
- **No filesystem/network/process:** there is no API to reach them; the only I/O is `hnx.read`.
- **Deterministic:** no clocks (`os.time` absent), no random without seed, iteration order of `pairs` on `hnx` tables documented as undefined and tests avoid depending on it.
- **How scripts get bytes:** only through `hnx.read(offset, len)` / `hnx.stream` bounded to the **immutable document `Snapshot`** the parse started on; reads beyond `size` return a short string plus `eof=true`; scripts cannot write the document (edit-through goes via the UI, not scripts, in v1).
- **Crash isolation:** the whole script runs under `lua_pcall` with a message handler that attaches the field path and offset (`hnx.current_path()`, `hnx.current_offset()` maintained by the engine); every `process:`/`script:` call from a format and every `hnx.*` callback is wrapped in `pcall`. Errors never propagate as C++ exceptions across the Lua boundary (`LUAI_THROW` uses C `longjmp` and the engine compiles Lua as C). Errors become `ParseNode`s with `error: {code, message, path, offset}` (R8.10) and the parse continues with the next sibling when possible. A script that corrupts its own state only invalidates its `lua_State`, which is discarded.
- **Format-script cache:** compiled chunks cached by SHA-256 of the source; `ScriptCache` never persists compiled bytecode to disk.

### 8.7 Parsing untrusted input

Rules applying to every parser in `hnxformat`, `hnxdisk`, `hnxanalysis`, `hnxmemory` and `core/exportfmt` importers:

1. **All reads go through a bounds-checked `Stream`/`ByteSource` read** returning `Result`; raw pointer arithmetic on file data is forbidden (clang-tidy custom check + review). Every offset/length is a `u64` validated with checked arithmetic (`__builtin_add_overflow`, `std::in_range`) before use.
2. **Recursion depth ≤ 256** (parse nodes, ASN.1 nesting, PDF objects, JSON/YAML nesting in loaders, expression ASTs). Exceeding yields `E_DEPTH` with path.
3. **Array/element caps:** default 1 M elements per array and 4 M nodes per parse (configurable lower per format via `limits:`), 200 000 materialised nodes in the UI; string fields ≤ 16 MiB.
4. **Pointer/offset cycle detection:** the engine keeps a visited set of `(typeId, absoluteOffset)` for pointer-follow fields and errors with `E_CYCLE` on re-entry; instance (lazy) evaluation has a dependency-cycle detector.
5. **Allocation guard:** no allocation sized directly by an input field; sizes are clamped against the `ByteSource` size and caps first.
6. **Decompression bombs:** every codec (`transform::Codec`) and every `process:` step has an output cap of **512 MiB absolute** and **ratio ≤ 1:1000** (checked incrementally; abort when `out > 1000 × in_consumed + 1 MiB`), streaming only (never inflate to a temp buffer larger than 64 MiB), cancellable through `std::stop_token`. Trial decoding in the classifier uses a 4 MiB output cap.
7. **Timeouts/budgets:** each parse runs with a step budget (≈ 50 M interpreter steps) and a 5 s wall budget in background tasks; HXE evaluator has a 1 M-step cap per expression; PCRE2 uses `pcre2_set_match_limit` / `depth_limit` / `heap_limit` (10 M / 10 k / 64 MiB) and JIT stack 1 MiB; YARA scans use the scan timeout and `YR_MAX_MATCHES`-style per-rule caps.
8. **Container decoders** (qcow2/VHD/VHDX/VMDK/VDI/EWF) additionally: refuse L1/L2 tables or BAT larger than the file or 1 GiB; refuse cluster sizes outside spec ranges; detect backing-file loops (depth ≤ 16, no absolute paths outside the image's directory, never follow symlinks); cap cluster cache at 64 MiB; unallocated/zero clusters are `Hole` regions, corrupt table entries become `Unreadable` regions instead of errors that abort viewing.
9. **Partition/filesystem parsers** (MBR/GPT/LVM/ext4…): table sizes validated against device size; ≤ 128 GPT entries read by default (field `NumberOfPartitionEntries` up to 4096 honoured with cap), no recursion on extended-partition chains beyond 128 links (cycle check on LBA).
10. **Errors, not crashes:** parsers return partial trees with errors attached; the UI never discards what it could parse.
11. **No `eval` of data**: format YAML contains HXE expressions only; the YAML loader is a strict subset (no anchors beyond schema-allowed merge, no tags, no custom constructors, max document size 8 MiB, max alias expansion 0).
12. **Importers** (`import-ksy`, Intel HEX/S-record, Base64/…): line length and total size capped; unknown directives reported, never executed.

### 8.8 Fuzzing

One libFuzzer target per parser, in `tests/fuzz/<name>.cpp`, built by the `fuzz` preset (`clang -fsanitize=fuzzer,address,undefined`, `-fno-omit-frame-pointer`), each with its dictionary `tests/fuzz/dict/<name>.dict` and corpus under `tests/fuzz/corpus/<name>/` (seeded from golden samples and minimised with `-merge=1`).

| Target | Input | Notes |
|---|---|---|
| `fuzz_yaml_loader` | `.hnxfmt.yaml` text | loader + schema validation |
| `fuzz_format_engine` | first byte selects built-in format, remainder = sample | one corpus dir per built-in format (`corpus/format/<id>/`, seeds = golden samples); `tests/fuzz/format_ids.txt` is generated from `hnxhex-fmt list` |
| `fuzz_hxe_expr` | expression string (+ synthetic context) | lexer/parser/evaluator |
| `fuzz_lua_api` | script text + data blob | run inside sandbox limits (reduced to 50 ms/4 MiB) |
| `fuzz_ksy_import` | `.ksy` text | YAML + converter, then validate output |
| `fuzz_codecs` | selector byte + data | each `transform::Codec` decompressor and AES/RC4/XOR |
| `fuzz_text_codecs` | codec id + bytes | all `CellGlyph` decoders incl. ICU |
| `fuzz_export_import` | format id + bytes | export→import round trip must be lossless |
| `fuzz_qcow2`, `fuzz_vhd`, `fuzz_vhdx`, `fuzz_vmdk`, `fuzz_vdi` | image file | container sources + `read` at random offsets |
| `fuzz_mbr_gpt` | disk-head blob | `PartitionModel` |
| `fuzz_procmaps` | `/proc/<pid>/maps` text | `ProcMaps` parser |
| `fuzz_project_file` | `.hnxproj` JSON | `ProjectFile` + schema |
| `fuzz_helper_protocol` | JSON-line stream | helper's stdio request parser (`HelperProtocol.hpp`) with a mock backend |

**Schedules.** PR smoke: `fuzz.yml` runs each target for **60 s** (`-max_total_time=60 -rss_limit_mb=2048 -timeout=5`) on the committed corpus, fails on any crash/timeout/OOM and uploads the reproducer. Nightly: **1 h per target** with libFuzzer (`-fork=4`) and **AFL++** (`afl-clang-fast++` build of the same harnesses via `LLVMFuzzerTestOneInput` shim `-DHNX_FUZZ_AFL=ON`, `AFL_USE_ASAN=1`), corpora cached via `actions/cache` and merged back as a PR (`chore(fuzz): update corpora`) only by a maintainer. Release gate (M10): a **72 h campaign** across all targets with no new crash. Crashers become regression tests in `tests/unit/regress/` (reproducer files committed under `tests/fuzz/crashers/` once fixed). OSS-Fuzz application after 1.0 is optional (needs a public project with ≥ 1 maintainer contact; `build.sh` already provided by the `fuzz` preset).

### 8.9 Sanitizers and hardening in CI

| Config | When | Scope |
|---|---|---|
| ASan + UBSan (`asan`/`ubsan` presets, GCC and Clang) | every PR (`sanitizers.yml`) | all unit, property, golden tests, helper protocol tests; `ASAN_OPTIONS=detect_leaks=1:strict_string_checks=1`, `UBSAN_OPTIONS=halt_on_error=1:print_stacktrace=1` |
| TSan (`tsan` preset, Clang) | nightly | `TaskScheduler`, `PageCache`, `PieceTree` snapshots, search, hashing multi-thread tests only (full UI under TSan is too slow and Qt is not instrumented) |
| MSan | **not used** | MemorySanitizer needs every dependency (libstdc++/libc++, Qt, ICU, OpenSSL, zlib…) rebuilt with instrumentation; Arch packages are not instrumented, so MSan yields unusable false positives. Uninitialised reads are covered instead by ASan+UBSan (`-fsanitize=undefined,integer`-subset), `-ftrivial-auto-var-init=pattern` in debug builds, and nightly `valgrind --tool=memcheck` replay of the fuzz corpora. |
| Coverage (`coverage` preset, Clang `-fprofile-instr-generate -fcoverage-mapping`) | PR, report as artifact | core libs ≥ 80 % lines (§9.2) |

Hardening flags (all release builds, set in `cmake/HnxCompilerFlags.cmake`): `-D_FORTIFY_SOURCE=3 -O2`, `-D_GLIBCXX_ASSERTIONS`, `-fstack-protector-strong`, `-fstack-clash-protection`, `-fcf-protection=full`, `-fno-delete-null-pointer-checks`, `-ftrivial-auto-var-init=zero` (release) / `pattern` (debug), `-fPIE -pie`, linker `-Wl,-z,relro,-z,now,-z,noexecstack,-z,separate-code`, `-Wl,--as-needed`. Warnings: `-Wall -Wextra -Wpedantic -Wconversion -Wshadow -Wformat=2 -Werror` in CI; Clang additionally `-Wthread-safety`.

### 8.10 Safe defaults

- **Devices open read-only.** Write needs a per-session, per-device unlock dialog showing device model/size/mountpoints, then polkit `device-write` (always re-authenticated) and, for mounted devices, the retyped-name force confirmation. The lock icon in the toolbar/status bar shows state; closing the tab re-locks.
- **Process memory is read-only until unlock**; unlock is per-tab and shows the process name, pid, uid and a warning that writes can crash the target; pid 1, kernel threads and the helper itself can never be unlocked.
- **System memory is read-only always**; unavailable states are explained (lockdown, STRICT_DEVMEM, missing `/proc/kcore`) with the kernel parameter hints (`iomem=relaxed` noted, not recommended).
- **Format directories trust model (VS Code workspace-trust style).** Built-in and `$XDG_DATA_HOME/hnxhex/formats/` definitions are trusted. A **project-local** format directory (declared in a `.hnxproj` or found next to the opened file as `.hnxhex/formats/`) is untrusted until the user clicks "Trust this folder" (stored per canonical path + SHA-256 of the directory listing in `$XDG_STATE_HOME/hnxhex/trust.json`). Untrusted folders load **declarative definitions only; Lua scripts, detectors with Lua and `process:` steps are disabled** and flagged in the Log panel. CLI `hnxhex-fmt` takes `--trust-project-dirs` to opt in.
- **No network access at all:** no telemetry, update checks, remote format repositories or crash upload; `QtNetwork` is not linked; Flatpak manifest uses `--unshare=network`.
- **YARA rules are user-provided only** (files the user selects; nothing bundled except a tiny optional demo set); compiled rules are never loaded from untrusted project folders without trust.
- **Carving and exporting write only to an explicit target** chosen in a dialog (portal file chooser); never overwrite without confirmation; default carve-to-tab keeps data in memory/`memfd`.
- **Atomic saves** never follow a symlink swap: temp file created with `O_EXCL|O_NOFOLLOW` in the same directory, `fsync`, `renameat2(RENAME_NOREPLACE)` where the backup is kept; permissions/ownership/xattrs preserved best-effort.
- **Project sidecars** written `0600`; auto-loaded only for files the user opens; ignored (with warning) if owned by another uid.
- **Crash handling** writes no file contents: minimal `SIGSEGV` handler logs a backtrace to the journal/stderr only.

## 9. Testing strategy

Tests are part of every task (§9.10). The strategy is a pyramid: many fast deterministic unit and property tests on the Qt-free core, golden tests that make the format library self-verifying, fuzzers on every parser, and a thin layer of UI, screenshot and Wayland smoke tests. Everything runs in the `archlinux:latest` CI container (D4) through CTest presets.

### 9.1 Test pyramid and directories

```
            manual matrix (9.9)                  ← per release, ~2 h
         Wayland smoke (9.6) / screenshot (9.7)  ← tens of tests, ≤ 5 min
       golden: formats + classifier (9.4)        ← one per sample, ≤ 3 min
     fuzz smoke (9.5)  ·  benchmarks (9.8)       ← 60 s/target, gated by bench.yml
   property (9.3, RapidCheck)                    ← thousands of random cases per test
 unit (9.2, Catch2 v3)                           ← ≥ 2 000 tests, < 60 s total
```

| Path | Content | CTest label |
|---|---|---|
| `tests/unit/<module>/` | Catch2 tests mirroring `src/` (one test file per source file) | `unit` |
| `tests/property/` | RapidCheck properties (via `rapidcheck/extras/catch`) | `property` |
| `tests/golden/` | CTest driver that enumerates `formats/**/*.tests/` and `tests/golden/classifier/` and runs `hnxhex-fmt test` | `golden` |
| `tests/fuzz/` | libFuzzer harnesses, `corpus/`, `dict/`, `crashers/` (§8.8) | `fuzz` (smoke, not in default run) |
| `tests/ui/` | Qt Test widget tests, Wayland smoke scripts (`wayland/*.sh`, `*.json` test scripts), `golden/` screenshot PNGs | `ui`, `wayland` |
| `tests/bench/` | Google Benchmark + callgrind runner (§7.5) | `bench` (not in default run) |
| `tests/samples/` | small shared sample files + `PROVENANCE.md` | – |

**Sample licensing rules (`tests/samples/PROVENANCE.md` and every `formats/**/<id>.tests/PROVENANCE.md`).** Only (a) files **generated by our own scripts** (preferred; the script lives in `tools/samples/<name>.py` or `tests/samples/gen/` and the file is reproducible byte-for-byte from a seed), (b) files created by a tool we ran on our own input (command line recorded), or (c) third-party files with a **permissive licence** (CC0, MIT, BSD, Apache-2.0, public domain) with URL, licence, SHA-256 and retrieval date recorded. Never commit copyrighted media/documents, malware, or files containing personal data. Each sample ≤ 64 KiB unless justified (≤ 1 MiB hard cap; larger cases are generated at test time). CI job `provenance` fails when a file under a samples/tests dir is missing from its `PROVENANCE.md`.

### 9.2 Unit tests

- **Framework:** Catch2 **v3** (system `catch2` 3.x; `HNX_VENDOR_CATCH2` fallback), linked as `Catch2::Catch2WithMain`; test discovery via `catch_discover_tests` so each `TEST_CASE` is a CTest test (filterable with `ctest -R`).
- **Naming:** file `tests/unit/<module>/<SourceName>Tests.cpp`; `TEST_CASE("PieceTree: insert at end splits no piece", "[edit][piecetree]")` — `"<Class>: <behaviour>"` with tags `[module][class]`; use `SECTION`s for variants and `GENERATE` for parameter tables (endianness, codecs, sizes).
- **One test file per source file** in `src/core|format|analysis|disk|memory`; `ui` gets Qt Test files (§9.6). Executables: `hnx_unit_core`, `hnx_unit_format`, `hnx_unit_analysis`, `hnx_unit_disk`, `hnx_unit_memory`, `hnx_unit_ui`.
- **Rules:** deterministic (no wall-clock, no network, no `/dev` access, temp files only under `std::filesystem::temp_directory_path()` via a `TempDir` fixture, fixed RNG seeds), < 100 ms per test case, no sleeping (use `std::latch`/condition variables), table-driven tests for codecs/types/errors, **every public `Result` error path has a test**, helper/IPC code tested against a mock `sd-bus` shim and a `socketpair` backend.
- **Coverage:** `coverage` preset (Clang source-based coverage, `llvm-cov export -format=lcov`, `llvm-cov report`) gates **≥ 80 % line coverage for `hnxcore`, `hnxformat`, `hnxanalysis`, `hnxdisk`, `hnxmemory`** (per library, enforced in `ci.yml` by `tools/check_coverage.py`); `hnxui` is reported only; `src/helper` ≥ 85 %. New or changed lines must be ≥ 80 % covered (diff coverage warning, not gate).
- **Test doubles:** `FakeByteSource` (in `tests/support/`) with scripted holes, unreadable ranges, injected short reads, `EIO`, and a generation bump to simulate external change; `ManualClock`; `ScriptedTaskScheduler` (single-threaded deterministic).

### 9.3 Property-based tests (RapidCheck)

RapidCheck (vendored via FetchContent pin, D16) with Catch2 integration. Default 100 cases per property in `unit`/PR runs; `RC_PARAMS="max_success=10000"` nightly. Failures print the shrunk sequence and seed; the seed is stored in the CI artifact (`RC_PARAMS=reproduce=...`).

| Property file | Model | Property |
|---|---|---|
| `PieceTreeProperty.cpp` | `std::vector<uint8_t>` reference | After a random op sequence (insert, delete, overwrite, undo, redo, save-reload), `Document` bytes == reference bytes; size equal; random `read(off,len)` equal; persistent-tree invariants hold (fanout bounds, piece lengths sum, no empty pieces, balanced depth ≤ ⌈log₁₆ n⌉+1); old `Snapshot`s taken at random points are **unchanged** after later edits |
| `UndoRedoProperty.cpp` | reference snapshots | `undo^k` then `redo^k` restores identical bytes; typing-run coalescing never changes final bytes; selection restore valid |
| `SaveReloadProperty.cpp` | reference vector + tmpfs file | all three strategies (in-place when same size, atomic rename, streaming) produce byte-identical output to the reference; interrupted-by-cancel save leaves original intact |
| `PageCacheProperty.cpp` | direct `pread` | for random read sequences with concurrent invalidations (generation bumps) `PageCache::read` equals the source bytes; cap never exceeded; no read returns stale data after `invalidate` |
| `SearchProperty.cpp` | naive `std::search` / byte-wise matcher | literal, wildcard (`??`, nibble wildcards), case-insensitive text and value search return **exactly** the naive hit set for random haystacks/needles incl. chunk-boundary overlaps (chunk size randomised 1…4096), every SIMD path (`HNX_FORCE_ISA=scalar|sse2|avx2|neon`) identical; regex vs `std::regex`-free oracle for a constrained grammar; `?` count and overlaps handled |
| `CodecRoundTrip.cpp` | identity | `decompress(compress(x)) == x` for every `transform::Codec` at random levels and sizes (0…1 MiB), streaming with random chunk splits equal one-shot; AES/RC4/XOR encrypt→decrypt identity |
| `TextCodecProperty.cpp` | ICU/own decoders | per-byte `CellGlyph` decoding of random bytes never crashes; valid-encode(random code points) → decode round trip yields lead/continuation structure matching the encoded length; UTF-16 surrogate pairs span cells correctly |
| `ExportImportProperty.cpp` | identity | `import(export(bytes, fmt), fmt) == bytes` for every `exportfmt` format (C array, Rust, Python, Go, Java, C#, JS, Pascal, Base64/32, Ascii85, Intel HEX, S-record, xxd, hex string, raw); HTML/RTF export is export-only and checked for well-formed output |
| `HxeProperty.cpp` | reference evaluator (`__int128`/`std::format` oracle, independently written in the test) | random arithmetic expression trees pretty-printed to HXE source evaluate to the oracle value (wrap-around semantics at u64/i64 per spec); parse(print(ast)) == ast; no input string crashes the lexer |
| `CrcProperty.cpp` | bitwise Rocksoft reference implementation | for every CRC in `CrcCatalogue` and random custom parameters (width 1…64, reflect flags, init, xorout), table/slicing-by-8/PCLMUL result == bitwise result on random data and random split points (incremental update) |
| `HashProperty.cpp` | OpenSSL one-shot | incremental hashing with random chunking == one-shot; multithreaded BLAKE3 == single-thread |
| `RegionMapProperty.cpp` | interval set oracle | insert/merge/query behave like a naive sorted interval list |
| `DiffProperty.cpp` | patch oracle | applying the diff of (a,b) to a yields b for random edit scripts (inserts, deletes, moves); diff of identical inputs is empty |
| `GotoProperty.cpp` | printf oracle | formatting a random offset in any base then evaluating via HXE returns it |

### 9.4 Golden tests for formats and the classifier

**Formats (`hnxhex-fmt test`).** Every format has `formats/<category>/<id>.tests/` containing `<sample>.bin` (or a descriptive name) and `<sample>.expected.json` (the parse tree JSON emitted by `hnxhex-fmt parse`, with offsets, sizes, values, enum names, errors). `hnxhex-fmt test <def>` parses each sample, normalises (sorted keys, floats printed with `%.9g`), diffs against the expected JSON and exits 1 on any difference, printing a unified diff with the field path. CTest registers one test per format (`golden.<id>`), so `ctest -R golden.png` works. Rules: ≥ 3 samples per shipped format (minimal valid, typical, and an edge/corrupt case whose expected JSON contains the `error` with path+offset); each sample byte range must be fully attributed or the test reports uncovered ranges (`--require-coverage 0.95` in CI for binary containers); `hnxhex-fmt validate` runs first.
**Updating:** `hnxhex-fmt test <def> --update` rewrites `.expected.json` files; the diff of `*.expected.json` **must be reviewed line by line in the PR** (the PR description states why the tree changed); `--update` refuses when the working tree has unrelated changes to the format file's `.tests/` dir; never auto-update in CI (`CI=1` makes `--update` an error).

**Classifier (`tests/golden/classifier/`).** A labelled corpus `corpus.csv` (`file,offset,length,expected_label,notes`) with generated samples (zlib/gzip/zstd/lz4/xz/bzip2 streams, high-entropy random, AES-CTR output, zeros, 0xFF, repeating patterns, ASCII/UTF-16LE text, Base64/hex text, x86-64/ARM64/ARM/RISC-V code blobs assembled with `llvm-mc` from tiny sources in the repo, PE/ELF headers, DER/X.509, crypto constant tables, PCM audio, raw RGB image data). `hnxhex-fmt classify --corpus tests/golden/classifier/corpus.csv --report json` evaluates the pipeline: **top-1 accuracy ≥ 90 % per verdict** (each verdict has ≥ 20 cases), overall top-3 ≥ 97 %, false-positive rate for "random/encrypted" on text/code ≤ 2 %, and region-range IoU ≥ 0.8 for scan tests. Per-verdict results are a table in the CI job summary; the threshold file `tests/golden/classifier/thresholds.json` may only be lowered with an explicit PR note.

### 9.5 Fuzzing

Reference §8.8 for targets, corpora, schedules (60 s PR smoke, 1 h nightly with libFuzzer + AFL++, 72 h pre-1.0) and the crash-to-regression-test workflow. Fuzz smoke is invoked by `ctest -L fuzz --preset fuzz` locally.

### 9.6 UI tests

- **Qt Test widget tests (`tests/ui/*Tests.cpp`, `hnx_unit_ui`)** run with `QT_QPA_PLATFORM=offscreen`: `ActionRegistry` (every action id unique, has text/icon/shortcut-conflict check, menu tree equals §5 spec generated list), `ShortcutMap` HxD defaults, `HexView` keyboard handling via `QTest::keyClick` (typing hex digits, insert/overwrite, selection with Shift+arrows, block selection), `ViewLayout` golden `FrameModel` dumps, `GotoDialog` expression feedback, `SettingsDialog` round trip, `DocumentTab` lifecycle (modified/read-only markers, tooltip), `HexViewAccessible` (role/name/text via `QAccessible` interface), command palette ranking. Model/view classes tested with `QAbstractItemModelTester`.
- **Wayland smoke tests** (`tests/ui/wayland/`, ctest label `wayland`, run in the `ui` CI job): the harness script `run_wayland_test.sh` starts **`weston --backend=headless --renderer=pixman --socket=hnx-test --width=1280 --height=800`** (D16 primary), exports `WAYLAND_DISPLAY=hnx-test XDG_RUNTIME_DIR=<tmp 0700> QT_QPA_PLATFORM=wayland`, **unsets `DISPLAY`** and `QT_QPA_PLATFORM_PLUGIN_PATH` overrides, and launches `hnxhex --test-script <file.json> --test-report out.json`. The in-app test driver executes actions (`open`, `type`, `key`, `click`, `scroll`, `resize`, `screenshot`, `assert`) and exits with the assertion result; alternatively QtTest binaries use `QTest::qWaitForWindowExposed`. Checks: (1) window maps natively: `QGuiApplication::platformName()=="wayland"` and `xdg_toplevel` present (`weston-info`/`WAYLAND_DEBUG=1` log shows `xdg_toplevel`), no `xcb` plugin load and no XWayland process (R1.1); (2) **fractional scaling** via the secondary compositor **sway headless** (`WLR_BACKENDS=headless WLR_RENDERER=pixman sway -c headless.conf` with `output HEADLESS-1 scale 1.5`, then 1.25 / 1.75 in separate runs) — asserts `devicePixelRatio()==1.5`, a screenshot (`grim -o HEADLESS-1`) of the hex view has crisp glyphs (edge-sharpness metric: fraction of grey ramp pixels in a 1-px-stem glyph ≤ threshold compared with the integer-scale reference) and no resampling blur (R1.2); weston's own `--scale` only supports integers, which is why sway is used for fractional runs; (3) **clipboard round trip** with `wl-clipboard`: app copies a selection (`edit.copy_as.hex`), `wl-paste --type text/plain` returns the expected string; `echo -n abc | wl-copy` then app paste inserts `abc`; large selection (16 MiB) copy completes without blocking the UI (frame-time assertion); primary selection via `wl-paste --primary` after selecting text in the text column (R1.4); (4) **DnD smoke** where possible: intra-app tab reorder and tab detach via synthesised Qt events; cross-app DnD is not automatable headless and is covered in the manual matrix; (5) **docking**: floating a KDDockWidgets panel and re-docking by drag works without global coordinates (R1.7), layout save/restore round trip through `LayoutSaver`; (6) single-instance: second `hnxhex file2` activates the first window through D-Bus (`dbus-run-session` in the harness) with `xdg-activation` token passed; (7) text-input-v3: `weston` has no IME, so only the `QInputMethodEvent` path is asserted via `QTest::inputMethodEvent` (real IME in the manual matrix).
- Reliability caveat: headless Wayland in GitHub containers is unverified (tech-landscape §13); the `wayland` label job is `continue-on-error: true` until it passes 20 consecutive nightly runs (tracked in M1 acceptance), then becomes required; `offscreen` tests are always required.

### 9.7 Screenshot tests

- **Determinism:** bundled font `tests/ui/fonts/HNxTestMono.ttf` (SIL-OFL, e.g. a pinned build of Hack/DejaVu Sans Mono with provenance recorded) loaded via `QFontDatabase::addApplicationFont`, `QT_ENABLE_HIGHDPI_SCALING=1 QT_SCALE_FACTOR=1`, `QT_QPA_PLATFORM=offscreen`, fixed in-app theme (`themes/hnx-test.json`, no system accent), fixed window size 1280×800, animations disabled (`HNX_NO_ANIMATIONS=1`), fixed clock/dates, fixed sample files, hinting `PreferNoHinting`, grayscale AA only (no subpixel LCD).
- **Renderers:** `RasterRenderer` always; `RhiRenderer` through Qt RHI with the **software backend** (`QSG_RHI_BACKEND=opengl LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=llvmpipe`, or Vulkan `lavapipe`). Parity test: RhiRenderer vs RasterRenderer on the same `FrameModel` must be within the threshold below (gate for making Rhi the default, D10).
- **Scenes:** default window with PNG sample, modified bytes + selection, byte-class colouring, structure colouring, dark/light themes, 8/16/32 bytes per row, UTF-16 text column, disk-mode preset, classifier panel, partition map, each at scale 1.0 and 1.5 (via `QT_SCALE_FACTOR=1.5`).
- **Comparison:** `tests/ui/compare_png.py` (or C++ `ScreenshotCompare` in `tests/support/`) computes per-pixel max-channel delta; test passes if **≤ 0.1 % of pixels have Δ > 8** (of 255) and the largest connected differing region is < 16×16 px; writes `*.actual.png` and `*.diff.png` into the CTest output dir (uploaded as CI artifact on failure).
- **Golden PNGs:** `tests/ui/golden/<scene>@<scale>.png` (8-bit RGB, `oxipng`-optimised, ≤ 150 KiB each); `HNX_UPDATE_GOLDEN=1 ctest -L screenshot` regenerates them; update PRs must include the new PNGs and a reviewer eyeball; CI forbids `HNX_UPDATE_GOLDEN`. Goldens are generated in the CI container image (same Arch package versions); a pinned `qt6-base` bump may need a refresh in the same PR.

### 9.8 Benchmarks as tests

Benchmarks (§7.5) double as correctness smoke tests: `ctest -L bench-smoke` runs each micro benchmark for one iteration on tiny inputs (checks it builds, runs, and asserts result equality against a reference where meaningful, e.g. search hit counts). Perf gating is in `bench.yml` (§7.7), not in the default `ctest` run, to avoid flaky failures.

### 9.9 Manual test matrix per release

Run before every tagged release (a checklist in `docs/user/release-checklist.md`, results pasted into the release PR):

| Dimension | Values |
|---|---|
| Compositor | KDE Plasma 6 (KWin), GNOME (Mutter), Sway, Hyprland |
| Scale | 100 %, 125 %, 150 %, 175 %, 200 % |
| Theme | light, dark, high contrast; accent colour change at runtime |

Per cell (minimum: every compositor × {100, 150, 200} × {light, dark}; the other scales on KWin and Sway): launch native Wayland (`xlsclients` empty), window decorations (SSD on KDE, CSD on GNOME), crisp text, open 1 MiB and 10 GiB file, scroll with wheel/touchpad/scrollbar drag, resize, undock/re-dock a panel and a tab, clipboard to/from another app, DnD file onto window, portal file chooser, IME composition (fcitx5/ibus) in Find box, multi-monitor with different scales (move window), suspend/resume. Plus: disk mode on a USB stick and loop device (polkit prompt appears, read-only default, write unlock), process memory of a test target, **Orca screen-reader pass** (menus announced, HexView cell/row names, Inspector fields, status bar updates, keyboard-only operation incl. command palette), HiDPI 4K@200 % scroll smoothness with the frame overlay, Flatpak build smoke (file chooser portal, helper absent → feature explained), AUR package install/uninstall.

### 9.10 Definition of done for any task

A task (§10) is done only when **all** hold:

1. `cmake --build --preset dev` is warning-free with `-Werror` on GCC and Clang.
2. `ctest --preset dev` passes, including the task's named checks; `ctest -L property` for touched edit/search/codec code.
3. `clang-format --dry-run --Werror` and `cmake-format --check` pass on changed files; `ruff check` / `ruff format --check` for `tools/*.py`; `yamllint` for `formats/**`.
4. `clang-tidy` (config in §11.3) is clean on changed files.
5. New code has tests: unit tests for every new public function/error path, a property test when an oracle exists, a golden test for every new format/detector, a fuzz target or corpus update for every new parser; diff coverage ≥ 80 %.
6. For perf-sensitive tasks: the relevant benchmark exists and meets its budget (§7.1).
7. ASan+UBSan preset passes locally for the touched module (`ctest --preset asan -R <module>`).
8. Documentation updated: `docs/` (architecture/user/formats), `CHANGELOG.md` `[Unreleased]` entry for user-visible changes, schema files regenerated when a model changed.
9. The task block's **`Reqs:`** line is present and accurate, and `python tools/gen_traceability.py --check` passes (every requirement ID maps to ≥ 1 task).
10. Commit(s) follow §11.4 (Conventional Commits, no AI attribution trailers) on a `feat/<milestone>-<slug>` branch, merge via PR with green CI (§11.5).

## 10. Milestones

Milestones are ordered so that every release is usable on its own.

- **M1 is the MVP.** It must already beat GHex and Bless and match HxD for core viewing and editing (Q1).
- **Formats come next (M3)**, then analysis.
- **Privileged modes come late (M5, M6).** They depend on a stable core and add attack surface.

Each milestone ends with a tagged pre-release (`v0.N.0`), a benchmark baseline and an updated traceability table.

| ID | Name | Release | Depends on | Theme |
|---|---|---|---|---|
| M0 | Foundations | — | — | Repo, build, CI, test harnesses, core utilities, agent docs |
| M1 | MVP viewer/editor | v0.1.0 | M0 | Open/view/edit/save/search/inspector/tabs/row width/encodings, raster renderer |
| M2 | Pro editing & navigation | v0.2.0 | M1 | Selections, byte ops, copy/export/import, regex/wildcard, bookmarks + sidecar, palette, GPU renderer, minimap |
| M3 | Format engine & CLI | v0.3.0 | M1 (M2 for colouring/minimap layers) | YAML formats, Lua, schema, `hnxhex-fmt`, Structure panel, batch A formats |
| M4 | Analysis I + classifier | v0.4.0 | M3 | Hashes, strings, entropy, disassembly, transforms, classifier + scan + carving |
| M5 | Disk & image mode | v0.5.0 | M3, M4 (classifier for partition contents) | udisks2/helper, block devices, partitions, filesystem defs, containers |
| M6 | Memory mode | v0.6.0 | M5 (helper) | Process memory, regions, snapshots, kcore/devmem detection |
| M7 | Compare & visualization II | v0.7.0 | M2, M4 | Diff, digram/trigram, Hilbert, bitmap view, YARA |
| M8 | Format library & view API | v0.8.0 | M3, M4 | Custom views, format batch B, full verdict catalogue, Kaitai bundle |
| M9 | Polish & platform | v0.9.0 | M1–M8 | Themes, accessibility, compositor matrix, onboarding, perf pass |
| M10 | 1.0 release | v1.0.0 | M9 | Packaging, docs, security review, fuzz campaign, release |

**Parallelism.**

- M5/M6 (privileged), M7 (diff/visualization) and M8 (formats) can proceed in parallel once M4 is merged. They touch disjoint directories: `src/disk`, `src/memory`, `src/helper` / `src/analysis/diff`, `src/analysis/visual` / `formats/`, `src/format/views`.
- Within a milestone, tasks whose `Depends:` lists are satisfied can be assigned to different agents at the same time.

**Task conventions** (spine §G):

- Each task is one agent session: ≈ 300–1500 changed lines and ≤ ~12 files.
- Tests live with the task.
- `Depends:` lists task IDs. A bare milestone ID (e.g. `M3`) means "that milestone is merged". Agents may narrow it to the specific task when picking the work up.
- `Checks:` are the exact commands the agent must run green before opening the PR.
- `Reqs:` feed the traceability table (§13) mechanically.

### M0 — Foundations

**Goal:** Create a buildable, linted, tested, CI-gated empty skeleton so that every later task starts from a green `master`: repository layout, GPL-3.0-or-later licensing with SPDX headers, CMake presets and a system-first dependency module, sanitizer/fuzz/benchmark harness skeletons, the `hnx::util` primitives, the `hnx::TaskScheduler` that all background work uses, repo rules files for agents, and the traceability tool that keeps the plan honest. No user-visible feature ships in M0.

**Scope:**
- Directory skeleton exactly as spine B (empty `src/*` libraries with one compiled placeholder each so `hnxcore`, `hnxformat`, `hnxanalysis`, `hnxdisk`, `hnxmemory`, `hnxui` exist as CMake targets; `hnxhex-helper` target deferred to M5).
- `LICENSE` (GPL-3.0-or-later full text), `LICENSES/` (GPL-3.0-or-later.txt, CC0-1.0.txt), `REUSE.toml`, SPDX header policy (`SPDX-License-Identifier: GPL-3.0-or-later` in code, `CC0-1.0` in `formats/**`, `detectors/**`, `schemas/**`).
- `CMakeLists.txt`, `CMakePresets.json` with presets `dev`, `release`, `asan`, `ubsan`, `tsan`, `fuzz`, `coverage`, `bench` (+ matching build/test presets); `cmake/HnxCompilerFlags.cmake`, `cmake/HnxSanitizers.cmake`, `cmake/HnxFuzz.cmake`, `cmake/HnxDeps.cmake` (system-first, `FetchContent` fallback pinned by tag + SHA256 behind `HNX_VENDOR_<LIB>=ON`).
- Test harnesses: Catch2 v3 (unit), RapidCheck with its Catch2 module (property), Google Benchmark skeleton + `hnxhex-bench` CLI skeleton, libFuzzer skeleton (Clang `-fsanitize=fuzzer`), Qt Test directory stub.
- `hnx::util`: `Result.hpp` (`std::expected` aliases), `Range.hpp`, `Endian.hpp`, `Bits.hpp`, `Hex.hpp`; `hnx::TaskScheduler` + `Task` + `Progress` + cancellation via `std::stop_token`.
- Tooling: `.clang-format`, `.clang-tidy`, `.editorconfig`, `.pre-commit-config.yaml`, `tools/check_spdx.py`, `tools/gen_traceability.py`.
- `.github/workflows/ci.yml` and `sanitizers.yml` running inside `archlinux:latest`; `AGENTS.md`, `CLAUDE.md`, `docs/` skeleton.

**Out of scope:**
- Any Qt GUI code beyond an empty `hnxui` static library (M1); `fuzz.yml` nightly campaign, `bench.yml` regression gate (M1 adds the first real benchmarks; the gate is wired in M10, see R10.8), `package.yml`/`release.yml` (M10).
- Real fuzz targets (parsers do not exist yet; each parser task from M1 onward adds its own target).

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M0-01` From a clean clone in `archlinux:latest` with only pacman packages installed and network disabled, `cmake --preset dev && cmake --build --preset dev && ctest --preset dev` exits 0. Verified by CI job `build-system-deps` in `ci.yml`.
2. `AC-M0-02` Configuring with `-DHNX_VENDOR_ALL=ON` fetches every dependency M0 needs (Catch2, RapidCheck, Google Benchmark) by pinned tag + SHA256 and builds green. Verified by CI job `build-vendored`.
3. `AC-M0-03` All eight presets configure and build with GCC 14 and Clang 18+; `ctest --preset asan`, `ubsan` and `tsan` pass for all M0 tests with zero sanitizer reports. Verified by `sanitizers.yml` matrix.
4. `AC-M0-04` `clang-format --dry-run -Werror` over `src/ tests/` and `run-clang-tidy -p build/dev` report zero diagnostics; `pre-commit run --all-files` passes. Verified by CI jobs `format` and `tidy`.
5. `AC-M0-05` `TaskScheduler` runs 100 000 tiny tasks across all cores with no lost task, cancels a running task within ≤ 10 ms of `request_stop()`, and is TSan-clean. Verified by `ctest -R TaskScheduler` (preset `tsan`).
6. `AC-M0-06` `hnxhex-fmt` and `hnxhex-bench` binaries have no `libQt6*` in `DT_NEEDED` (D2 core purity). Verified by CTest `LinkGraphNoQt` (`readelf -d` parse).
7. `AC-M0-07` `python3 tools/gen_traceability.py --plan plan.md --check` exits non-zero on a fixture where a requirement ID has no task and exits 0 on a complete fixture. Verified by `ctest -R GenTraceability`.
8. `AC-M0-08` `python3 tools/check_spdx.py` reports every tracked source/script file has a valid SPDX header matching the policy. Verified by CI job `spdx`.
9. `AC-M0-09` `hnxhex-bench --list` prints the registered benchmark names and `bench_smoke` emits valid Google Benchmark JSON; `fuzz_smoke` runs 10 s under the `fuzz` preset (Clang) without crashing. Verified by `ctest -R "BenchSmoke|FuzzSmoke"`.

**Tasks:**

#### M0.01 — Repo skeleton, licence and SPDX policy
- **Goal:** The repository has the spine-B directory layout, GPL-3.0-or-later `LICENSE`, REUSE-style licence metadata and a README, with every directory present in git.
- **Files:** `LICENSE`, `LICENSES/GPL-3.0-or-later.txt`, `LICENSES/CC0-1.0.txt`, `REUSE.toml`, `README.md`, `.gitignore`, `.editorconfig`, `.gitattributes`, `src/*/.gitkeep`, `formats/.gitkeep`, `detectors/.gitkeep`, `schemas/.gitkeep`, `tests/{unit,property,golden,fuzz,ui,bench,samples}/.gitkeep`, `tests/samples/PROVENANCE.md`, `packaging/.gitkeep`
- **Depends:** —
- **Reqs:** D7, D2
- **Checks:** `reuse lint` (if installed) or `python3 tools/check_spdx.py` (after M0.09); `git ls-files | grep -c gitkeep`; `test -s LICENSE && grep -q "GNU GENERAL PUBLIC LICENSE" LICENSE`
- **Done when:** the tree matches spine B (all listed directories exist); `REUSE.toml` assigns `CC0-1.0` to `formats/**`, `detectors/**`, `schemas/**`, `tests/samples/**` (with per-file overrides allowed for imported third-party definitions, D7) and `GPL-3.0-or-later` to everything else; README states build prerequisites and the licence; `PROVENANCE.md` has the table header (file, origin, licence, how generated).

#### M0.02 — Root CMake, presets, compiler flags, sanitizers
- **Goal:** One configure/build/test entry point per preset with strict warnings and sanitizer wiring, building empty core libraries.
- **Files:** `CMakeLists.txt`, `CMakePresets.json`, `cmake/HnxCompilerFlags.cmake`, `cmake/HnxSanitizers.cmake`, `src/core/CMakeLists.txt`, `src/format/CMakeLists.txt`, `src/analysis/CMakeLists.txt`, `src/disk/CMakeLists.txt`, `src/memory/CMakeLists.txt`, `src/ui/CMakeLists.txt`, `src/cli/CMakeLists.txt`
- **Depends:** M0.01
- **Reqs:** D4, D2
- **Checks:** `cmake --preset dev && cmake --build --preset dev`; for p in `dev release asan ubsan tsan coverage bench`: `cmake --preset $p`; `ctest --preset dev --no-tests=ignore`
- **Done when:** `cmake_minimum_required(VERSION 3.28)`, Ninja generator, `CMAKE_CXX_STANDARD 23` with extensions off, no C++ modules; warnings `-Wall -Wextra -Wpedantic -Wconversion -Wshadow -Wold-style-cast` as errors in `dev` and `ci` (not for FetchContent'd code); `asan` = AddressSanitizer only (plus `-fno-omit-frame-pointer`), `ubsan` = UBSan only with `-fno-sanitize-recover=all`, `tsan` = TSan only (mutually exclusive, enforced by `HnxSanitizers.cmake`); `coverage` uses `--coverage`; `release` uses `-O2 -DNDEBUG` + LTO; target aliases `hnx::core`, `hnx::format`, `hnx::analysis`, `hnx::disk`, `hnx::memory`, `hnx::ui` exist; `hnxcore` etc. do not link Qt (enforced by `HNX_CORE_NO_QT` assertion in CMake that fails configure if a core target's link closure contains `Qt6::*`).

#### M0.03 — `cmake/HnxDeps.cmake`: system-first dependencies with pinned fallback
- **Goal:** A single function resolves each dependency from the system (Arch package) first and from a pinned `FetchContent` source when `HNX_VENDOR_<LIB>=ON` or the system copy is missing/too old.
- **Files:** `cmake/HnxDeps.cmake`, `cmake/deps.lock.cmake`, `docs/architecture/dependencies.md`
- **Depends:** M0.02
- **Reqs:** D4
- **Checks:** `cmake --preset dev` (system); `cmake --preset dev -DHNX_VENDOR_ALL=ON -B build/vendored && cmake --build build/vendored --target hnx_deps_smoke`
- **Done when:** `hnx_dep(NAME <n> SYSTEM_PACKAGE <pkg> MIN_VERSION <v> GIT_URL <u> GIT_TAG <t> URL_HASH SHA256=<h>)` is implemented; M0 registers Catch2 (≥ 3.5; Arch `catch2`), RapidCheck (Arch AUR/none → vendored by default, tag + SHA256 pinned), Google Benchmark (Arch `benchmark`); `deps.lock.cmake` records tag + SHA256 for every vendored dependency and is the only place version pins live; later milestones add rows (Qt 6.8+, KDDockWidgets ≥ 2.5, yaml-cpp, nlohmann_json, json-schema-validator 2.4, Lua 5.4.9, zlib-ng/zlib, PCRE2, ICU, CLI11, OpenSSL, Capstone 5.0.x, libyara ≥ 4.5, …) without changing the function; a missing system package prints the exact `pacman -S` command and the `-DHNX_VENDOR_<LIB>=ON` hint; configure with network disabled never attempts a fetch unless a vendor flag is on.

#### M0.04 — `hnx::util`: Result, Range, Endian, Bits, Hex
- **Goal:** Header-only primitives used by every module, fully unit-tested.
- **Files:** `src/core/util/Result.hpp`, `src/core/util/Range.hpp`, `src/core/util/Endian.hpp`, `src/core/util/Bits.hpp`, `src/core/util/Hex.hpp`, `src/core/util/Types.hpp`, `tests/unit/util/UtilTests.cpp`
- **Depends:** M0.02
- **Reqs:** D2, D4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Util`
- **Done when:** `hnx::Result<T>` = `std::expected<T, hnx::Error>` with `Error{code, message, std::optional<u64> offset, std::string path}` (the offset/path members are what R8.10 error text uses later) and a `HNX_TRY` macro; `u8/u16/u32/u64/i8…i64` aliases; `hnx::Range{u64 off, u64 len}` with `end()`, `contains`, `overlaps`, `intersect`, `merge`, overflow-safe (saturating) arithmetic and a `RangeList` that keeps ranges sorted and coalesced; `Endian.hpp` has `load_le/be<T>`, `store_le/be<T>`, `bswap` via `std::byteswap`; `Bits.hpp` has `extract_bits(be/le)`, `popcount`, `ctz`, `rotl/rotr`, sign-extend; `Hex.hpp` has `to_hex(span, upper, sep)` and `from_hex(string_view)` tolerating spaces, `0x`, and `??` wildcard nibbles flagged separately; ≥ 40 Catch2 cases including boundary values (`UINT64_MAX`) pass under ASan+UBSan.

#### M0.05 — Test harness: Catch2, RapidCheck, Qt Test stub, CTest labels
- **Goal:** `ctest --preset <p>` discovers unit and property tests automatically, with labels for CI filtering.
- **Files:** `tests/CMakeLists.txt`, `tests/unit/CMakeLists.txt`, `tests/property/CMakeLists.txt`, `tests/property/support/RapidCheckCatch.hpp`, `tests/unit/smoke/SmokeTests.cpp`, `tests/property/smoke/SmokeProperty.cpp`, `tests/ui/CMakeLists.txt`, `cmake/HnxTests.cmake`
- **Depends:** M0.02, M0.03
- **Reqs:** D4, D2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -L unit && ctest --preset dev -L property`; `ctest --preset dev -N | grep -c Test`
- **Done when:** `hnx_add_unit_test(<name> SOURCES… LIBS…)` and `hnx_add_property_test(...)` helpers register tests with `catch_discover_tests` and labels `unit`/`property`/`ui`/`golden`/`fuzz`; RapidCheck's Catch2 integration is compiled and a smoke property (`reverse(reverse(v)) == v`) passes with 1000 cases and a printed seed; default RapidCheck config (`RC_PARAMS="max_success=500"`) is set per preset (`release`: 500, `asan`: 200); `tests/ui/` exists with a Qt Test `CMakeLists.txt` that is skipped when Qt is absent.

#### M0.06 — `TaskScheduler`, `Task`, `Progress`, cancellation
- **Goal:** One work-stealing `std::jthread` pool that every background job (search, hash, scan, save) uses, with stop tokens and UI-pollable progress.
- **Files:** `src/core/task/TaskScheduler.hpp`, `src/core/task/TaskScheduler.cpp`, `src/core/task/Task.hpp`, `src/core/task/Task.cpp`, `src/core/task/Progress.hpp`, `src/core/task/Cancellation.hpp`, `tests/unit/task/TaskSchedulerTests.cpp`
- **Depends:** M0.04, M0.05
- **Reqs:** R10.6, D2
- **Checks:** `cmake --build --preset tsan && ctest --preset tsan -R TaskScheduler`; `ctest --preset dev -R TaskScheduler`
- **Done when:** `TaskScheduler(size_t threads = hardware_concurrency-1, min 2)` with per-worker deques and work stealing; `submit(fn, Priority{Interactive, Background})` returns `TaskHandle` (`request_stop()`, `wait()`, `progress()`, `state()`); `Progress{atomic<u64> done, total; atomic<bool> indeterminate; atomic<const char*> phase}` is readable without locks and designed for 10 Hz UI polling; `parallel_for_chunks(range, chunk, fn)` splits with cooperative cancellation; interactive tasks pre-empt background queue ordering; a throwing task is captured into `Result` rather than terminating; tests: 100 000 tasks no loss, cancel latency ≤ 10 ms, stealing balances a skewed workload (max/min worker time < 2×), clean shutdown with pending tasks, zero TSan reports.

#### M0.07 — Benchmark harness skeleton and `hnxhex-bench`
- **Goal:** Google Benchmark wiring and a headless `hnxhex-bench` CLI skeleton that later milestones extend with `open`, `scroll`, `startup`, `memory`.
- **Files:** `tests/bench/CMakeLists.txt`, `tests/bench/bench_smoke.cpp`, `tests/bench/BenchMain.cpp`, `src/cli/bench/main.cpp`, `src/cli/bench/BenchRegistry.hpp`, `src/cli/bench/BenchRegistry.cpp`, `src/cli/bench/Json.hpp`, `docs/architecture/benchmarks.md`
- **Depends:** M0.03, M0.04
- **Reqs:** R10.8, D2
- **Checks:** `cmake --build --preset bench && build/bench/tests/bench/bench_smoke --benchmark_format=json | python3 -m json.tool`; `build/bench/src/cli/hnxhex-bench --list`
- **Done when:** `hnxhex-bench <name> [--json out.json] [--runs N] [--budget-ms X]` dispatches to a registry; each benchmark returns `{name, unit, samples[], p50, p95, p99, budget, pass}`; exit code 1 when a budget is exceeded (the CI gate will use this, R10.8); `bench_smoke` is the only registered Google Benchmark; `bench` preset builds `-O2 -g -fno-omit-frame-pointer` with LTO off; `docs/architecture/benchmarks.md` lists the spine-H budget table verbatim as the contract.

#### M0.08 — Fuzz harness skeleton (libFuzzer)
- **Goal:** A reusable CMake function and corpus layout so each parser task can add a fuzz target in ≤ 10 lines.
- **Files:** `cmake/HnxFuzz.cmake`, `tests/fuzz/CMakeLists.txt`, `tests/fuzz/fuzz_smoke.cpp`, `tests/fuzz/corpus/smoke/seed0`, `tests/fuzz/README.md`
- **Depends:** M0.02, M0.05
- **Reqs:** D4, R10.8
- **Checks:** `cmake --preset fuzz && cmake --build --preset fuzz && ctest --preset fuzz -R FuzzSmoke`
- **Done when:** `hnx_add_fuzz_target(<name> SOURCES… LIBS… CORPUS <dir> DICT <file>)` builds with `-fsanitize=fuzzer,address,undefined` under Clang only (GCC configure prints a skip notice); a CTest wrapper runs each target for `HNX_FUZZ_SMOKE_SECONDS` (default 10) against the checked-in corpus plus `-max_len=1048576`; `tests/fuzz/README.md` documents crash triage (`-artifact_prefix`, minimization) and the AFL++ nightly plan (`fuzz.yml`, M10); smoke target passes.

#### M0.09 — Format/lint configuration, pre-commit, SPDX checker
- **Goal:** One formatting and static-analysis policy enforced locally and in CI.
- **Files:** `.clang-format`, `.clang-tidy`, `.pre-commit-config.yaml`, `tools/check_spdx.py`, `tests/unit/tools/test_check_spdx.py`, `docs/architecture/coding-standards.md`
- **Depends:** M0.01
- **Reqs:** D4, D7
- **Checks:** `clang-format --dry-run -Werror $(git ls-files '*.cpp' '*.hpp')`; `python3 tools/check_spdx.py`; `python3 -m unittest tests/unit/tools/test_check_spdx.py`
- **Done when:** `.clang-format` is `BasedOnStyle: LLVM` with 4-space indent, 100 columns, `PointerAlignment: Left`, sorted includes; `.clang-tidy` enables `bugprone-*`, `cert-*`, `clang-analyzer-*`, `cppcoreguidelines-*` (minus noisy ones listed with reasons), `modernize-*`, `performance-*`, `readability-*` subset, `WarningsAsErrors: '*'`; pre-commit hooks: clang-format, `check_spdx.py`, trailing-whitespace, end-of-file-fixer, `check-yaml`, `check-json`, and a commit-msg hook enforcing Conventional Commits and rejecting `Co-Authored-By:`/AI trailers (D17); `check_spdx.py` accepts `GPL-3.0-or-later` for code and `CC0-1.0` for `formats/**`, `detectors/**`, `schemas/**`, allows a per-file different SPDX id only if a matching `LICENSES/<id>.txt` exists, and fails otherwise; `coding-standards.md` documents naming, `Result` usage, no exceptions across module boundaries, no `using namespace` in headers.

#### M0.10 — CLI stubs and the no-Qt link-graph test
- **Goal:** `hnxhex-fmt` exists as a core-only binary (with `--version`) and a CTest proves D2: no Qt in the CLI binaries' dependency closure.
- **Files:** `src/cli/fmt/main.cpp`, `src/cli/fmt/CMakeLists.txt`, `src/cli/CMakeLists.txt`, `tests/unit/tools/LinkGraphNoQt.cmake`, `tests/unit/CMakeLists.txt`, `src/core/Version.hpp.in`
- **Depends:** M0.02, M0.04
- **Reqs:** D2, R10.8
- **Checks:** `cmake --build --preset dev && build/dev/src/cli/hnxhex-fmt --version && ctest --preset dev -R LinkGraphNoQt`
- **Done when:** `hnxhex-fmt --version` prints `hnxhex-fmt 0.0.0 (git <sha>)` using a generated `Version.hpp` (version from top-level `project(HNxHex VERSION …)`); the `LinkGraphNoQt` test runs `readelf -d` on `hnxhex-fmt` and `hnxhex-bench` and fails if any `NEEDED` entry matches `libQt6`; CMake option `HNX_BUILD_GUI` (default ON when Qt found) can disable `hnxui` so CLI-only builds work without Qt installed.

#### M0.11 — CI: `ci.yml` and `sanitizers.yml` in the Arch container
- **Goal:** Every push and PR builds, tests, formats and lints inside `archlinux:latest`; sanitizer jobs run on PRs to `master`.
- **Files:** `.github/workflows/ci.yml`, `.github/workflows/sanitizers.yml`, `packaging/ci/arch-deps.txt`, `packaging/ci/ci-setup.sh`
- **Depends:** M0.05, M0.06, M0.07, M0.08, M0.09, M0.10
- **Reqs:** D4, D2
- **Checks:** `actionlint .github/workflows/*.yml`; `act -j build-system-deps` (optional local); first PR run green
- **Done when:** jobs `format`, `spdx`, `tidy`, `build-system-deps` (matrix gcc-14, clang-18+, presets `dev` + `release`), `build-vendored`, `traceability` (added in M0.13) run in container `archlinux:latest` after `pacman -Syu --noconfirm --needed - < packaging/ci/arch-deps.txt` (base-devel cmake ninja gcc clang catch2 benchmark python reuse clang-tools-extra ccache …); `sanitizers.yml` runs presets `asan`, `ubsan`, `tsan` as a matrix; ccache keyed by compiler + preset; third-party actions are pinned by commit SHA; `master` branch protection requires jobs `format`, `spdx`, `tidy`, `build-system-deps`; job duration ≤ 15 min for the system build on a stock runner.

#### M0.12 — `AGENTS.md`, `CLAUDE.md`, docs skeleton
- **Goal:** Agents and humans get the repo rules, build commands and conventions in one place, with the docs tree ready for later milestones.
- **Files:** `AGENTS.md`, `CLAUDE.md`, `docs/README.md`, `docs/architecture/overview.md`, `docs/architecture/module-layout.md`, `docs/formats/.gitkeep`, `docs/user/.gitkeep`, `CONTRIBUTING.md`
- **Depends:** M0.01, M0.09
- **Reqs:** D7, D4
- **Checks:** `markdownlint AGENTS.md CLAUDE.md CONTRIBUTING.md` (optional); `grep -q "merge commits only" AGENTS.md`; `grep -q "no AI attribution" AGENTS.md`
- **Done when:** `AGENTS.md` contains: build/test commands per preset; module map with the rule "core libs never include Qt"; coding standards pointer; git rules (D17: `master` protected, branches `feat/<milestone>-<slug>`, merge commits only, Conventional Commits, no AI attribution trailers); task workflow ("implement exactly one `M<n>.<nn>` task from plan.md §10, run its **Checks**, list touched files"); a placeholder section "Format authoring" completed by task M3.24; `CLAUDE.md` is a thin file that imports `AGENTS.md` and adds Claude-specific notes (read plan §10 task first); `docs/architecture/overview.md` reproduces the module diagram and the D2 dependency rule.

#### M0.13 — `tools/gen_traceability.py`
- **Goal:** Mechanically build the requirement → task table from `plan.md` and fail CI if any requirement has no task.
- **Files:** `tools/gen_traceability.py`, `tests/unit/tools/test_gen_traceability.py`, `tests/unit/tools/fixtures/plan_ok.md`, `tests/unit/tools/fixtures/plan_missing.md`, `.github/workflows/ci.yml`
- **Depends:** M0.11
- **Reqs:** D4, D7
- **Checks:** `python3 -m unittest tests/unit/tools/test_gen_traceability.py`; `python3 tools/gen_traceability.py --plan plan.md --check`; `python3 tools/gen_traceability.py --plan plan.md --out docs/traceability.md`
- **Done when:** the script parses task blocks (`#### M<n>.<nn> — Title` followed by its bold-labelled Reqs bullet), expands the canonical requirement list (R1.1…R10.8, D1–D7, Q1 — kept in `tools/requirements.txt` copied from spine F) and prints a Markdown table `requirement → milestone/task IDs`; `--check` exits 1 listing requirements with no task, unknown IDs referenced by a task, and tasks without a `Reqs:` line; output is deterministic (sorted) so `docs/traceability.md` diffs are reviewable; `ci.yml` job `traceability` runs `--check` on every PR; fixtures cover ok / missing / unknown-ID cases.

### M1 — MVP viewer/editor (v0.1.0)

**Goal:** Ship a native-Wayland Qt 6 hex editor that opens any file instantly, scrolls without stutter, edits through a persistent piece tree with unlimited undo, saves safely, and already beats GHex and Bless (Q1) while matching HxD's core viewing/editing workflow: three-column hex view with ruler and modified-byte highlight, tabs, full menu skeleton, toolbar with row-width combobox (default 16), background Find, Go To expressions, and a docked Data Inspector. The release is gated by measured numbers (spine H) and a side-by-side comparison against GHex and Bless.

**Scope:**
- Sources and caches: `ByteSource` + `FileSource` (mmap windows, `MmapGuard` SIGBUS protection, `pread` fallback, sparse hole reporting) + `MemorySource`; `PageCache` (64 KiB pages, sharded LRU, 256 MiB cap, async fill).
- Edit model: `PieceTree` (persistent B+tree, fanout 32), `AddBuffer`, `UndoStack` with typing-run coalescing, `Snapshot`, `Document`, linear `Selection`, insert/overwrite typing, delete/backspace.
- `SaveEngine`: in-place patch (same size), atomic temp-file + rename, streaming write with progress and cancel, backup keep/overwrite choice.
- Text: UTF-8/16/32 decoders and generated single-byte codecs (ASCII, Latin-1, Windows-125x, ISO-8859-x, CP437/850, EBCDIC CP037/CP500, KOI8-R, Mac Roman) with per-byte `CellGlyph` lead/continuation/invalid records.
- UI: `MainWindow` with the **complete 8-menu tree** (items registered in `ActionRegistry`, disabled until implemented), toolbar with row-width combobox and the default-visible extras, tab bar (reorder, middle-click close, modified/read-only markers, path tooltip), `HexView` + `ViewLayout` + `RasterRenderer` (offset/hex/text columns, ruler, grouping 1/2/4/8, display bases hex/dec/oct/bin, case, offset base/digits/`0x`), synced selection, distinct active caret, modified-byte highlight with age fading, `MinimapScrollBar` (basic uint64 scrollbar; layers in M2), status bar core fields, Data Inspector dock via KDDockWidgets ≥ 2.5.
- Search/navigation: Find (hex, text in any M1 codec incl. case-insensitive Unicode-aware, integer/float in LE/BE) via SIMD `LiteralSearcher` + `SearchJob` (multithreaded, background, cancel, live highlight, next/prev); Go To with HXE arithmetic and relative `+/-`.
- Clipboard: cut/copy/paste as raw, hex string and C array; Wayland basics verified (fractional scale, SSD/CSD, clipboard, portal file dialog, IME in dialog fields).
- First-run polish: sensible defaults, recent files, drag a file onto the window to open it, command-line file arguments; MVP benchmarks and a recorded comparison against GHex and Bless.

**Out of scope:**
- Block/multi selection, byte operations, other copy-as/export formats, wildcard/regex search, replace, Search Results panel, bookmarks, project sidecar, Edit History panel, ICU multi-byte codecs, `RhiRenderer`, minimap layers, tab detach, single-instance → M2.
- Structure panel, format colouring, Go To field paths → M3. Hashes, strings, entropy, disassembly, classifier → M4. Disk/memory modes → M5/M6.
- 144 Hz on 4K@200 % (needs `RhiRenderer`, M2). M1 targets ≥ 60 Hz at 1440p with `RasterRenderer` (R10.3 first step). Full compositor matrix and theming → M9.

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M1-01` Open a 100 GiB sparse file and paint the first page in ≤ 100 ms p95 (also for 1 MiB, 1 GiB, 100 GiB sources). Verified by `hnxhex-bench open --size 100GiB --runs 20`.
2. `AC-M1-02` Cold start to first presented frame ≤ 300 ms p95 (warm disk cache), ≤ 600 ms cold cache, on the CI reference runner profile. Verified by `hnxhex-bench startup --runs 20`.
3. `AC-M1-03` Scrolling over 10 000 rows (wheel + PageDown scripted) at 2560×1440 @ 1.5 scale with `RasterRenderer`: p99 frame time ≤ 16.6 ms (60 Hz). Verified by `hnxhex-bench scroll --renderer raster`.
4. `AC-M1-04` `PieceTree` insert/delete in a 100 GiB document ≤ 50 µs p99; undo/redo ≤ 1 ms. Verified by `bench_edit` (Google Benchmark) and `ctest -R PieceTreeProperty` (≥ 10 000 random op sequences equal a `std::vector<uint8_t>` reference model, including after undo/redo).
5. `AC-M1-05` Memory: after opening a 100 GiB sparse file and scrolling 10 000 rows, RSS ≤ 150 MiB + PageCache; PageCache never exceeds its configured cap (default 256 MiB, 32 MiB–4 GiB). Verified by `hnxhex-bench memory`.
6. `AC-M1-06` Literal search ≥ 1.0 GB/s single pattern on page-cached data (AVX2 build), scalar fallback correct on all inputs. Verified by `bench_search` and `ctest -R LiteralSearcher` (SIMD vs scalar equivalence property test).
7. `AC-M1-07` Background tasks never block the UI: during a Find over a 10 GiB file and a 4 GiB save, no UI-thread frame gap > 33 ms; Cancel takes effect ≤ 250 ms. Verified by `ctest -R UiResponsiveness` (Qt Test, offscreen + weston).
8. `AC-M1-08` Save correctness: in-place save of a same-size edit changes only touched bytes (checked via `strace`-free write-ledger test on `FileSource`); atomic save preserves mode, owner (when permitted) and xattrs; a cancelled streaming save leaves the original byte-identical and no temp file. Verified by `ctest -R SaveEngine`.
9. `AC-M1-09` A SIGBUS (file truncated externally while mapped) is converted into an unreadable-range result without crashing; the UI shows `··` placeholders and a non-modal warning. Verified by `ctest -R MmapGuard` and `ctest -R TruncateWhileOpen`.
10. `AC-M1-10` Menu completeness: all 8 menus (File, Edit, Search, View, Analysis, Tools, Window, Help) and every item of the plan §5 menu tree exist as registered actions; unimplemented ones are disabled with an `(M<n>)` tooltip. Verified by `ctest -R MenuTreeComplete` (compares `ActionRegistry` to `tests/ui/menu_tree.json`).
11. `AC-M1-11` Round-trip fidelity: typing hex nibbles and text, insert/overwrite toggling, delete, backspace, undo/redo ×1000, save and re-open yields the expected bytes (scripted `QTest` session plus property test). Verified by `ctest -R HexViewEditing`.
12. `AC-M1-12` Data Inspector shows every type in R5.1 at the cursor (ints 8–64 s/u LE/BE, f16/bf16/f32/f64, LEB128/ULEB128, varint, binary, octal, char, UTF-8/16 codepoints, GUID both orders, `time_t` 32/64, DOS date/time, FILETIME, HFS+/Mac time, IPv4/IPv6, RGB(A), fixed-point); editing a field writes bytes through `EditOp`; the LE/BE toggle applies to all. Verified by `ctest -R InspectorDecoders` (≥ 200 golden vectors) and `ctest -R InspectorPanel`.
13. `AC-M1-13` Wayland checks pass in `weston --backend=headless` (and `sway` with `WLR_BACKENDS=headless` secondary): `xdg_toplevel` created (no XWayland: `QT_QPA_PLATFORM=wayland` with `DISPLAY` unset), fractional scale 1.25/1.5/1.75 yields physical-pixel-aligned glyph cache keys, clipboard round trip of 10 MiB, portal file dialog invoked via `org.freedesktop.portal.FileChooser`, dock float/re-dock works without global coordinates. Verified by `ctest -R WaylandSmoke`.
14. `AC-M1-14` Q1 comparison: on the same 1 MiB / 1 GiB / 10 GiB / 100 GiB files, HNxHex open-to-first-page time and RSS are ≤ 50 % of GHex 4.x and Bless 0.6.x (or those tools cannot open the file); a checklist in `docs/user/mvp-comparison.md` shows HNxHex ≥ GHex and Bless on every row and ≥ HxD parity on the "core viewing/editing" rows (data inspector, row width, tabs, find, go to, modified highlight, undo). Verified by `tools/compare_editors.py` output committed in the doc plus reviewer sign-off.
15. `AC-M1-15` First-run: launching with no settings file shows a usable empty window with defaults (row width 16, hex offsets, group size 1, Windows-1252 text, inspector docked right, status bar visible); dropping a file onto the window opens it in a new tab; File → Open Recent lists the last 10 files. Verified by `ctest -R FirstRun`.

**Tasks:**

#### M1.01 — `ByteSource` interface and `MemorySource`
- **Goal:** Define the source abstraction (`size`, `read`, `write`, `caps`, `regions`, `identity`, `generation`) and its in-memory implementation.
- **Files:** `src/core/source/ByteSource.hpp`, `src/core/source/MemorySource.hpp`, `src/core/source/MemorySource.cpp`, `src/core/source/Regions.hpp`, `tests/unit/source/ByteSourceTests.cpp`, `src/core/CMakeLists.txt`
- **Depends:** M0.04
- **Reqs:** R3.1, R3.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ByteSource|MemorySource"`
- **Done when:** `ReadResult{size_t bytes; RangeList unreadable}`, `SourceCaps{readable, writable, resizable, logicalSector, physicalSector, ioAlignment, supportsMmap, isDevice}`, `RegionList` of `Mapped|Hole|Unreadable|Unknown`, and `TargetIdentity` (kind, canonical path or device id, size, mtime/ino/dev) match spine C; `MemorySource` supports read/write/resize and bumps `generation()` on every mutation; reads past EOF return short counts, never throw; tests include zero-length reads, reads straddling EOF, and concurrent readers under TSan.

#### M1.02 — `MmapGuard`: SIGBUS-safe mapped reads
- **Goal:** Reads from a memory-mapped file survive truncation and I/O errors by turning SIGBUS into an `Unreadable` result.
- **Files:** `src/core/source/MmapGuard.hpp`, `src/core/source/MmapGuard.cpp`, `tests/unit/source/MmapGuardTests.cpp`
- **Depends:** M0.04
- **Reqs:** R3.1, R3.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R MmapGuard`; `ctest --preset asan -R MmapGuard`
- **Done when:** a process-wide `SIGBUS` `sigaction` (SA_SIGINFO, `sigaltstack` per reader thread) plus a thread-local guard region lets `MmapGuard::copy(dst, mapped_src, n)` return `false` with the faulting page recorded instead of crashing (implementation: `sigsetjmp`/`siglongjmp` or a trampoline-fixup of `si_addr` to a zero page remap — choice documented in the header, async-signal-safe only); a test truncates a mapped file from another thread mid-read and asserts the read reports the correct unreadable range; no leaks under ASan; non-guarded SIGBUS (outside a guard) re-raises with the default handler.

#### M1.03 — `FileSource`: mmap windows, `pread` fallback, sparse holes
- **Goal:** Regular-file `ByteSource` that opens any size in O(1), reads via bounded mmap windows with `MmapGuard`, and reports holes.
- **Files:** `src/core/source/FileSource.hpp`, `src/core/source/FileSource.cpp`, `tests/unit/source/FileSourceTests.cpp`, `tests/unit/source/SparseFileTests.cpp`, `src/core/source/Regions.cpp`
- **Depends:** M1.01, M1.02
- **Reqs:** R3.1, R3.6, R10.2, R10.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "FileSource|SparseFile"`; `ctest --preset asan -R FileSource`
- **Done when:** `FileSource::open(path, readOnly)` does `open`+`fstat` only (no read); mmap windows are 16 MiB aligned, at most 32 live (≤ 512 MiB address space, 0 RSS until touched), released via `madvise(MADV_DONTNEED)` LRU; files on filesystems where `mmap` is unsupported (FUSE/`/proc`) fall back to `pread`; `regions()` uses `lseek(SEEK_HOLE/SEEK_DATA)` to return `Hole`s; `identity()` = `{dev, ino, size, mtime_ns}` and `generation()` changes when `fstat` shows a change on refresh; read-write open supports `write`/`resize` for the in-place save path; a test creates a 100 GiB sparse file with `ftruncate` and opens + reads page 0 in ≤ 10 ms.

#### M1.04 — `PageCache` and `CacheBudget`
- **Goal:** A sharded 64 KiB-page LRU cache with a global byte cap and asynchronous fills so the UI never blocks on a miss.
- **Files:** `src/core/cache/PageCache.hpp`, `src/core/cache/PageCache.cpp`, `src/core/cache/CacheBudget.hpp`, `src/core/cache/CacheBudget.cpp`, `tests/unit/cache/PageCacheTests.cpp`
- **Depends:** M1.01, M0.06
- **Reqs:** R3.6, R10.2, R10.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R PageCache`; `ctest --preset tsan -R PageCache`
- **Done when:** `PageCache::get(source, pageIndex)` returns `Hit{ptr}` or `Miss{future}` and schedules a read on `TaskScheduler` (`Interactive` priority for visible pages, `Background` for read-ahead of ±8 pages in scroll direction); `get_blocking(page, 50ms)` is available for the first page only; 16 shards, strict global cap (default 256 MiB, configurable 32 MiB–4 GiB via `CacheBudget`) enforced by eviction before insertion; pages that overlap an `Unreadable` range are cached as such; invalidation by `source.generation()`; tests: hit ratio on sequential scan, cap never exceeded under 8 concurrent readers, invalidation on generation bump, zero TSan reports.

#### M1.05 — `AddBuffer` and the property-test reference model
- **Goal:** Append-only add buffer for inserted bytes and a `std::vector`-based reference model + RapidCheck generators used to validate every edit structure.
- **Files:** `src/core/edit/AddBuffer.hpp`, `src/core/edit/AddBuffer.cpp`, `tests/unit/edit/AddBufferTests.cpp`, `tests/property/support/ReferenceModel.hpp`, `tests/property/support/EditGenerators.hpp`
- **Depends:** M0.04, M0.05
- **Reqs:** R3.2, R3.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "AddBuffer"`
- **Done when:** `AddBuffer::append(span) -> AddRef{chunk, off, len}` allocates in 1 MiB chunks, never moves or frees existing bytes (stable pointers), and a single append > 64 MiB spills to a `memfd_create` mapping (threshold configurable via `CacheBudget`); `read(AddRef)` is lock-free for readers; `ReferenceModel` implements `insert/erase/overwrite/read/size` on `std::vector<uint8_t>`; `EditGenerators.hpp` provides `rc::Gen<EditScript>` mixing inserts, deletes, overwrites, undo, redo with biased boundary offsets (0, size, size−1).

#### M1.06 — `PieceTree`: persistent B+tree piece table
- **Goal:** Persistent (path-copying) B+tree of `Piece{src: Original|Add, off, len, editSeq}` with O(log n) insert/erase/slice and cheap root snapshots.
- **Files:** `src/core/edit/PieceTree.hpp`, `src/core/edit/PieceTree.cpp`, `tests/unit/edit/PieceTreeTests.cpp`, `tests/property/edit/PieceTreeProperty.cpp`
- **Depends:** M1.05
- **Reqs:** R3.2, R10.5
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R PieceTree`; `ctest --preset dev -R PieceTreeProperty`; `ctest --preset asan -R PieceTreeProperty`
- **Done when:** fanout 32 with subtree `totalLen` aggregates; `insert(pos, AddRef, editSeq)`, `erase(Range)`, `overwrite(...)`, `locate(pos)`, `forEachPiece(Range, fn)`, `pieceCount()`; nodes are immutable and reference-counted (`std::shared_ptr` or intrusive count) so an old root stays valid after later edits; adjacent pieces from the same source with contiguous offsets are coalesced; a tree built over a 100 GiB `Original` piece inserts/deletes with ≤ 50 µs p99 (checked in M1.41 bench) and memory grows O(edits); the property test runs ≥ 10 000 random scripts against `ReferenceModel` comparing full content and `size()` after every step and under every retained historical root.

#### M1.07 — `EditOp`, `UndoStack`, `Snapshot`
- **Goal:** Undoable edit operations with typing-run coalescing and immutable snapshots for background readers.
- **Files:** `src/core/edit/EditOp.hpp`, `src/core/edit/EditOp.cpp`, `src/core/edit/UndoStack.hpp`, `src/core/edit/UndoStack.cpp`, `src/core/edit/Snapshot.hpp`, `src/core/edit/Snapshot.cpp`, `tests/unit/edit/UndoStackTests.cpp`, `tests/property/edit/UndoProperty.cpp`
- **Depends:** M1.06, M1.01
- **Reqs:** R3.3, R10.5, R3.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "UndoStack|UndoProperty|Snapshot"`
- **Done when:** `EditOp` kinds `Insert`, `Erase`, `Overwrite`, `Composite`; `UndoStack` stores one `PieceTree` root per state (undo/redo = pointer swap, ≤ 1 ms for any history depth), supports `beginGroup/endGroup`, save-point marking (`markSaved()`, `isDirty()`), and coalescing of consecutive typing ops at adjacent cursor positions within ≤ 1 s idle (clock injected for tests); `Snapshot` = {root, `ByteSource` ref, `AddBuffer` ref, generation} with `read(off, span)` resolving pieces to source or add-buffer bytes and `modifiedRanges(Range)` (pieces with `editSeq != 0`) used for highlight; a property test interleaves edits, undo and redo and compares with the reference model; memory accounting API reports total bytes retained by history (used by the M2 history warning at 1 GiB).

#### M1.08 — `Document`, `DocumentId`, `Cursor`, linear `Selection`
- **Goal:** The object that owns a source, edit state, cursor and selection, and offers cached reads to the UI.
- **Files:** `src/core/doc/Document.hpp`, `src/core/doc/Document.cpp`, `src/core/doc/DocumentId.hpp`, `src/core/doc/Selection.hpp`, `src/core/doc/Cursor.hpp`, `tests/unit/doc/DocumentTests.cpp`
- **Depends:** M1.03, M1.04, M1.07
- **Reqs:** R3.2, R3.6, R3.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Document`
- **Done when:** `Document::open(path|MemorySource)` is non-blocking beyond `fstat`; `Document::read(off, span, ReadMode::{Cached, Blocking50ms})` goes snapshot → piece → `PageCache` and returns `ReadResult` with placeholders for pending pages; `Document` exposes `insert`, `overwrite`, `erase`, `undo`, `redo`, `snapshot()`, `size()`, `isModified()`, `isReadOnly()`, `cursor()`, `selection()` (single linear `Selection{anchor, caret}` normalised to `Range`); a `DocumentChanged{Range, kind}` signal-like callback list for UI (no Qt types); 100 GiB sparse open + `read(0, 4096)` ≤ 10 ms; tests cover read-only enforcement, modified flag after undo to save point, selection clamping after edits.

#### M1.09 — `SaveEngine` I: in-place patching and backups
- **Goal:** Save same-size edits by patching only changed ranges in place, with optional backup, and choose the strategy automatically.
- **Files:** `src/core/save/SaveEngine.hpp`, `src/core/save/SaveEngine.cpp`, `src/core/save/Backup.hpp`, `src/core/save/Backup.cpp`, `tests/unit/save/SaveEngineInPlaceTests.cpp`
- **Depends:** M1.08
- **Reqs:** R3.4, R3.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "SaveEngine|Backup"`
- **Done when:** `SaveEngine::plan(Document&) -> SavePlan{InPlace|Atomic|Streaming, bytesToWrite}` picks in-place when `snapshot.size() == source.size()` and the source is writable (mandatory for devices later); in-place walks pieces and writes only `Add`-sourced or relocated ranges using `pwrite`, then `fdatasync`; `Backup` implements `Keep(suffix ".bak" or ".~N~")`, `Overwrite`, `None` with a reflink copy (`FICLONE`) when supported else a streamed copy before first in-place write; after save the document rebases onto the new source (pieces collapse to `Original`, `markSaved()`); tests use a write-ledger `ByteSource` decorator to assert untouched ranges are never written.

#### M1.10 — `SaveEngine` II: atomic and streaming save with progress/cancel
- **Goal:** Size-changing saves go through a temp file + rename (or streaming for huge files) with progress, cancellation and metadata preservation.
- **Files:** `src/core/save/SaveEngine.cpp`, `src/core/save/AtomicWriter.hpp`, `src/core/save/AtomicWriter.cpp`, `tests/unit/save/SaveEngineAtomicTests.cpp`, `tests/unit/save/SaveCancelTests.cpp`
- **Depends:** M1.09, M0.06
- **Reqs:** R3.4, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "SaveEngine|SaveCancel"`; `ctest --preset asan -R SaveEngine`
- **Done when:** temp file is created in the target directory (same filesystem) via `O_TMPFILE`+`linkat` or `mkstemp`, mode/owner/ACL/xattrs copied (`fchmod`, `fchown` best-effort, `flistxattr`), data streamed with 4 MiB buffers using `copy_file_range` for `Original` pieces and `write` for `Add` pieces, `fsync` then `rename`, then parent-directory `fsync`; progress published through `Progress` (bytes written/total); `stop_token` checked every buffer, on cancel the temp file is unlinked and the original untouched; `ENOSPC`/`EIO` leave the original intact and return a `Result` error naming the offset; symlink targets are resolved and written (symlink preserved); hard-linked files choose in-place or warn per option; Windows-style read-only attribute not applicable.

#### M1.11 — Text codecs I: `Codec` interface, UTF-8/16/32, `CellGlyph`
- **Goal:** Decode bytes into per-byte `CellGlyph` records (lead / continuation / invalid) so multi-byte characters render correctly across row boundaries.
- **Files:** `src/core/text/Codec.hpp`, `src/core/text/Utf.hpp`, `src/core/text/Utf.cpp`, `src/core/text/CellGlyph.hpp`, `tests/unit/text/UtfTests.cpp`, `tests/property/text/UtfProperty.cpp`
- **Depends:** M0.04
- **Reqs:** R2.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Utf"`
- **Done when:** `Codec::decode(span bytes, u64 startOffset, CellGlyph* out, ctx)` fills one `CellGlyph{char32 cp, uint8 kind: Lead|Continuation|Invalid|Placeholder, uint8 span}` per input byte; stateful codecs expose `resync(offsetHint)` (UTF-8: back up ≤ 3 bytes; UTF-16: even-alignment option; UTF-32: 4-byte alignment) so a row starting mid-character decodes correctly given 4 bytes of left context; UTF-8 rejects overlongs, surrogates and > U+10FFFF as `Invalid`; UTF-16 LE/BE handle surrogate pairs and lone surrogates; property tests: decode(encode(s)) round-trips random valid strings, random bytes never crash and cover every input byte with exactly one `CellGlyph`; fuzz target `fuzz_utf_decode` added to `tests/fuzz/`.

#### M1.12 — Text codecs II: generated single-byte tables and `CodecRegistry`
- **Goal:** Table-driven single-byte codecs generated at build time from Unicode/WHATWG mapping files, plus the registry used by the view, search and inspector.
- **Files:** `tools/gen_codepages.py`, `src/core/text/SingleByteCodecs.hpp`, `src/core/text/SingleByteCodecs.cpp`, `src/core/text/CodecRegistry.hpp`, `src/core/text/CodecRegistry.cpp`, `src/core/text/data/mappings/README.md`, `tests/unit/text/SingleByteTests.cpp`
- **Depends:** M1.11
- **Reqs:** R2.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "SingleByte|CodecRegistry"`; `python3 tools/gen_codepages.py --check`
- **Done when:** `gen_codepages.py` consumes pinned mapping files (WHATWG Encoding `index-*.txt` and unicode.org `MAPPINGS`, SHA256 recorded in `data/mappings/README.md`) and emits `constexpr char32_t table[256]` arrays for: ASCII, ISO-8859-1…16 (no -12), Windows-1250…1258, CP437, CP850, CP866, KOI8-R/U, Mac Roman, EBCDIC CP037 and CP500; the build fails when the checked-in generated source differs from the generator output (`--check`); `CodecRegistry` lists codecs by id/label/aliases and returns `Codec` instances (encode + decode); the placeholder glyph for undefined/control bytes is configurable (default `·`); tests assert every table entry against the source mapping and encode(decode(b)) = b for defined bytes.

#### M1.13 — HXE core (arithmetic) and `GotoResolver`
- **Goal:** Lexer, parser, AST and evaluator for the HXE subset Go To needs (integers, hex/dec/oct/bin literals, `+ - * / % << >> & | ^ ~`, parentheses, relative `+N`/`-N`) and offset resolution.
- **Files:** `src/core/expr/Lexer.hpp`, `src/core/expr/Lexer.cpp`, `src/core/expr/Parser.hpp`, `src/core/expr/Parser.cpp`, `src/core/expr/Ast.hpp`, `src/core/expr/Evaluator.hpp`, `src/core/expr/Evaluator.cpp`, `src/core/expr/GotoResolver.hpp`, `src/core/expr/GotoResolver.cpp`, `tests/unit/expr/ExprTests.cpp`, `tests/fuzz/fuzz_hxe_parse.cpp`
- **Depends:** M0.04, M0.08
- **Reqs:** R4.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Expr|GotoResolver"`; `ctest --preset fuzz -R FuzzHxeParse`
- **Done when:** grammar is Pratt/precedence-climbing with C precedence, 64-bit unsigned/signed semantics (overflow and division by zero return `Error` with column), identifiers resolved through an injected `SymbolResolver` interface (M2 bookmarks, M3 field paths plug in here); `GotoResolver::resolve("0x1F00 + 4*0x200", ctx{cursor, selStart, fileSize}) -> Result<u64>` plus relative forms `+0x40`, `-16`, `$` (cursor), `$$`(selection start), `$end` (file size), result clamped/validated against `[0, size]`; parse errors report the character column; the fuzz target exercises lexer+parser+evaluator with a 1 s per-input cap; ≥ 80 unit cases.

#### M1.14 — `LiteralSearcher`: SIMD literal search
- **Goal:** Fast single-pattern literal byte search with AVX2/SSE2/NEON and scalar paths and runtime dispatch.
- **Files:** `src/core/search/LiteralSearcher.hpp`, `src/core/search/LiteralSearcher.cpp`, `src/core/search/LiteralSearcher_avx2.cpp`, `src/core/search/LiteralSearcher_sse2.cpp`, `src/core/search/LiteralSearcher_neon.cpp`, `src/core/search/Dispatch.hpp`, `tests/unit/search/LiteralSearcherTests.cpp`, `tests/property/search/LiteralSearchProperty.cpp`, `tests/bench/bench_search.cpp`
- **Depends:** M0.04, M0.07
- **Reqs:** R4.2, R4.3, R10.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R LiteralSearcher`; `cmake --build --preset bench && build/bench/tests/bench/bench_search --benchmark_filter=Literal`
- **Done when:** the algorithm is the packed-pair rare-byte prefilter (choose two rarest bytes by a static byte-frequency table, compare 32/16 lanes at once, verify candidates with `memcmp`), with a `memchr`-class single-byte path and a short-needle (≤ 2) path; each ISA lives in its own translation unit compiled with its own `-m` flags and selected at startup via `__builtin_cpu_supports`/`getauxval`; `searchAll(span, needle, fn)` and `searchFirst/Last`; property test compares all ISA paths against `std::search` on random data incl. needles at chunk edges and overlapping matches; `bench_search` reports ≥ 1.0 GB/s single-pattern on an AVX2 host for 16-byte random needles in 1 GiB random data.

#### M1.15 — Value and text search compilation
- **Goal:** Turn user queries (hex bytes, text in a codec, integers/floats in LE/BE) into search programs the engine can run.
- **Files:** `src/core/search/ValueSearch.hpp`, `src/core/search/ValueSearch.cpp`, `src/core/search/QueryCompiler.hpp`, `src/core/search/QueryCompiler.cpp`, `tests/unit/search/ValueSearchTests.cpp`
- **Depends:** M1.14, M1.11, M1.12
- **Reqs:** R4.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ValueSearch|QueryCompiler"`
- **Done when:** `QueryCompiler` accepts `HexQuery("4D 5A 90")`, `TextQuery(text, codecId, caseInsensitive, wholeWord=false)`, `IntQuery(value, width 1/2/4/8, signed, endian: LE|BE|Both)`, `FloatQuery(value, f32|f64, endian, tolerance)` and returns `CompiledQuery{ std::vector<Alternative>, maxMatchLen }` where multiple alternatives (e.g. LE and BE) are searched in one pass; case-insensitive Unicode-aware text expands through ICU `u_foldCase` plus per-codec re-encoding of the case variants (bounded to ≤ 64 alternatives, otherwise falls back to a verifier callback over decoded text) — `libicuuc` is added to `cmake/deps.lock.cmake`; UTF-16/32 text queries emit both byte orders on request; invalid input yields a `Result` error with a human message; tests cover `é`/`É`, `ß`, Turkish dotless-i behaviour (documented as non-locale-aware), float NaN rejection.

#### M1.16 — `SearchJob`: background multithreaded search
- **Goal:** Run a `CompiledQuery` over a `Snapshot` in parallel chunks with live results, progress, cancel and overlap handling.
- **Files:** `src/core/search/SearchJob.hpp`, `src/core/search/SearchJob.cpp`, `src/core/search/HitSink.hpp`, `tests/unit/search/SearchJobTests.cpp`, `tests/property/search/SearchJobProperty.cpp`
- **Depends:** M1.15, M1.08, M0.06
- **Reqs:** R4.3, R10.6, R10.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R SearchJob`; `ctest --preset tsan -R SearchJob`
- **Done when:** the job splits the document into 4 MiB chunks with `maxMatchLen−1` overlap, dedups boundary matches, runs on `TaskScheduler` (Background priority), emits hits in file order batches (≥ 1 batch per 50 ms or 4096 hits) to a `HitSink`, supports `FromCursor|FromStart|Selection|Backward`, wrap-around, `stop_token` cancel within 250 ms, `Progress` in bytes; stores ≤ 1 M hits then counts only; reads go through `Snapshot` so concurrent edits cannot corrupt results (results carry the snapshot generation; UI marks stale); property test: for random documents and queries the hit set equals the reference-model brute-force; multithreaded run on 8 cores ≥ 3 GB/s on page-cached data is recorded (not yet gating) by `bench_search --benchmark_filter=Job`.

#### M1.17 — Data Inspector decoders I: integers, floats, text, varints
- **Goal:** `TypeDecoder` interface and the numeric/text decoders with edit (encode) support.
- **Files:** `src/core/inspector/TypeDecoder.hpp`, `src/core/inspector/Decoders.hpp`, `src/core/inspector/DecodersNumeric.cpp`, `src/core/inspector/DecodersText.cpp`, `tests/unit/inspector/NumericDecoderTests.cpp`
- **Depends:** M0.04, M1.11
- **Reqs:** R5.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R NumericDecoder`
- **Done when:** `TypeDecoder{id, label, minBytes, decode(span, Endian) -> Result<std::string display>, encode(string, Endian) -> Result<bytes>}`; decoders: int8/16/32/64 signed+unsigned, float16 (IEEE 754 binary16), bfloat16, float32, float64 (shortest round-trip via `std::to_chars`), binary (8 bits), octal, char in the current codec, UTF-8 codepoint, UTF-16 codepoint (surrogate pairs), LEB128/ULEB128 (shows consumed length), protobuf varint and zigzag varint; short buffers return a typed `NotEnoughBytes`; ≥ 120 golden vectors (edge: NaN payloads, subnormals, `INT64_MIN`, 10-byte LEB).

#### M1.18 — Data Inspector decoders II: GUID, times, IP, colour, fixed-point
- **Goal:** The structured/time decoders with encoding support.
- **Files:** `src/core/inspector/DecodersStructured.cpp`, `src/core/inspector/DecodersTime.cpp`, `src/core/inspector/Decoders.cpp`, `tests/unit/inspector/StructuredDecoderTests.cpp`
- **Depends:** M1.17
- **Reqs:** R5.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "StructuredDecoder|InspectorDecoders"`
- **Done when:** GUID/UUID in both byte orders (RFC 4122 big-endian and Microsoft mixed-endian) with version/variant shown; `time_t` 32/64 (signed, UTC + local), DOS date/time (2-s resolution, LE 4 bytes), Windows FILETIME (100 ns since 1601), HFS+/Mac (seconds since 1904), IPv4 and IPv6 (RFC 5952 compression); RGB(A) 24/32-bit with ARGB/RGBA/BGRA toggle returning a swatch colour value; fixed-point Q-formats `Q8.8`, `Q16.16`, `Q1.15`, `Q1.31` (and user-defined `Qm.n` through settings); out-of-range timestamps display `invalid` instead of throwing; a registry `Decoders::all()` returns the exact R5.1 list in display order; encode(decode(x)) round-trips for all decoders in golden tests.

#### M1.19 — `hnxui` library skeleton and settings store
- **Goal:** Qt discovery, the `hnxui` library, Qt-resource/ICON setup and a typed settings layer (`hnxhex.conf`).
- **Files:** `src/ui/CMakeLists.txt`, `src/ui/app/Settings.hpp`, `src/ui/app/Settings.cpp`, `src/ui/app/SettingsKeys.hpp`, `src/ui/theme/ThemeManager.hpp`, `src/ui/theme/ThemeManager.cpp`, `src/ui/theme/themes/default.json`, `tests/ui/SettingsTests.cpp`, `cmake/HnxQt.cmake`
- **Depends:** M0.03, M0.05
- **Reqs:** D1, D5
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Settings`
- **Done when:** Qt ≥ 6.8 (`Widgets`, `DBus`, `Test`; `ShaderTools` and `GuiPrivate` optional until M2) is resolved by `HnxDeps.cmake`; `Settings` wraps `QSettings(IniFormat)` at `$XDG_CONFIG_HOME/hnxhex/hnxhex.conf` with typed getters/setters, defaults centralised in `SettingsKeys.hpp` (row width 16, group size 1, offset base hex, offset digits 8, `0x` prefix off, hex uppercase, encoding `windows-1252`, placeholder `·`, address bar visible, status bar visible, cache cap 256 MiB, backup mode `Keep`), change notification signals, and migration hook versioned by `settings/version`; `ThemeManager` follows the system palette via `QStyleHints::colorScheme` (full themes in M9); tests run with `QT_QPA_PLATFORM=offscreen` and a temp `XDG_CONFIG_HOME`.

#### M1.20 — `ActionRegistry`, `ActionIds`, `ShortcutMap` (HxD defaults)
- **Goal:** Central action registry where every action has an id, text, icon, default shortcut, menu path and palette keywords.
- **Files:** `src/ui/actions/ActionRegistry.hpp`, `src/ui/actions/ActionRegistry.cpp`, `src/ui/actions/ActionIds.hpp`, `src/ui/actions/ShortcutMap.hpp`, `src/ui/actions/ShortcutMap.cpp`, `tests/ui/menu_tree.json`, `tests/ui/ActionRegistryTests.cpp`
- **Depends:** M1.19
- **Reqs:** R2.1, R4.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ActionRegistry`
- **Done when:** `ActionRegistry::define({id:"edit.copy_as.c_array", text, iconName, shortcut, menuPath:"Edit/Copy As/C Array", keywords, enabledInMode})` returns a `QAction*` owned by the registry; ids are `constexpr` strings in `ActionIds.hpp` for every item of the plan §5 menu tree (File 14, Edit ≥ 25, Search 8, View ≥ 20, Analysis 8, Tools ≥ 12, Window 8, Help 6 — exact list comes from `tests/ui/menu_tree.json`, which is the source of truth for `AC-M1-10`); `ShortcutMap` ships HxD defaults (`Ctrl+N/O/S`, `Ctrl+Shift+S` Save As, `Ctrl+F` Find, `Ctrl+H` Replace, `Ctrl+G` Go To, `Ctrl+Z/Y`, `Ctrl+C/X/V`, `Ctrl+A`, `Insert` overwrite toggle, `Alt+Left/Right`, `F3/Shift+F3`) and detects duplicate shortcuts at startup (test fails on conflict); rebinding UI is M2.

#### M1.21 — `Application`, `MainWindow`, `MenuBuilder`: the full menu skeleton
- **Goal:** App entry point forcing native Wayland, a main window with the complete menu tree (all actions registered, unimplemented ones disabled) and decoration handling.
- **Files:** `src/ui/app/Application.hpp`, `src/ui/app/Application.cpp`, `src/ui/app/main.cpp`, `src/ui/main/MainWindow.hpp`, `src/ui/main/MainWindow.cpp`, `src/ui/main/MenuBuilder.hpp`, `src/ui/main/MenuBuilder.cpp`, `src/ui/platform/WaylandInfo.hpp`, `src/ui/platform/WaylandInfo.cpp`, `tests/ui/MenuTreeCompleteTests.cpp`
- **Depends:** M1.20
- **Reqs:** R2.1, R1.1, R1.3, D1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "MenuTreeComplete|MainWindow"`; `QT_QPA_PLATFORM=offscreen build/dev/src/ui/hnxhex --bench-exit-after-first-frame`
- **Done when:** `main.cpp` sets `QT_QPA_PLATFORM=wayland;xcb` (Wayland first, X11 only as automatic fallback; documented override `HNX_PLATFORM=xcb`), `QT_WAYLAND_DISABLE_WINDOWDECORATION` untouched so KWin serves SSD via `xdg-decoration` and GNOME gets Qt's CSD (`adwaita` decoration plugin when installed); `WaylandInfo` reports platform name, compositor, fractional scale, decoration mode for the Log; `MenuBuilder` builds File, Edit, Search, View, Analysis, Tools, Window, Help from `tests/ui/menu_tree.json`; each unimplemented action is disabled with tooltip `Planned for M<n>`; `--bench-exit-after-first-frame` exits after the first `frameSwapped`; window class/app-id `io.github.hydranix.HNxHex` (desktop-file name) is set via `QGuiApplication::setDesktopFileName`; `MenuTreeComplete` passes.

#### M1.22 — `ToolBar` with row-width combobox
- **Goal:** Toolbar with New/Open/Save/Save As, separator, row-width combobox, and the default-visible extras.
- **Files:** `src/ui/main/ToolBar.hpp`, `src/ui/main/ToolBar.cpp`, `src/ui/main/RowWidthCombo.hpp`, `src/ui/main/RowWidthCombo.cpp`, `tests/ui/ToolBarTests.cpp`
- **Depends:** M1.21
- **Reqs:** R2.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ToolBar`
- **Done when:** visible by default: New, Open, Save, Save As | row-width combo (presets 8, 16, 24, 32, 48, 64, "Auto-fit to window", editable custom value 1–4096 validated with `QIntValidator`; default 16) | Undo, Redo | Find, Go To | Insert/Overwrite toggle | Encoding selector; hidden by default but available via right-click "Customize Toolbar": byte-group size (1/2/4/8), offset base (hex/dec/oct), read-only lock, hex/text column toggles; visibility persisted in settings; the combo emits `rowWidthChanged(int bytes|AutoFit)` and "Auto-fit" is recomputed on resize (hex-column width / cell width, clamped to a multiple of the group size); icons come from the system theme with bundled fallbacks (`src/ui/theme/icons/`).

#### M1.23 — `TabManager` and `DocumentTab`
- **Goal:** Tab bar with reorder, middle-click close, modified/read-only markers and path tooltips; one `DocumentTab` per `Document`.
- **Files:** `src/ui/main/TabManager.hpp`, `src/ui/main/TabManager.cpp`, `src/ui/main/DocumentTab.hpp`, `src/ui/main/DocumentTab.cpp`, `tests/ui/TabManagerTests.cpp`
- **Depends:** M1.21, M1.08
- **Reqs:** R2.3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R TabManager`
- **Done when:** movable tabs (`QTabBar::setMovable`), close button + middle-click close, `●` modified marker and `🔒` (themed icon) read-only marker in the title, tooltip = full path (or source description), `Ctrl+Tab`/`Ctrl+PageUp/Down` cycling, close-with-unsaved prompt (Save/Discard/Cancel); duplicate-open of the same `TargetIdentity` activates the existing tab; detach is explicitly deferred (menu item present, disabled `Planned for M2`); tests simulate middle-click via `QTest::mouseClick`.

#### M1.24 — Portal file chooser (`Portal.*`) and Open/Save As flows
- **Goal:** Open and Save As use `xdg-desktop-portal` when available (always under Flatpak) and Qt's dialog otherwise.
- **Files:** `src/ui/platform/Portal.hpp`, `src/ui/platform/Portal.cpp`, `src/ui/main/FileActions.hpp`, `src/ui/main/FileActions.cpp`, `tests/ui/PortalTests.cpp`
- **Depends:** M1.23
- **Reqs:** R1.5, R1.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Portal`
- **Done when:** `Portal::openFiles(parentWindowHandle, filters, multiple)` calls `org.freedesktop.portal.FileChooser.OpenFile` via QtDBus with `parent_window = "wayland:<xdg-foreign handle>"` (Qt's `QWindow::winId`-based exported handle) and handles the `Response` signal (`uris` → local paths, portal-document-fuse paths allowed); `Save As` uses `SaveFile`; if the portal is absent or errors, falls back to `QFileDialog`; Qt's own `xdgdesktopportal` platform theme is enabled with `QT_QPA_PLATFORMTHEME` left to the system but a setting "Use portal dialogs" (default on) forces the explicit path; tests use a mock D-Bus service (`QDBusServer` or `dbus-run-session` with a stub) returning URIs.

#### M1.25 — `ViewLayout` and `FrameModel`: offset and hex columns
- **Goal:** Pure-C++ layout computing a `FrameModel` of visible rows with offset text, hex cells, grouping gaps and hit-testing, independent of Qt.
- **Files:** `src/ui/hexview/ViewLayout.hpp`, `src/ui/hexview/ViewLayout.cpp`, `src/ui/hexview/FrameModel.hpp`, `src/ui/hexview/LayoutOptions.hpp`, `tests/unit/ui/ViewLayoutTests.cpp`
- **Depends:** M0.04
- **Reqs:** R2.4, R2.5, R2.7, R10.3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ViewLayout`
- **Done when:** `ViewLayout` (no `QObject` base; lives in `hnxui` but compiles without Qt headers except metrics provided through `FontMetricsProvider`) takes `LayoutOptions{rowWidth, groupSize 1/2/4/8, groupGap, displayBase hex/dec/oct/bin, upper, offsetBase, offsetDigits, offsetPrefix, columns{offset,hex,text}}` and `viewport{firstRow u64, rows, cell metrics}` and returns `FrameModel{ rows[{offsetText, cells[{x, byteIndex, text}], ruler}], hitTest(x,y)->{column, byteOffset, nibble} }`; supports 64-bit offsets (up to 16 hex digits) and bases bin/oct/dec cell widths (8/3/3/2 chars per byte); auto-fit width computation `fitRowWidth(pixels)`; layout of 100 visible rows computes in ≤ 0.2 ms (checked by a micro-benchmark); ≥ 60 unit tests incl. group gaps and the last partial row.

#### M1.26 — `ViewLayout`: text column with codecs and the ruler
- **Goal:** Text column layout using `CellGlyph`, correct multi-byte span rendering across row boundaries, configurable placeholder, plus the column header ruler model.
- **Files:** `src/ui/hexview/ViewLayout.cpp`, `src/ui/hexview/TextColumn.hpp`, `src/ui/hexview/TextColumn.cpp`, `src/ui/hexview/ColumnRuler.hpp`, `src/ui/hexview/ColumnRuler.cpp`, `tests/unit/ui/TextColumnTests.cpp`
- **Depends:** M1.25, M1.11, M1.12
- **Reqs:** R2.6, R2.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "TextColumn|ColumnRuler"`
- **Done when:** for each row the layout fetches 4 bytes of left context and uses `Codec::resync` so a UTF-8/16/32 character split across a row boundary is drawn once at its lead byte with a continuation marker (a half-width `›` or spanning cell, per setting) in following cells; double-width codepoints (East-Asian Wide via a built-in width table) span two cells; control and invalid bytes show the placeholder; `ColumnRuler` yields labels `00 01 02 …` in the current base (relative to group start when grouping is on); 30 tests including a 3-byte UTF-8 char at offset `rowWidth-1`.

#### M1.27 — `GlyphCache` and `RasterRenderer`
- **Goal:** `Renderer` interface and the QPainter-based `RasterRenderer` with a per-DPR glyph pixmap cache and crisp fractional-scale text.
- **Files:** `src/ui/hexview/Renderer.hpp`, `src/ui/hexview/RasterRenderer.hpp`, `src/ui/hexview/RasterRenderer.cpp`, `src/ui/hexview/GlyphCache.hpp`, `src/ui/hexview/GlyphCache.cpp`, `tests/ui/RasterRendererTests.cpp`
- **Depends:** M1.26, M1.19
- **Reqs:** R10.3, R1.2, R2.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "RasterRenderer|GlyphCache"`
- **Done when:** the `Renderer` interface is `render(QPainter|QImage target, const FrameModel&, const PaintState&)`; `GlyphCache` keys on `{codepoint, fontId, devicePixelRatioF, colourRole}`, rasterises each glyph once with `QRawFont::alphaMapForGlyph` into an `A8` atlas image and blits coloured via `QPainter::drawImage` batches (no per-frame text shaping); cell metrics are snapped to integer *device* pixels (`cellW_dev = round(advance * dpr)`) so 125/150/175 % never blur; fixed-pitch monospace font default `monospace` → resolved through fontconfig with ligatures disabled; renderer draws only visible rows; unit test renders a golden 640×480 frame to `QImage` (offscreen, fixed font `DejaVu Sans Mono`) and compares to `tests/ui/golden/raster_default.png` with ≤ 0.1 % pixel difference; a frame of 100 rows × 16 bytes renders in ≤ 2 ms on the CI reference machine.

#### M1.28 — `MinimapScrollBar` (basic, uint64)
- **Goal:** A custom vertical scrollbar addressing `uint64_t` row indices (Qt's `QScrollBar` is `int`), with click-jump and drag; minimap layers come in M2.
- **Files:** `src/ui/hexview/MinimapScrollBar.hpp`, `src/ui/hexview/MinimapScrollBar.cpp`, `tests/ui/MinimapScrollBarTests.cpp`
- **Depends:** M1.21
- **Reqs:** R10.2, R2.11
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R MinimapScrollBar`
- **Done when:** the control holds `{totalRows u64, firstRow u64, visibleRows}`, maps thumb position to rows using 128-bit intermediate math (no precision loss for 2^40 rows), has a minimum thumb height of 24 logical px, supports click-to-jump, thumb drag, wheel, and keyboard (via the view); emits `firstRowRequested(u64)`; exposes a `LayerProvider` interface (unused in M1) so M2 can paint modified/bookmark/hit layers; accessible name/value set for AT-SPI; high-DPI crisp (1 px lines on device pixels).

#### M1.29 — `HexView`: widget, painting loop, scrolling, async placeholders
- **Goal:** The central widget that ties `Document`, `ViewLayout`, `RasterRenderer`, `MinimapScrollBar` and `ColumnRuler` together and never blocks on I/O.
- **Files:** `src/ui/hexview/HexView.hpp`, `src/ui/hexview/HexView.cpp`, `src/ui/hexview/FrameFetcher.hpp`, `src/ui/hexview/FrameFetcher.cpp`, `tests/ui/HexViewPaintTests.cpp`
- **Depends:** M1.27, M1.28, M1.08, M1.04
- **Reqs:** R2.7, R10.2, R10.3, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R HexViewPaint`
- **Done when:** a single `HexView : QAbstractScrollArea`-free custom `QWidget` paints from `FrameFetcher` (requests visible rows from `Document::read(Cached)` and shows `··` for pages not yet in `PageCache`, repainting the affected rows when the fill completes via a queued signal); first page of a new document appears within the budget (blocking wait ≤ 50 ms only for page 0); wheel (3 rows/notch, smooth with `pixelDelta`), `PageUp/PageDown`, `Ctrl+Home/End`, scrollbar drag, rows scroll by `uint64`; resize recomputes `ViewLayout` without re-reading; window resize and row-width change keep the top row stable; `update()` regions limited to dirty rows; `paintEvent` never calls file I/O (asserted by a test `ByteSource` that fails if read from the GUI thread with `Blocking`).

#### M1.30 — `HexView` interaction: caret, selection, synced columns
- **Goal:** Mouse and keyboard navigation with linear selection, synchronized highlight in hex and text columns and a distinct active-column caret.
- **Files:** `src/ui/hexview/HexView.cpp`, `src/ui/hexview/HexViewInput.cpp`, `src/ui/hexview/HexViewInput.hpp`, `src/ui/hexview/PaintState.hpp`, `tests/ui/HexViewInteractionTests.cpp`
- **Depends:** M1.29
- **Reqs:** R2.8, R3.7, R2.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R HexViewInteraction`
- **Done when:** click/drag selects a linear range (anchor + caret), Shift+click/arrows extend, double-click selects a group-sized word, `Ctrl+A` selects all (without reading), arrow/Home/End/PageUp/PageDown/`Ctrl+Left/Right` move the caret (nibble-level in the hex column), `Tab` switches active column; selection highlight drawn in both columns; the active column draws a block/box caret, the inactive column an outline (HxD); caret blink respects `QStyleHints::cursorFlashTime`; clicking the offset header cycles the offset base (hex → dec → oct); selection is stored in `Document::selection()` and survives scroll/resize; tests drive events with `QTest`.

#### M1.31 — `HexView` editing input: typing, insert/overwrite, delete
- **Goal:** Typing hex nibbles and text edits the document through `EditOp` with insert and overwrite modes and coalesced undo.
- **Files:** `src/ui/hexview/HexViewEdit.cpp`, `src/ui/hexview/HexViewEdit.hpp`, `src/ui/hexview/HexView.cpp`, `tests/ui/HexViewEditingTests.cpp`, `tests/property/ui/HexViewEditProperty.cpp`
- **Depends:** M1.30, M1.07
- **Reqs:** R3.2, R3.3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R HexViewEditing`
- **Done when:** in the hex column `0-9a-f` completes a nibble then a byte (overwrite replaces, insert inserts a byte at the caret); in the text column printable input is encoded through the current codec (`Codec::encode`; an unencodable character is rejected with a status-bar message); `Backspace`/`Delete` erase selection or previous/next byte; `Insert` toggles insert/overwrite (caret shape changes); overwrite at EOF appends; undo/redo shortcuts route to `UndoStack` with typing-run coalescing (a 10-byte hex typing run = 1 undo step); read-only documents reject edits with a transient non-modal notice; `QInputMethodEvent` commit strings are accepted in the text column (IME); the property test applies 1 000 random input scripts and compares `Document` content with `ReferenceModel`.

#### M1.32 — Modified-byte highlight, age fading and display options wiring
- **Goal:** Draw edited bytes in HxD-style red with optional per-edit-age fading, and wire all display settings (bases, grouping, case, placeholder) to live view updates.
- **Files:** `src/ui/hexview/PaintState.hpp`, `src/ui/hexview/ModifiedOverlay.hpp`, `src/ui/hexview/ModifiedOverlay.cpp`, `src/ui/hexview/RasterRenderer.cpp`, `src/ui/main/ViewOptionsController.hpp`, `src/ui/main/ViewOptionsController.cpp`, `tests/ui/ModifiedHighlightTests.cpp`
- **Depends:** M1.31, M1.22
- **Reqs:** R2.10, R2.5, R2.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ModifiedHighlight|ViewOptions"`
- **Done when:** `Snapshot::modifiedRanges(visibleRange)` feeds the overlay (O(pieces in view)); modified bytes get the theme role `byte.modified` (default `#E5484D`) in both columns; age fading maps `editSeq` rank (newest = full colour, older fading to 35 % alpha over the last 8 edit generations, optional setting "Fade by edit age", default off); View menu and toolbar controls for group size 1/2/4/8, bytes-per-row, display base (hex/dec/oct/bin), upper/lower case, offset base/digits/`0x`, text codec, placeholder glyph all update the active view live and persist in settings; tests assert colour roles after an edit and after undo (highlight disappears when the piece returns to `Original`).

#### M1.33 — `StatusBar`
- **Goal:** Status bar with all core fields and background-task progress.
- **Files:** `src/ui/main/StatusBar.hpp`, `src/ui/main/StatusBar.cpp`, `src/ui/main/TaskProgressWidget.hpp`, `src/ui/main/TaskProgressWidget.cpp`, `tests/ui/StatusBarTests.cpp`
- **Depends:** M1.32, M1.18
- **Reqs:** R2.13, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R StatusBar`
- **Done when:** fields: cursor offset in the current base (click toggles hex/dec), selection start / end / length, value under cursor (u8/u16/u32 of the inspector's first row, LE/BE aware), INS/OVR, source size (with sparse-aware tooltip), current encoding (click opens selector), READ-ONLY badge, and a reserved classifier-verdict slot (empty, filled in M4); `TaskProgressWidget` shows one row per running `TaskHandle` polled at 10 Hz with a cancel (✕) button; updates cost ≤ 0.2 ms per cursor move; fields collapse gracefully below 900 px width; offscreen test verifies text formatting for bases and 64-bit values.

#### M1.34 — `ClipboardService`: cut/copy/paste raw, hex string, C array
- **Goal:** Clipboard integration with the three M1 formats and correct Wayland semantics.
- **Files:** `src/ui/main/ClipboardService.hpp`, `src/ui/main/ClipboardService.cpp`, `src/core/exportfmt/Exporter.hpp`, `src/core/exportfmt/Raw.cpp`, `src/core/exportfmt/HexString.cpp`, `src/core/exportfmt/CArray.cpp`, `tests/unit/exportfmt/ExportM1Tests.cpp`, `tests/ui/ClipboardTests.cpp`
- **Depends:** M1.31
- **Reqs:** R1.4, R3.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ExportM1|Clipboard"`
- **Done when:** `Exporter{id, label, mime, run(Snapshot, Range, Options, ostream)}` interface per spine B; M1 exporters: Raw (`application/octet-stream`), HexString (`4D 5A 90` with options: separator, case, `0x` prefix), C Array (`unsigned char data[] = {0x4D, …};` with name, bytes-per-line, `const`, `uint8_t`/`unsigned char`); Edit → Copy (`Ctrl+C`) puts raw bytes (custom mime `application/x-hnxhex-bytes`) *and* the hex-string text flavour on the clipboard; Copy As submenu has Hex String and C Array; Paste auto-detects (raw custom mime → bytes; text → hex string if it parses fully as hex bytes else prompts "paste as text bytes (current encoding)/hex"); cut = copy + erase; copy of ≤ 64 MiB is materialized eagerly, larger selections show an "extend in M2" notice and are refused with a clear message (large clipboard is M2); wrapper is built on `QMimeData` so primary selection works for free in M2.

#### M1.35 — Go To dialog
- **Goal:** Non-modal Go To popover using the HXE evaluator, with live preview and IME-capable input.
- **Files:** `src/ui/dialogs/GotoDialog.hpp`, `src/ui/dialogs/GotoDialog.cpp`, `tests/ui/GotoDialogTests.cpp`
- **Depends:** M1.13, M1.30, M1.19
- **Reqs:** R4.1, R1.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R GotoDialog`
- **Done when:** `Ctrl+G` opens a frameless-style popover (a `QDialog` with `Qt::Popup`-free semantics so Wayland positioning is compositor-chosen, parent-relative via `xdg_popup` where Qt provides it) with a `QLineEdit`, base radio buttons (hex/dec/oct), "relative to: file start | cursor | selection start", live parsing showing the resolved offset or the error message with column; Enter jumps and selects 0 bytes (or selects to offset with `Shift+Enter`), the view scrolls so the target is vertically centred; history of the last 20 expressions in a `QCompleter`; `Qt::WA_InputMethodEnabled` is set on the line edit and `inputMethodHints` = `ImhNoPredictiveText|ImhPreferLatin` (IME commit strings tested via `QInputMethodEvent`); `Esc` closes without jumping.

#### M1.36 — Find dialog (hex, text, value) with live results and next/prev
- **Goal:** Find UI that starts a `SearchJob`, highlights hits live, and supports next/previous, wrap-around and cancel.
- **Files:** `src/ui/dialogs/FindReplaceDialog.hpp`, `src/ui/dialogs/FindReplaceDialog.cpp`, `src/ui/hexview/HitOverlay.hpp`, `src/ui/hexview/HitOverlay.cpp`, `src/ui/main/SearchController.hpp`, `src/ui/main/SearchController.cpp`, `tests/ui/FindDialogTests.cpp`
- **Depends:** M1.16, M1.30, M1.19
- **Reqs:** R4.2, R4.3, R1.6, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "FindDialog|UiResponsiveness"`
- **Done when:** tabs "Hex", "Text" (codec combo, case-insensitive, Unicode-aware, "UTF-16 LE/BE both"), "Value" (type combo int8–64/float32/64, LE/BE/both); `Ctrl+F` open, `F3`/`Shift+F3` next/prev, search direction and scope (whole file/from cursor/selection); search runs in the background with a progress bar and Cancel; first hit scrolls into view within 100 ms of being emitted; hits in the visible range are highlighted via `HitOverlay` and the count is shown ("1 234 hits", "> 1 000 000 hits (count only)"); results are marked stale when the document changes; all input fields are IME-enabled; `UiResponsiveness` test: searching a 10 GiB sparse file keeps the UI thread's max gap ≤ 33 ms and Cancel returns ≤ 250 ms (wildcards/regex/replace/results panel arrive in M2 — their tabs are present but disabled).

#### M1.37 — `SaveProgressDialog` and the save flows
- **Goal:** Wire Save, Save As and close-save into `SaveEngine` with progress, cancel and backup options.
- **Files:** `src/ui/dialogs/SaveProgressDialog.hpp`, `src/ui/dialogs/SaveProgressDialog.cpp`, `src/ui/main/SaveController.hpp`, `src/ui/main/SaveController.cpp`, `tests/ui/SaveFlowTests.cpp`
- **Depends:** M1.10, M1.23, M1.24
- **Reqs:** R3.4, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R SaveFlow`
- **Done when:** `Ctrl+S` runs `SaveEngine::plan` and executes in the background; operations ≤ 300 ms are silent (status bar flash), longer ones show `SaveProgressDialog` (modeless with progress bar, bytes/s, ETA, Cancel); a "Backup" section in Save As and Settings offers Keep / Overwrite / None; Save As writes to a new path atomically and re-targets the tab; on failure shows the `Result` error (path, errno, offset) with options Retry/Save As…; saving never freezes the UI (`UiResponsiveness` 4 GiB save test: UI gap ≤ 33 ms); after save the modified markers/undo save point update; read-only documents disable Save and offer Save As.

#### M1.38 — KDDockWidgets integration and panel infrastructure
- **Goal:** Dockable panel framework with Wayland-safe floating/re-docking, View-menu toggles and layout persistence hooks.
- **Files:** `src/ui/main/DockManager.hpp`, `src/ui/main/DockManager.cpp`, `src/ui/docks/DockPanel.hpp`, `src/ui/docks/DockPanel.cpp`, `src/ui/main/MainWindow.cpp`, `cmake/HnxDeps.cmake`, `tests/ui/DockManagerTests.cpp`
- **Depends:** M1.21, M1.23
- **Reqs:** R1.7, R2.12, D1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R DockManager`
- **Done when:** KDDockWidgets ≥ 2.5 (QtWidgets frontend, Arch `kddockwidgets` 2.5.1; vendored fallback pinned) is the dock framework; `DockManager::registerPanel(id, title, factory, defaultArea)` creates one `KDDockWidgets::QtWidgets::DockWidget` per panel; all 13 panel ids from R2.12 are registered (11 as disabled placeholders with a `Planned for M<n>` body), View → Panels toggles each with `QAction::checkable`; floating windows are ordinary top-level `xdg_toplevel`s (no global positioning is ever requested; KDDockWidgets' Wayland-compatible drag-and-drop undocking is used instead of global window moves) and are re-docked by dropping on a target — verified in `weston` by `QTest` synthesized drags; `DockManager::saveLayout(mode)/restoreLayout(mode)` use `KDDockWidgets::LayoutSaver` to `$XDG_CONFIG_HOME/hnxhex/layouts/<mode>.json` (D5; per-mode presets arrive in M2); the Data Inspector registers here in M1.39.

#### M1.39 — Data Inspector panel (docked)
- **Goal:** The Data Inspector dock showing every R5.1 type at the cursor with editing and a global LE/BE toggle.
- **Files:** `src/ui/docks/inspector/InspectorPanel.hpp`, `src/ui/docks/inspector/InspectorPanel.cpp`, `src/ui/docks/inspector/InspectorModel.hpp`, `src/ui/docks/inspector/InspectorModel.cpp`, `tests/ui/InspectorPanelTests.cpp`
- **Depends:** M1.18, M1.38, M1.30
- **Reqs:** R5.1, R2.12, R1.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R InspectorPanel`
- **Done when:** a two-column `QTableView` (Type | Value) lists every decoder from `Decoders::all()`, reading ≤ 16 bytes at the cursor via `Document::read(Cached)`; values update on cursor move (coalesced to ≤ 30 Hz); toolbar in the panel: LE/BE toggle (applies to all rows, persisted), "show only common types" filter, decode-from selection start/cursor; double-click edits a value, validates via `TypeDecoder::encode`, and writes the bytes with one `EditOp` (overwrite semantics, undoable, respects read-only); colour swatch drawn for RGB(A) rows; rows that need more bytes than remain are greyed; editors are IME-enabled; default dock position right; panel visibility persisted; inspector update on a 1 GiB document ≤ 1 ms per move.

#### M1.40 — Wayland verification and UI smoke harness
- **Goal:** Automated and manual proof of the M1 Wayland basics (R1.1–R1.7) in headless compositors.
- **Files:** `tests/ui/wayland/WaylandSmokeTests.cpp`, `tests/ui/wayland/run_weston.sh`, `tests/ui/wayland/run_sway.sh`, `tests/ui/wayland/CMakeLists.txt`, `docs/architecture/wayland.md`, `docs/user/wayland-checklist.md`
- **Depends:** M1.24, M1.34, M1.38, M1.27, M1.35
- **Reqs:** R1.1, R1.2, R1.3, R1.4, R1.5, R1.6, R1.7
- **Checks:** `ctest --preset dev -R WaylandSmoke` (runs `weston --backend=headless --socket=hnx-test`); `ctest --preset dev -R WaylandSway` (sway, `WLR_BACKENDS=headless`, `grim` screenshot); `docs/user/wayland-checklist.md` manual pass on KDE Plasma 6 (Arch host)
- **Done when:** test asserts `QGuiApplication::platformName() == "wayland"` with `DISPLAY` unset and no `libX11`-only fallback; fractional scales 1.25/1.5/1.75 set via `weston --scale` and `wlr-randr` verify glyph cache keys use physical pixels and a `grim` screenshot's text edge sharpness metric (mean absolute Laplacian ≥ threshold vs a bilinear-upscaled reference) passes; decoration mode logged (SSD when `xdg-decoration` server-side offered, CSD otherwise); clipboard copy→paste of 10 MiB between two `QClipboard` clients round-trips; portal FileChooser called through a mock `org.freedesktop.portal.Desktop`; dock float → re-dock performed without any `setGeometry`/global-position call (a `QPA` call-trace guard fails the test if `QWindow::setPosition` is used on a toplevel); IME: a `QInputMethodEvent` preedit+commit reaches the Go To and Find fields; `docs/architecture/wayland.md` records findings and known compositor quirks.

#### M1.41 — MVP benchmark suite: `hnxhex-bench` open/startup/scroll/memory, `bench_edit`
- **Goal:** Implement the benchmarks that gate the MVP budgets and the datasets they run on.
- **Files:** `src/cli/bench/OpenBench.cpp`, `src/cli/bench/StartupBench.cpp`, `src/cli/bench/ScrollBench.cpp`, `src/cli/bench/MemoryBench.cpp`, `tests/bench/bench_edit.cpp`, `tools/gen_bench_data.py`, `docs/architecture/benchmarks.md`
- **Depends:** M1.29, M1.16, M1.07, M0.07, M1.03
- **Reqs:** R10.1, R10.2, R10.3, R10.5, R10.7, R10.8
- **Checks:** `cmake --build --preset bench && build/bench/src/cli/hnxhex-bench open --size 100GiB --runs 20 --budget-ms 100`; `hnxhex-bench startup --runs 20`; `hnxhex-bench scroll --renderer raster`; `hnxhex-bench memory`; `build/bench/tests/bench/bench_edit`
- **Done when:** `tools/gen_bench_data.py` creates deterministic datasets (1 MiB, 1 GiB random with seed, 10 GiB and 100 GiB sparse files with a seeded pattern every 1 MiB, text-heavy and zero-heavy variants) under `$HNX_BENCH_DIR` and never fills more than 2 GiB of real disk; `open` measures process-internal time from `Document::open` to first-page paint (offscreen `QImage` target); `startup` measures process launch → first presented frame via `--bench-exit-after-first-frame`; `scroll` replays wheel + PageDown over 10 000 rows recording per-frame times at 2560×1440 @ 1.5 and 3840×2160 @ 2.0 (offscreen) with p50/p95/p99; `memory` reports RSS at checkpoints; `bench_edit` runs insert/delete at random offsets in a 100 GiB `Original` piece and undo/redo; each benchmark writes JSON with budget + pass/fail; budgets match spine H and AC-M1-01…05.

#### M1.42 — First-run polish: defaults, recent files, drag-and-drop open
- **Goal:** A new user can launch, drop a file, and be productive with zero configuration.
- **Files:** `src/ui/app/RecentFiles.hpp`, `src/ui/app/RecentFiles.cpp`, `src/ui/main/MainWindow.cpp`, `src/ui/main/DropHandler.hpp`, `src/ui/main/DropHandler.cpp`, `src/ui/app/CommandLine.hpp`, `src/ui/app/CommandLine.cpp`, `src/ui/main/EmptyStateWidget.hpp`, `src/ui/main/EmptyStateWidget.cpp`, `tests/ui/FirstRunTests.cpp`
- **Depends:** M1.37, M1.24, M1.38
- **Reqs:** Q1, R1.5, R2.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R FirstRun`
- **Done when:** with no config the app opens a window sized 1100×720 (or 80 % of the screen's available geometry, whichever is smaller; position left to the compositor) showing an `EmptyStateWidget` (Open File… / recent files / "drop a file here"); `hnxhex FILE…` opens each argument in a tab (non-existing path shows an error toast, `--readonly`, `--offset 0x…` supported); drag-and-drop of `text/uri-list` onto the window or a tab bar opens the files (Wayland DnD `wl_data_device`; verified in `WaylandSmoke`); File → Open Recent (10 entries, per-entry remove, Clear) persists in `hnxhex.conf` and also reports to `QGuiApplication` recent documents via the portal `org.freedesktop.portal.Documents` only when running sandboxed; window geometry/dock layout/last tab set are *not* restored yet (session in M2); the sensible-defaults table (row width 16, group 1, Windows-1252, hex offsets, inspector right, status bar on, toolbar visible) is asserted by the test; undo-limit and cache defaults from spine H.

#### M1.43 — MVP benchmark run, Q1 comparison and v0.1.0 readiness
- **Goal:** Run the whole M1 benchmark suite on the reference machine, compare against GHex and Bless, record the evidence, and cut `v0.1.0`.
- **Files:** `tools/compare_editors.py`, `docs/user/mvp-comparison.md`, `docs/architecture/benchmarks.md`, `tests/bench/baseline/m1.json`, `CHANGELOG.md`, `README.md`
- **Depends:** M1.41, M1.42, M1.40
- **Reqs:** Q1, R10.1, R10.2, R10.3, R10.7
- **Checks:** `python3 tools/compare_editors.py --files 1MiB,1GiB,10GiB,100GiB --editors hnxhex,ghex,bless --out docs/user/mvp-comparison.md`; `hnxhex-bench open|startup|scroll|memory --json tests/bench/baseline/m1.json`; `ctest --preset release`
- **Done when:** `compare_editors.py` launches each editor on the same files (GHex 4.x via `ghex FILE`, Bless 0.6.x via `bless FILE`, measured with a `weston --backend=headless` session by taking first-frame time through `grim` screenshots polled at 10 ms and RSS from `/proc/<pid>/status`), records "cannot open / > 60 s" as a loss for the competitor; `docs/user/mvp-comparison.md` contains the numeric table plus the HxD-parity checklist with ✓/✗ per row and links to the AC IDs; all M1 acceptance criteria pass on the reference machine (AMD64, ≥ 8 cores, NVMe, 2560×1440 @ 1.5) and the results are committed as `tests/bench/baseline/m1.json` (the M10 gate's starting baseline); `CHANGELOG.md` has the `0.1.0` entry; version bumped to `0.1.0` via the `hnx:git-finish` flow (tag `v0.1.0` by the owner).

### M2 — Pro editing & navigation (v0.2.0)

**Goal:** Turn the MVP into a power editor: block and multiple selections, byte operations, every copy/export/import format, wildcard and regex search with replace and a live Search Results panel, bookmarks and range annotations in a sidecar project file, navigation history, command palette with rebindable shortcuts, external-change handling, an Edit History panel, multi-byte codecs, the GPU `RhiRenderer` (default once screenshot parity passes), a minimap scrollbar with real data layers, and the Wayland-native window features (tab detach, DnD, large clipboard, single instance via xdg-activation).

**Scope:**
- Block/column + multiple selection (core model, painting, input, clipboard and operation semantics).
- Byte operations: fill/pattern fill, insert N bytes, invert, XOR/AND/OR with value or repeating key, shift/rotate, add/subtract (8–64-bit lanes, LE/BE), byte swap 16/32/64, reverse; streaming for huge selections; one undo step per operation.
- Copy-as/export/import for all R3.10 formats: raw, hex string, C/C++, Rust, Python, Go, Java, C#, JavaScript, Pascal, Base64, Base32, Ascii85, Intel HEX, Motorola S-record, HTML and RTF (with colours), xxd-compatible dump; Paste Special and File → Import/Export; large (lazy) clipboard, primary selection and drag-and-drop of bytes between tabs and apps.
- ICU multi-byte codecs (Shift-JIS, EUC-JP, EUC-KR, Big5, GB18030) with boundary-correct rendering.
- Search: wildcard hex (`4D 5A ?? ?? 50 45`, nibble wildcards), PCRE2 regex over bytes (JIT, 64 KiB default chunk overlap), replace and replace-all, Search Results panel with find-all, previews and live updates.
- `.hnxproj` sidecar (bookmarks, range annotations, per-target data), Bookmarks & Annotations panel, Go To with bookmark names and `sector:`, back/forward history (Alt+Left/Right), relative offset column.
- Command palette (Ctrl+Shift+P), shortcut rebinding editor with conflict detection, HxD default table verified.
- `ChangeWatcher` (inotify) with reload / keep-my-edits (rebase) / ignore; Edit History panel.
- `GlyphAtlas` + `RhiRenderer` (QRhiWidget), `MinimapScrollBar` layers (modified, bookmarks, search hits), byte-class colouring, layout presets per mode + session restore, tab detach, single instance (D-Bus `org.freedesktop.Application` + xdg-activation token), file split/join and secure wipe tools.

**Out of scope:**
- Structure/format features → M3. Entropy and classifier minimap layers, hashes, compress/decompress/encrypt transforms → M4. Disk/memory presets' content → M5/M6 (the preset mechanism lands here). Compare/diff (the "merge" option of external change offers keep-mine/reload only; Compare button is disabled until M7) → M7.
- Full Settings dialog, themes, accessibility audit, compositor matrix → M9. Branching undo tree (history stays linear; the panel lists states and jumps among them).

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M2-01` Block and multiple selections: for random rectangles/range sets on random documents, copy, delete, fill, XOR and paste produce results identical to the reference model; selection survives scroll, row-width change and edits (re-based). Verified by `ctest -R "SelectionProperty|HexViewBlockSelect"`.
2. `AC-M2-02` Byte operations: every operation in R3.8 equals the reference implementation over 1 000 random cases per operation (all lane widths/endians) and runs in a streaming fashion on a 1 GiB selection with RSS growth ≤ 64 MiB, UI gap ≤ 33 ms, cancel ≤ 250 ms, one undo step. Verified by `ctest -R "BitOps|ByteSwap|OperationRunner"` and `hnxhex-bench memory --scenario xor-1gib`.
3. `AC-M2-03` Export/import round trip: every exporter in R3.10 followed by its importer reproduces the original bytes for 500 random buffers (0 B – 1 MiB) per format; exporter golden outputs match `tests/unit/exportfmt/golden/` (checked against `xxd`, `base64`, `base32`, `srec_cat`/`objcopy` when installed). Verified by `ctest -R "ExportRoundTrip|ExportGolden"`.
4. `AC-M2-04` Clipboard: copying a 1 GiB selection does not allocate more than 64 MiB (lazy `QMimeData`), pasting it into another tab streams with progress; middle-click pastes the primary selection; byte drag-and-drop works between tabs of one window, between two windows and into another app's text field (as hex text) under weston and sway. Verified by `ctest -R "ClipboardLarge|PrimarySelection|DndBytes"` in the Wayland harness.
5. `AC-M2-05` ICU codecs: Shift-JIS, EUC-JP, EUC-KR, Big5, GB18030 decode ≥ 1 000 sample strings each identically to `ucnv_toUnicode`; a 2-byte character straddling a row boundary renders once with a continuation span; invalid sequences show the placeholder per byte. Verified by `ctest -R "IcuCodec|TextColumnMultiByte"`.
6. `AC-M2-06` Search: wildcard and regex results equal a brute-force reference on 200 random documents (including matches across chunk boundaries and the 64 KiB overlap limit documented); replace-all of 100 000 hits finishes as one undo step; the UI stays responsive (gap ≤ 33 ms); the Search Results panel shows live hits within 100 ms of discovery, stores ≤ 1 M hits and then counts only. Verified by `ctest -R "Wildcard|RegexSearcher|ReplaceAll|SearchResults"`.
7. `AC-M2-07` Sidecar: bookmarks and annotations persist to `<file>.hnxproj` (or `$XDG_DATA_HOME/hnxhex/projects/<sha256>.hnxproj` when the directory is read-only), validate against `schemas/hnxproj.schema.json`, survive app restarts, never modify the target file, and ignore unknown future keys without data loss. Verified by `ctest -R "ProjectFile|ProjectSchema|BookmarksPanel"`.
8. `AC-M2-08` Navigation: Go To resolves `bm.header + 0x10`, `sector:2048`, `$ + 8`; Alt+Left/Right walks ≥ 1 000 history entries; relative-offset column shows the correct signed offsets against a bookmark and a selection start. Verified by `ctest -R "GotoResolver|NavHistory|RelativeOffsets"`.
9. `AC-M2-09` Command palette opens in ≤ 50 ms with all registered actions and ranks by fuzzy score; rebinding persists in `$XDG_CONFIG_HOME/hnxhex/shortcuts.json`, conflicts are detected, and every HxD default in `tests/ui/hxd_shortcuts.json` is bound. Verified by `ctest -R "CommandPalette|ShortcutEditor|HxdShortcuts"`.
10. `AC-M2-10` External changes: a modification by another process is detected within ≤ 1 s (inotify; 2 s polling fallback), an unmodified tab reloads silently (setting), a modified tab offers Reload / Keep my edits / Ignore and "Keep" re-bases the piece tree correctly on a grown, same-size and shrunk file; own saves never trigger the prompt. Verified by `ctest -R "ChangeWatcher|ExternalReload"`.
11. `AC-M2-11` Edit History panel lists ≥ 100 000 states without UI stall (virtualised), clicking a state jumps via root swap in ≤ 1 ms, shows memory used, and warns at 1 GiB of retained history. Verified by `ctest -R EditHistory`.
12. `AC-M2-12` Rendering: `RhiRenderer` p99 frame time ≤ 6.9 ms (144 Hz) at 2560×1440 @ 1.5 and 3840×2160 @ 2.0 over 10 000 rows; glyph atlas ≤ 2 × 4 MiB; pixel parity with `RasterRenderer` (SSIM ≥ 0.99 on the golden frames) so it becomes the default; automatic fallback to `RasterRenderer` when `QRhi` initialisation fails. Verified by `hnxhex-bench scroll --renderer rhi` (reference machine) and `ctest -R RendererParity` (software Vulkan/GL in CI).
13. `AC-M2-13` Minimap: modified regions, bookmarks and search hits render as separate layers for a 100 GiB document with ≤ 1 M aggregate blocks (block = max(64 KiB, size/1 M)); layer rebuild after an edit ≤ 16 ms; click jumps to the clicked proportional offset. Verified by `ctest -R MinimapLayers`.
14. `AC-M2-14` Layouts and session: per-mode dock layout is saved/restored via `LayoutSaver` JSON, "Reset layout" restores the preset, and the previous session (tabs, cursor, scroll, window size) restores with a setting. Verified by `ctest -R "LayoutPresets|SessionRestore"`.
15. `AC-M2-15` Wayland features: tab drag to empty space creates a new window without any global-position request; dropping a tab onto another window's tab bar moves the document; launching `hnxhex FILE` while an instance runs opens FILE in the running instance and activates it with an `xdg-activation` token (≤ 200 ms). Verified by `ctest -R "TabDetach|SingleInstance"` (weston, `dbus-run-session`).
16. `AC-M2-16` No regression: all AC-M1 benchmarks still pass on the reference machine; `bench.yml` baseline updated. Verified by `hnxhex-bench open|startup|scroll|memory` and `bench_edit`/`bench_search`.

**Tasks:**

#### M2.01 — Selection model: block (column) and multiple
- **Goal:** Extend `Selection` to a normalised set of ranges with linear, block and multi kinds and edit-time re-basing.
- **Files:** `src/core/doc/Selection.hpp`, `src/core/doc/Selection.cpp`, `src/core/doc/RangeSet.hpp`, `src/core/doc/Document.cpp`, `tests/unit/doc/SelectionTests.cpp`, `tests/property/doc/SelectionProperty.cpp`
- **Depends:** M1.08
- **Reqs:** R3.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Selection"`
- **Done when:** `Selection{kind: Linear|Block|Multi, ranges: RangeSet, caret, anchor}`; block kind stores `{rowWidth, firstRow, lastRow, colStart, colEnd}` and materialises per-row ranges lazily (iterator, never a 100 M-element vector); `RangeSet` keeps sorted, coalesced ranges with `add/subtract/contains/intersect`; selection re-bases through `DocumentChanged` events (inserts before shift ranges, erases clip); `forEachRange(fn)` is the only API the operations use; property test applies random edits and checks the selection against the reference model.

#### M2.02 — `HexView`: block and multi selection input and painting
- **Goal:** Alt+drag block selection and Ctrl+click/drag multiple selection with correct highlighting in both columns.
- **Files:** `src/ui/hexview/HexViewInput.cpp`, `src/ui/hexview/HexView.cpp`, `src/ui/hexview/PaintState.hpp`, `src/ui/hexview/RasterRenderer.cpp`, `tests/ui/HexViewBlockSelectTests.cpp`
- **Depends:** M2.01, M1.30
- **Reqs:** R3.7, R2.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "HexViewBlockSelect"`
- **Done when:** `Alt+drag` (and View → Selection Mode → Block) selects a rectangle in cell space, `Ctrl+click/drag` adds ranges, `Ctrl+Shift+A` inverts within the file view, "Select Range…" dialog (start + length/end via HXE) creates a linear selection; highlight drawing iterates only the visible rows' sub-ranges; status bar shows `N ranges, M bytes`; Escape collapses multi to the primary range; keyboard extension (`Shift+Alt+arrows`) works for block; Wayland note: modifier-click works without global coordinates.

#### M2.03 — `transform` byte operations: `BitOps`, `ByteSwap`, reverse
- **Goal:** Pure, SIMD-friendly in-memory transforms over spans used by every byte operation.
- **Files:** `src/core/transform/BitOps.hpp`, `src/core/transform/BitOps.cpp`, `src/core/transform/ByteSwap.hpp`, `src/core/transform/ByteSwap.cpp`, `tests/unit/transform/BitOpsTests.cpp`, `tests/property/transform/BitOpsProperty.cpp`
- **Depends:** M0.04, M0.05
- **Reqs:** R3.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "BitOps|ByteSwap"`
- **Done when:** `invert`, `and/or/xor(value|repeatingKey, keyPhase)`, `shiftLeft/Right(n bits, perByte|asBigInt)`, `rotate`, `add/sub(lane 1/2/4/8, endian, value, wrap|saturate)`, `negate`, `swap16/32/64`, `reverse`; each takes `std::span<std::byte>` plus a `phase` offset so chunked streaming gives identical results to a single call; implemented with compiler auto-vectorisation guarded by tests (AVX2 `-O2`), `std::byteswap` for lanes, scalar reference in tests; property tests prove `chunked == whole` for random chunk splits and `op(inverse op)` identity where defined; tail bytes shorter than a lane are left untouched and reported.

#### M2.04 — `OperationRunner`, fill/pattern fill and insert N bytes
- **Goal:** Apply any transform or fill over a selection (all selection kinds) as one cancellable background job producing one undo group.
- **Files:** `src/core/edit/OperationRunner.hpp`, `src/core/edit/OperationRunner.cpp`, `src/core/edit/Pattern.hpp`, `src/core/edit/Pattern.cpp`, `src/core/edit/EditOp.cpp`, `tests/unit/edit/OperationRunnerTests.cpp`, `tests/property/edit/OperationProperty.cpp`
- **Depends:** M2.01, M2.03, M1.07, M0.06
- **Reqs:** R3.8, R3.7, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "OperationRunner|OperationProperty"`
- **Done when:** the runner reads the `Snapshot` in 4 MiB chunks, transforms, writes results into a fresh `AddBuffer` region (memfd spill > 64 MiB) and commits a single `Composite` `EditOp` of `Overwrite` pieces (same-length ops) or `Insert` (insert N); `Pattern` parses `AA BB`, `"text"`, `repeat count`, `random(seed)` and truncates/repeats to the target length; on cancel nothing is committed; progress via `Progress`; block and multi selections iterate `forEachRange`; undo of a 1 GiB operation is a root swap ≤ 1 ms; RSS growth during a 1 GiB XOR ≤ 64 MiB; property test: random op on random selection equals the reference-model result.

#### M2.05 — Byte operations dialogs and menu wiring
- **Goal:** Edit/Tools menu actions and dialogs for fill, insert, bitwise ops, arithmetic, swap and reverse with before/after preview.
- **Files:** `src/ui/dialogs/ByteOpsDialog.hpp`, `src/ui/dialogs/ByteOpsDialog.cpp`, `src/ui/dialogs/InsertBytesDialog.cpp`, `src/ui/dialogs/FillDialog.cpp`, `src/ui/main/OperationController.hpp`, `src/ui/main/OperationController.cpp`, `tests/ui/ByteOpsDialogTests.cpp`
- **Depends:** M2.04, M2.02
- **Reqs:** R3.8, R2.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ByteOpsDialog"`
- **Done when:** actions `edit.fill`, `edit.insert_bytes`, `edit.invert`, `edit.xor`, `edit.and`, `edit.or`, `edit.shift`, `edit.add`, `edit.byte_swap.16/32/64`, `edit.reverse` are enabled (their `Planned for M2` state removed from the menu tree test); the dialog shows a live 16-byte before/after preview computed from the first bytes of the selection, a scope choice (selection / whole file), value as hex/dec/text/key file, lane width and endianness; long operations show the task in the status bar with Cancel; Fill with an empty selection fills from the cursor for a given length; all inputs are IME-capable.

#### M2.06 — Exporters A: language literals
- **Goal:** Copy-as/export to C/C++, Rust, Python, Go, Java, C#, JavaScript and Pascal with consistent options.
- **Files:** `src/core/exportfmt/CArray.cpp`, `src/core/exportfmt/Rust.cpp`, `src/core/exportfmt/Python.cpp`, `src/core/exportfmt/Go.cpp`, `src/core/exportfmt/Java.cpp`, `src/core/exportfmt/CSharp.cpp`, `src/core/exportfmt/JavaScript.cpp`, `src/core/exportfmt/Pascal.cpp`, `src/core/exportfmt/ExporterRegistry.cpp`, `tests/unit/exportfmt/LangExportTests.cpp`
- **Depends:** M1.34
- **Reqs:** R3.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "LangExport|ExportGolden"`
- **Done when:** common options (identifier name, bytes per line, indent, hex/dec literal style, `const`/`static`, trailing comma, length constant) map to idiomatic output: C/C++ (`unsigned char`/`uint8_t`/`std::array`, C23 `#embed` comment note), Rust (`const NAME: [u8; N]`), Python (`bytes([...])` and `b"\x.."` forms), Go (`[]byte{…}`), Java (`byte[]` with `(byte)` casts for ≥ 0x80), C# (`new byte[] {…}`), JavaScript (`new Uint8Array([…])`), Pascal (`array[0..N-1] of Byte`); golden files compile-checked in CI when the toolchain exists (`gcc`, `rustc`, `python3`, `go`, `javac`, `node`, `fpc` skipped if absent); streaming API writes line by line (a 1 GiB export never materialises in RAM).

#### M2.07 — Exporters B: encodings, dumps and rich text
- **Goal:** Base64, Base32, Ascii85, xxd-compatible dump, HTML (with colours) and RTF (with colours) exporters.
- **Files:** `src/core/exportfmt/Base64.cpp`, `src/core/exportfmt/Base32.cpp`, `src/core/exportfmt/Ascii85.cpp`, `src/core/exportfmt/Xxd.cpp`, `src/core/exportfmt/Html.cpp`, `src/core/exportfmt/Rtf.cpp`, `src/core/exportfmt/ColourSource.hpp`, `tests/unit/exportfmt/EncodingExportTests.cpp`
- **Depends:** M1.34
- **Reqs:** R3.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "EncodingExport|ExportGolden"`
- **Done when:** Base64 (RFC 4648 standard + URL-safe, optional wrap 76) and Base32 (RFC 4648, hex alphabet option), Ascii85 (btoa/Adobe `<~ ~>` variants incl. `z` and `y` shortcuts); Xxd output byte-identical to `xxd`, `xxd -p`, `xxd -i`, `xxd -c N -g N`; HTML emits a `<pre>` with `<span style>` per colour run using the active view colours (modified, byte-class, annotation) and an inline offset/hex/text table; RTF emits a font table + colour table + runs (`\cf`, `\highlight`) readable by LibreOffice (checked by a golden file); `ColourSource` abstracts "what colour is byte X" so M3/M4 colourings flow into exports; golden tests compare with `xxd`/`base64`/`base32` when installed.

#### M2.08 — Intel HEX and Motorola S-record export/import
- **Goal:** Read and write Intel HEX (I8HEX/I16HEX/I32HEX) and S-record (S0, S1/S2/S3, S5/S6, S7/S8/S9) with address handling.
- **Files:** `src/core/exportfmt/IntelHex.cpp`, `src/core/exportfmt/SRecord.cpp`, `src/core/exportfmt/HexRecordCommon.hpp`, `src/core/exportfmt/Importers.hpp`, `tests/unit/exportfmt/HexRecordTests.cpp`, `tests/fuzz/fuzz_hexrecord_import.cpp`
- **Depends:** M1.34, M0.08
- **Reqs:** R3.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "HexRecord"`; `ctest --preset fuzz -R FuzzHexRecord`
- **Done when:** export options: start address, record length (16/32), address width auto (S1 for < 64 KiB, S2 < 16 MiB, else S3; Intel HEX with type 02/04 extended address records), uppercase, start-address record; import validates checksums, rejects/flags overlapping or out-of-order records, fills gaps with a configurable byte (default `0xFF`) and reports the base address so Import offers "place at base address"; round-trip property test over random sparse images; matches `objcopy -O ihex/srec` output on a sample when available; fuzz target never crashes or allocates > 1 GiB.

#### M2.09 — Importers and paste auto-detection
- **Goal:** Parse every exported format back into bytes and decide automatically which format clipboard text is.
- **Files:** `src/core/exportfmt/Importers.cpp`, `src/core/exportfmt/FormatSniffer.hpp`, `src/core/exportfmt/FormatSniffer.cpp`, `tests/unit/exportfmt/ImporterTests.cpp`, `tests/property/exportfmt/ExportRoundTripProperty.cpp`, `tests/fuzz/fuzz_importers.cpp`
- **Depends:** M2.06, M2.07, M2.08
- **Reqs:** R3.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Importer|ExportRoundTrip"`; `ctest --preset fuzz -R FuzzImporters`
- **Done when:** one `Importer` per exporter id (C/Rust/Python/Go/Java/C#/JS/Pascal literals parse numeric literals ignoring comments/identifiers; Base64/32/85 decode with whitespace tolerance; xxd plain and `-g` dumps; Intel HEX; S-record; HTML/RTF extract hex text only via their own export structure, else refused); `FormatSniffer::guess(text) -> ranked list{formatId, confidence}` (e.g. `0x4D, 0x5A` → C array, `4D 5A 90` → hex string, `TVo=` → Base64); the round-trip property test covers all 18 formats × random buffers; fuzz target is bounded by a 1 s per-input cap.

#### M2.10 — Copy As, Paste Special, Export and Import UI
- **Goal:** Complete Edit → Copy As submenu, Paste Special, File → Export… / Import… with options dialog and streaming to file.
- **Files:** `src/ui/dialogs/ExportDialog.hpp`, `src/ui/dialogs/ExportDialog.cpp`, `src/ui/dialogs/ImportDialog.cpp`, `src/ui/main/ExportController.hpp`, `src/ui/main/ExportController.cpp`, `src/ui/main/ClipboardService.cpp`, `tests/ui/ExportDialogTests.cpp`
- **Depends:** M2.09, M2.04, M1.34
- **Reqs:** R3.10, R2.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ExportDialog|ExportController"`
- **Done when:** actions `edit.copy_as.<format-id>` for all 18 formats exist (ids lower-snake: `c_array`, `rust`, `python`, `go`, `java`, `csharp`, `javascript`, `pascal`, `base64`, `base32`, `ascii85`, `intel_hex`, `srec`, `html`, `rtf`, `xxd`, `hex_string`, `raw`), each with its options persisted per format; Export… writes to a file via the portal Save dialog streaming in a background job with progress/cancel (selection or whole file, ≥ 1 GiB OK); Import… (and Paste Special) show a preview of the first 4 KiB decoded bytes, detected format, and "insert / overwrite / new tab" targets; copy-as honours block and multi selections (ranges joined or one block per range, option).

#### M2.11 — Large clipboard and primary selection
- **Goal:** Selections of any size can be copied without materialising them, and X11/Wayland-style primary selection (select = copy, middle-click = paste) works.
- **Files:** `src/ui/main/LazyMimeData.hpp`, `src/ui/main/LazyMimeData.cpp`, `src/ui/main/ClipboardService.cpp`, `src/ui/hexview/HexViewInput.cpp`, `src/ui/platform/WaylandInfo.cpp`, `tests/ui/ClipboardLargeTests.cpp`
- **Depends:** M2.10, M1.34
- **Reqs:** R1.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ClipboardLarge|PrimarySelection"`
- **Done when:** `LazyMimeData : QMimeData` overrides `retrieveData` and generates a requested flavour on demand from an immutable `Snapshot` (so later edits don't alter the clipboard content) with a size cap per text flavour (text flavours > 64 MiB are not offered; `application/x-hnxhex-bytes` and `application/octet-stream` always are); measured copy of 1 GiB allocates ≤ 64 MiB; if a read of a huge flavour would block the GUI thread (> 33 ms) the service instead offers only `text/uri-list` pointing at a file lazily created in `$XDG_RUNTIME_DIR/hnxhex/clip/` (`O_TMPFILE` + `linkat`, removed on `QClipboard::dataChanged` ownership loss) — documented fallback; primary selection uses `QClipboard::Selection` (qtwayland `zwp_primary_selection_device_manager_v1` / `gtk_primary_selection`) with the hex-string flavour for ranges ≤ 1 MiB, middle-click pastes at the click position; when `QClipboard::supportsSelection()` is false the feature is silently off; paste of > 64 MiB streams from the source `QMimeData` through `QIODevice` with progress.

#### M2.12 — Drag-and-drop of bytes between tabs and apps
- **Goal:** Drag a selection out of the hex view and drop it on another tab, window or application; drop into the hex view inserts or overwrites.
- **Files:** `src/ui/hexview/HexViewDnd.cpp`, `src/ui/hexview/HexViewDnd.hpp`, `src/ui/main/TabManager.cpp`, `src/ui/main/DropHandler.cpp`, `tests/ui/DndBytesTests.cpp`
- **Depends:** M2.11, M2.02
- **Reqs:** R1.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "DndBytes"`
- **Done when:** a press-and-drag on an existing selection starts `QDrag` with `LazyMimeData` (flavours: `application/x-hnxhex-bytes`, `text/plain` hex string for ≤ 1 MiB, `text/uri-list` for > 256 MiB via the clip-file fallback); drop in `HexView` shows a caret indicator, default action Move within the same document (erase + insert, one undo step), Copy with `Ctrl` (insert), `Shift` = overwrite; hovering a tab for 600 ms activates it (spring-loaded tab); dropping into another app as text works in a `weston` test with a second Qt client and with `wl-clipboard`-style `wl_data_offer` inspection; Wayland DnD uses `wl_data_device` icon surfaces via Qt (no global coordinates); drops of `text/uri-list` files still open tabs (M1.42 behaviour retained).

#### M2.13 — `IcuCodec`: multi-byte legacy encodings
- **Goal:** Shift-JIS, EUC-JP, EUC-KR, Big5 and GB18030 (plus any ICU-supported converter by name) decode into correct `CellGlyph` runs.
- **Files:** `src/core/text/IcuCodec.hpp`, `src/core/text/IcuCodec.cpp`, `src/core/text/CodecRegistry.cpp`, `tests/unit/text/IcuCodecTests.cpp`, `tests/fuzz/fuzz_icu_codec.cpp`
- **Depends:** M1.12, M0.08
- **Reqs:** R2.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "IcuCodec|TextColumnMultiByte"`; `ctest --preset fuzz -R FuzzIcuCodec`
- **Done when:** `IcuCodec` wraps `ucnv_open` + `ucnv_toUnicode` with `UCNV_TO_U_CALLBACK_STOP` to detect invalid bytes and per-byte index mapping via `ucnv_toUnicode` offsets (lead/continuation/invalid per source byte); `resync(offsetHint)` re-synchronises from up to 8 bytes of left context (ISO-2022 stateful converters are exposed with a "decode from file start only" flag); `encode` supports the Inspector and text-column typing and text search; a thread-local converter pool avoids `ucnv_open` per call; `CodecRegistry` lists the five required codecs plus a "More encodings…" list generated from `ucnv_countAvailable`; tests compare ≥ 1 000 sample strings per codec to ICU conversion and assert every input byte yields exactly one `CellGlyph`; fuzz target covers random bytes in every codec.

#### M2.14 — `WildcardPattern`: hex search with wildcards
- **Goal:** Hex patterns with `??`, nibble wildcards (`4?`, `?A`) and masks searched at SIMD speed on their literal runs.
- **Files:** `src/core/search/WildcardPattern.hpp`, `src/core/search/WildcardPattern.cpp`, `src/core/search/QueryCompiler.cpp`, `tests/unit/search/WildcardTests.cpp`, `tests/property/search/WildcardProperty.cpp`
- **Depends:** M1.14, M1.15
- **Reqs:** R4.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Wildcard"`
- **Done when:** `4D 5A ?? ?? 50 45` compiles to `{literalRuns[], masks[], gaps}`; the engine selects the longest literal run (≥ 2 bytes) as a `LiteralSearcher` prefilter then verifies the full masked pattern; patterns with no literal run of ≥ 2 bytes fall back to a masked SIMD compare (AVX2 `pcmpeqb` + mask); alternation `(AA|BB)` on single bytes and bounded gaps `[0-4]` are supported and documented; invalid patterns report the character column; property test vs brute force on random data incl. matches at chunk edges.

#### M2.15 — `RegexSearcher`: PCRE2 over bytes
- **Goal:** Regex search on binary data in PCRE2 byte mode with JIT, a configurable chunk overlap and safe resource limits.
- **Files:** `src/core/search/RegexSearcher.hpp`, `src/core/search/RegexSearcher.cpp`, `cmake/HnxDeps.cmake`, `tests/unit/search/RegexSearcherTests.cpp`, `tests/fuzz/fuzz_regex_search.cpp`
- **Depends:** M1.16
- **Reqs:** R4.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "RegexSearcher"`; `ctest --preset fuzz -R FuzzRegexSearch`
- **Done when:** PCRE2 ≥ 10.42 (Arch `pcre2`) compiled in non-UTF 8-bit mode (`PCRE2_DOTALL` default, `(?s)`; byte escapes `\xHH` supported), JIT enabled when available with automatic interpreter fallback; the chunk overlap defaults to 64 KiB (settable 4 KiB–16 MiB) and a match longer than the overlap is reported as `MatchTooLong` rather than silently missed; limits: `pcre2_set_match_limit`, `depth limit`, `heap limit` (default 64 MiB), per-chunk time cap 2 s; patterns are compiled once and shared across worker threads (`pcre2_match_data` per thread); a "regex over decoded text (UTF-8)" option is explicitly out of scope; tests include anchors, lookahead, backrefs, catastrophic-backtracking patterns terminating via limits, matches straddling chunk edges.

#### M2.16 — Replace and Replace All
- **Goal:** Replace the current match or all matches (hex, text, value, wildcard, regex) with same-length overwrite or length-changing replacement as one undo step.
- **Files:** `src/core/search/ReplaceJob.hpp`, `src/core/search/ReplaceJob.cpp`, `src/ui/dialogs/FindReplaceDialog.cpp`, `src/ui/main/SearchController.cpp`, `tests/unit/search/ReplaceJobTests.cpp`, `tests/ui/ReplaceDialogTests.cpp`
- **Depends:** M2.14, M2.15, M2.04
- **Reqs:** R4.2, R3.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ReplaceJob|ReplaceDialog|ReplaceAll"`
- **Done when:** `Ctrl+H` opens the Replace tab; Replace advances to the next match, Replace All computes all hits via `SearchJob`, then applies edits in descending offset order inside one `beginGroup/endGroup` so earlier offsets stay valid; replacement forms: hex bytes, text in the selected codec, and regex templates with `$1`/`\1` expanded to *bytes* and `\xHH` escapes; same-length → `Overwrite`, otherwise erase+insert; progress and cancel (before commit nothing changes; after commit the whole replacement is one undo step); read-only documents disable the tab; replace of 100 000 hits completes with UI gap ≤ 33 ms (commit is chunked on the scheduler, final root swap is O(1)); count reported in the status bar.

#### M2.17 — Search Results panel (find-all, live)
- **Goal:** Dockable list of all hits with previews that fills live while the search runs.
- **Files:** `src/ui/docks/searchresults/SearchResultsPanel.hpp`, `src/ui/docks/searchresults/SearchResultsPanel.cpp`, `src/ui/docks/searchresults/HitTableModel.hpp`, `src/ui/docks/searchresults/HitTableModel.cpp`, `src/ui/dialogs/FindReplaceDialog.cpp`, `tests/ui/SearchResultsTests.cpp`
- **Depends:** M2.16, M1.38, M2.01
- **Reqs:** R4.2, R4.3, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "SearchResults"`
- **Done when:** "Find All" (`Ctrl+Shift+F`) opens View → Search Results and streams `HitSink` batches into a virtualised `QAbstractTableModel` (columns: #, Offset (current base), Length, Match (hex), Text preview in the active codec with ±16 bytes of context, Tag); only visible rows fetch previews (cache of 256 rows); up to 1 M hits stored at 16 B each, then "count only" with a banner; double-click or Enter jumps (recorded in `NavHistory` after M2.20), `Alt+Down/Up` next/prev hit; "Select all hits" converts the hits to a multi-selection; "Export…" writes CSV; results are tagged stale after edits with a re-run button; multiple result tabs (pin) supported; clear/close with Cancel for a running search.

#### M2.18 — `.hnxproj` sidecar: `ProjectFile`, `Bookmark`, `Annotation`, `TargetIdentity`
- **Goal:** Persist bookmarks and range annotations in a JSON sidecar next to the target (or under `$XDG_DATA_HOME`), never inside the target.
- **Files:** `src/core/project/ProjectFile.hpp`, `src/core/project/ProjectFile.cpp`, `src/core/project/Bookmark.hpp`, `src/core/project/Annotation.hpp`, `src/core/project/TargetIdentity.hpp`, `src/core/project/TargetIdentity.cpp`, `schemas/hnxproj.schema.json`, `tests/unit/project/ProjectFileTests.cpp`, `tests/fuzz/fuzz_project_load.cpp`
- **Depends:** M1.08, M0.08
- **Reqs:** R4.4, D5
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ProjectFile|ProjectSchema"`; `ctest --preset fuzz -R FuzzProjectLoad`
- **Done when:** JSON schema (draft-07) `{version:1, target:{kind, path, size, mtime, idHash}, bookmarks[{id, name, offset, colour, comment}], annotations[{id, name, range:{off,len}, colour, comment, type}], view:{rowWidth, encoding, groupSize}, format:{id?}}` with `additionalProperties` allowed under `x-*` keys and unknown keys preserved on rewrite; location rule per D5: `<file>.hnxproj` when the directory is writable and the file is not on a read-only mount, else `$XDG_DATA_HOME/hnxhex/projects/<sha256(canonical-identity)>.hnxproj`; both locations are checked at open (adjacent wins); writes are debounced (500 ms) and atomic (temp + rename); a lock-free in-memory model with change events; corrupt file → renamed `.hnxproj.broken` and a non-fatal warning; JSON parsed with `nlohmann_json` (added to `cmake/deps.lock.cmake`); fuzz target feeds arbitrary JSON.

#### M2.19 — Bookmarks & Annotations panel and overlay
- **Goal:** Create, edit, list and jump to bookmarks and range annotations; draw them in the hex view.
- **Files:** `src/ui/docks/bookmarks/BookmarksPanel.hpp`, `src/ui/docks/bookmarks/BookmarksPanel.cpp`, `src/ui/docks/bookmarks/BookmarkModel.cpp`, `src/ui/dialogs/AnnotationDialog.cpp`, `src/ui/hexview/AnnotationOverlay.cpp`, `tests/ui/BookmarksPanelTests.cpp`
- **Depends:** M2.18, M1.38, M1.30
- **Reqs:** R4.4, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "BookmarksPanel"`
- **Done when:** `Ctrl+B` toggles a bookmark at the cursor, `Ctrl+Shift+B` opens the "Annotate Selection…" dialog (name, colour from a 12-colour palette + custom, comment, type: note/structure/code/data/string/padding/custom); the panel table (Name | Offset | Length | Type | Comment | Colour) supports inline edit, sort, filter, delete, multi-select, import/export JSON, jump on double-click; hex view draws annotations as 25 %-alpha tinted backgrounds plus a 1-px bottom rule for bookmarks and tooltips with the comment; annotations overlap handled by nesting order (smaller on top); changes write through `ProjectFile` and update the minimap layer provider (M2.28); edits to the document re-base bookmark offsets through `DocumentChanged`.

#### M2.20 — Go To extensions (bookmarks, `sector:`) and navigation history
- **Goal:** Go To resolves bookmark names and `sector:N`; Alt+Left/Right walks a back/forward history.
- **Files:** `src/core/expr/GotoResolver.cpp`, `src/core/expr/GotoResolver.hpp`, `src/core/doc/NavHistory.hpp`, `src/core/doc/NavHistory.cpp`, `src/ui/main/NavController.cpp`, `src/ui/dialogs/GotoDialog.cpp`, `tests/unit/expr/GotoResolverM2Tests.cpp`, `tests/unit/doc/NavHistoryTests.cpp`
- **Depends:** M2.18, M1.35, M1.13
- **Reqs:** R4.1, R4.5
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "GotoResolver|NavHistory"`
- **Done when:** identifiers resolve through the `SymbolResolver` hook to `bm.<name>` and `ann.<name>.start/.end/.len`; the `sector:N` syntax evaluates `N * logicalSector` (default 512 for files, setting "assumed sector size"; devices override from `ByteSource::caps().logicalSector` in M5) and composes (`sector:2048 + 0x10`); the dialog auto-completes bookmark names; `NavHistory` is a bounded (1 000) list of `{doc, offset, selection}` pushed on Go To, find hit/Results jump, bookmark jump, and cursor moves > 1 page (deduplicated within ±1 page of the last entry); `Alt+Left/Right` and toolbar back/forward buttons navigate; history is per window and survives tab switches; entries re-base across edits; tests cover truncation of the forward list on a new jump.

#### M2.21 — Relative offset column
- **Goal:** The offset column can show offsets relative to a bookmark or the selection start, switchable by clicking the column header.
- **Files:** `src/ui/hexview/ViewLayout.cpp`, `src/ui/hexview/LayoutOptions.hpp`, `src/ui/hexview/OffsetHeaderMenu.cpp`, `src/ui/main/StatusBar.cpp`, `tests/unit/ui/RelativeOffsetTests.cpp`
- **Depends:** M2.18, M1.32
- **Reqs:** R2.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "RelativeOffsets"`
- **Done when:** `OffsetMode{Absolute, RelativeToBookmark(id), RelativeToSelection, RelativeToAnchor(u64)}`; relative values render signed (`+0x10`, `-0x20`) in the current base with the configured digit count; clicking the offset column header opens a menu (Absolute / Relative to selection start / Relative to bookmark ▸ list / Relative to cursor) and plain click cycles Absolute → selection-relative; the status bar shows both absolute and relative offsets while relative mode is on; mode persists per document in the sidecar `view` block; layout cost unchanged (≤ 0.2 ms per frame).

#### M2.22 — Command palette
- **Goal:** `Ctrl+Shift+P` fuzzy-searches every registered action and runs it.
- **Files:** `src/ui/actions/CommandPalette.hpp`, `src/ui/actions/CommandPalette.cpp`, `src/ui/actions/FuzzyMatcher.hpp`, `src/ui/actions/FuzzyMatcher.cpp`, `tests/ui/CommandPaletteTests.cpp`, `tests/unit/ui/FuzzyMatcherTests.cpp`
- **Depends:** M1.20, M2.20
- **Reqs:** R4.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "CommandPalette|FuzzyMatcher"`
- **Done when:** a centred overlay (a `QDialog` positioned by the compositor relative to the parent; no global coordinates) lists actions with text, menu path, current shortcut and a disabled reason ("Planned for M5", "Needs a selection"); the matcher is a subsequence scorer with word-boundary/camel/acronym bonuses over text + keywords + menu path + id, recent actions first on empty query; prefixes: `:` evaluates a Go To expression, `@` lists bookmarks; Up/Down/Enter/Esc; opens in ≤ 50 ms with ≥ 250 actions registered; IME composition honoured; disabled actions are listed but non-runnable.

#### M2.23 — Shortcut rebinding editor and HxD default table
- **Goal:** Users can rebind any action; defaults follow HxD and are verified against a reference table.
- **Files:** `src/ui/dialogs/ShortcutEditor.hpp`, `src/ui/dialogs/ShortcutEditor.cpp`, `src/ui/actions/ShortcutMap.cpp`, `tests/ui/hxd_shortcuts.json`, `tests/ui/ShortcutEditorTests.cpp`, `docs/user/shortcuts.md`
- **Depends:** M2.22
- **Reqs:** R4.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ShortcutEditor|HxdShortcuts"`
- **Done when:** Tools → Keyboard Shortcuts… shows a searchable tree of all actions with `QKeySequenceEdit` capture (chords supported), live conflict detection with options Reassign / Keep both (for different contexts) / Cancel, Reset (one/all), per-action multiple bindings; overrides are stored as a diff in `$XDG_CONFIG_HOME/hnxhex/shortcuts.json`; `tests/ui/hxd_shortcuts.json` (HxD's documented defaults — `Ctrl+N/O/S`, `Ctrl+Shift+S`, `Ctrl+F`, `Ctrl+G`, `Ctrl+Z/Y`, … — transcribed from the HxD manual with a source line per entry; where HNxHex deliberately differs a `reason` field is recorded) is asserted against `ShortcutMap`; `docs/user/shortcuts.md` is generated from the registry by `hnxhex --dump-shortcuts-md`.

#### M2.24 — `ChangeWatcher`: external modification, reload and keep-my-edits
- **Goal:** Detect external modifications via inotify and offer reload or rebase-onto-new-bytes without losing edits.
- **Files:** `src/core/save/ChangeWatcher.hpp`, `src/core/save/ChangeWatcher.cpp`, `src/core/doc/Rebase.hpp`, `src/core/doc/Rebase.cpp`, `src/ui/dialogs/ExternalChangeDialog.cpp`, `tests/unit/save/ChangeWatcherTests.cpp`, `tests/unit/doc/RebaseTests.cpp`
- **Depends:** M1.10, M1.23, M2.18
- **Reqs:** R3.5
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ChangeWatcher|ExternalReload|Rebase"`
- **Done when:** one `inotify` fd per process (`IN_MODIFY|IN_ATTRIB|IN_CLOSE_WRITE|IN_DELETE_SELF|IN_MOVE_SELF` on the file and `IN_MOVED_TO|IN_CREATE` on its parent to catch rename-over saves by other editors), 250 ms debounce, events ignored while `SaveEngine` has an expected generation registered (own saves never prompt); sources without inotify (FUSE/network/`/proc`, devices) use a 2 s `fstat` poll of `generation()`; actions: **Reload** (discard edits, drop undo, keep cursor and bookmarks), **Keep my edits** (`Rebase::rebase(doc, newSource)`: pieces keep original offsets on the new bytes; if the file shrank, pieces referencing beyond the new EOF are dropped and reported with a count; if it grew, nothing is lost), **Ignore** (marks the tab "stale" with a banner and disables in-place save), **Compare** (disabled, "M7"); unmodified tabs auto-reload when "Reload unmodified files silently" is on (default on); deleted/moved target switches to "orphaned" state with Save As; tests cover grow/shrink/same-size, rename-over, delete, rapid double writes.

#### M2.25 — Edit History panel
- **Goal:** Show the undo history as a list of labelled states and jump to any of them.
- **Files:** `src/ui/docks/history/HistoryPanel.hpp`, `src/ui/docks/history/HistoryPanel.cpp`, `src/ui/docks/history/HistoryModel.cpp`, `src/core/edit/UndoStack.cpp`, `tests/ui/EditHistoryTests.cpp`
- **Depends:** M1.07, M1.38
- **Reqs:** R3.3, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "EditHistory"`
- **Done when:** `UndoStack` exposes `states()` (index, label like "Overwrite 4 bytes @ 0x1F0", timestamp, byte delta, retained bytes, save-point flag) and `jumpTo(index)` (root swap, ≤ 1 ms); the panel is a virtualised list (≥ 100 000 states without stall) with the current state highlighted, saved state marked, a "Memory used" footer (sum of `AddBuffer` bytes referenced), and a warning banner at ≥ 1 GiB with a "Clear history" action (confirm; keeps current content) ; labels come from `EditOp` descriptors; keyboard Up/Down jump; the redo tail is greyed; branching is explicitly not modelled (documented in the panel tooltip).

#### M2.26 — `GlyphAtlas` and RHI shaders
- **Goal:** GPU glyph atlas (A8 coverage, shelf-packed) and the instanced-quad pipeline shaders compiled via Qt Shader Tools.
- **Files:** `src/ui/hexview/GlyphAtlas.hpp`, `src/ui/hexview/GlyphAtlas.cpp`, `src/ui/hexview/shaders/cells.vert`, `src/ui/hexview/shaders/cells.frag`, `src/ui/hexview/shaders/rects.vert`, `src/ui/hexview/shaders/rects.frag`, `cmake/HnxShaders.cmake`, `tests/unit/ui/GlyphAtlasTests.cpp`
- **Depends:** M1.27
- **Reqs:** R10.3, D1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "GlyphAtlas"`; `qsb --version`
- **Done when:** `qt_add_shaders` compiles GLSL to `.qsb` (Vulkan SPIR-V, GLSL 150/ES 300, HLSL/MSL unused) at build time (Qt6 `ShaderTools`, `qsb` from `qt6-shadertools`); `GlyphAtlas` packs rasterised A8 glyphs (reuses `GlyphCache` rasterisation, keyed by `{cp, font, dpr}`) into 2048×2048 R8 pages — at most 2 pages (2 × 4 MiB) — with LRU page reset when full (frames render with a one-frame fallback to ascii subset), reports `uploadBytes`, never re-rasterises a resident glyph; shader inputs per instance: `{vec2 pos, vec4 uvRect, vec4 fg, vec4 bg}`; unit tests exercise packing, eviction and key stability without a GPU (pure CPU model `AtlasPacker`).

#### M2.27 — `RhiRenderer` (QRhiWidget), parity, benchmark and default switch
- **Goal:** GPU renderer producing pixel-parity output with `RasterRenderer`, meeting the 144 Hz budget, becoming the default with automatic fallback.
- **Files:** `src/ui/hexview/RhiRenderer.hpp`, `src/ui/hexview/RhiRenderer.cpp`, `src/ui/hexview/HexView.cpp`, `src/cli/bench/ScrollBench.cpp`, `tests/ui/RendererParityTests.cpp`, `tests/ui/golden/parity/*.png`
- **Depends:** M2.26, M1.29, M2.02
- **Reqs:** R10.3, D1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "RendererParity"`; `hnxhex-bench scroll --renderer rhi --scale 1.5 --size 2560x1440` and `--scale 2.0 --size 3840x2160`
- **Done when:** `HexView` hosts either the QPainter path or a `QRhiWidget` subclass (API order Vulkan → OpenGL ES 3 → OpenGL 3.3; `HNX_RHI` env forces one; `HNX_RENDERER=raster` forces raster); the renderer uploads one instance buffer per frame (≤ 12 000 cells at 4K) and draws background rects, then glyph quads, then selection/caret/overlay rects; Qt Quick-free; `QRhiWidget` composition on Wayland uses the compositor's subsurface/texture path with no readback; init failure (no GPU, headless CI) logs once and swaps in `RasterRenderer`; `RendererParity` renders 12 golden frames (default, selection, modified, byte-class off/on, annotations, multi-byte text, 125/150/175 % DPR) with Mesa software rasteriser (lavapipe/llvmpipe) and asserts SSIM ≥ 0.99 against `RasterRenderer`; benchmark budgets (p99 ≤ 6.9 ms at both resolutions) are recorded to `tests/bench/baseline/m2.json` on the reference GPU; the default flips to RHI only when parity passes (CI) and the bench passes (reference).

#### M2.28 — `MinimapScrollBar` data layers
- **Goal:** Scrollbar minimap showing modified regions, bookmarks/annotations and search hits for the whole document.
- **Files:** `src/ui/hexview/MinimapScrollBar.cpp`, `src/ui/hexview/MinimapModel.hpp`, `src/ui/hexview/MinimapModel.cpp`, `src/ui/hexview/LayerProvider.hpp`, `src/core/doc/BlockIndex.hpp`, `tests/ui/MinimapLayersTests.cpp`
- **Depends:** M1.28, M2.19, M2.17, M1.32
- **Reqs:** R2.11
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "MinimapLayers"`
- **Done when:** `LayerProvider{id, colourRole, fill(BlockBitmap&, Range viewRange)}` interface with three M2 providers (Modified from `Snapshot::modifiedRanges`, Bookmarks/Annotations from `ProjectFile`, Hits from the active `SearchJob` hit buckets); the block grid is `block = max(64 KiB, size / 1 M)` (≤ 1 M blocks, 128 KiB bitmap per layer); the bar paints layers as 1–3 px lanes beside the thumb, rebuilt incrementally (≤ 16 ms after an edit, ≤ 4 ms for a bookmark change); click or drag jumps to the clicked offset, hover shows the offset and layer summary tooltip; M4 adds entropy/class/region layers via the same interface; high-contrast outlines for the thumb.

#### M2.29 — Byte-class colouring
- **Goal:** hexyl-style colouring of bytes by class in both columns and exports.
- **Files:** `src/ui/hexview/ByteClass.hpp`, `src/ui/hexview/ByteClass.cpp`, `src/ui/hexview/RasterRenderer.cpp`, `src/ui/hexview/RhiRenderer.cpp`, `src/ui/theme/themes/default.json`, `src/ui/main/ViewOptionsController.cpp`, `tests/ui/ByteClassTests.cpp`
- **Depends:** M2.27, M1.32
- **Reqs:** R2.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ByteClass"`
- **Done when:** a 256-entry LUT classifies bytes as `Null` (0x00), `AsciiPrintable` (0x20–0x7E), `AsciiWhitespace` (0x09–0x0D, 0x20), `AsciiControl` (other < 0x20 and 0x7F), `HighBit` (0x80–0xFE) and `AllOnes` (0xFF) (hexyl classes + erased-flash class; 0x20 counts as printable *and* whitespace → whitespace); View → Byte-class colouring toggles it (default off), a legend popup shows the classes; theme roles `byte.class.null|print|ws|ctrl|high|ff` with light/dark values and a colour-blind-safe alternative palette (Okabe–Ito); both renderers use the LUT without per-cell branching on the render path; the colour flows into `ColourSource` for HTML/RTF export; precedence: selection > modified > annotation > byte-class.

#### M2.30 — Layout presets per mode and session restore
- **Goal:** Save and restore dock layouts per mode, ship the `edit` preset, and restore the previous session.
- **Files:** `src/ui/main/LayoutManager.hpp`, `src/ui/main/LayoutManager.cpp`, `src/ui/main/presets/edit.json`, `src/ui/main/SessionManager.hpp`, `src/ui/main/SessionManager.cpp`, `src/ui/main/DockManager.cpp`, `tests/ui/LayoutPresetsTests.cpp`, `tests/ui/SessionRestoreTests.cpp`
- **Depends:** M1.38, M2.19, M2.25, M2.17
- **Reqs:** R2.12, D5
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "LayoutPresets|SessionRestore"`
- **Done when:** `LayoutManager` keeps one layout per mode (`edit`, `disk`, `memory`; `disk`/`memory` resolve to `edit` until M5/M6 ship their presets) in `$XDG_CONFIG_HOME/hnxhex/layouts/<mode>.json` using KDDockWidgets `LayoutSaver`, saves on layout change (debounced) and on exit, validates the JSON (corrupt → preset), and View → Layout offers Save as default for this mode, Reset to preset, and Lock layout; the shipped `edit` preset docks Inspector right, Search Results and Bookmarks bottom (hidden), History right tab; `SessionManager` writes `$XDG_STATE_HOME/hnxhex/session.json` (D5) with open targets (path/identity), per-tab cursor, scroll row, selection, encoding, row width and window size (no position — Wayland) and restores it at start when "Restore previous session" is on (default on; unsaved modifications are never persisted — a warning is shown on exit instead); missing files are skipped with a toast.

#### M2.31 — Tab detach and move between windows
- **Goal:** Detach a tab into a new window and drag tabs between windows without relying on global coordinates.
- **Files:** `src/ui/main/TabManager.cpp`, `src/ui/main/WindowManager.hpp`, `src/ui/main/WindowManager.cpp`, `src/ui/main/MainWindow.cpp`, `src/ui/main/TabDragMime.hpp`, `tests/ui/TabDetachTests.cpp`
- **Depends:** M1.23, M2.12, M2.30
- **Reqs:** R2.3, R1.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "TabDetach"`
- **Done when:** dragging a tab starts a `QDrag` with mime `application/x-hnxhex-tab` (payload: process id, `DocumentId`); a drop on another window's tab bar moves the `Document` (ownership transfer within the process, view state retained); a drag that ends with no accepting target (`Qt::IgnoreAction`) opens a new `MainWindow` — placed by the compositor — containing the tab; Tab context menu and Window menu "Move Tab to New Window" do the same without drag; closing the last tab of a secondary window closes it; the new window gets the `edit` layout; quitting prompts once for all windows' unsaved documents; no code path calls `QWindow::setPosition`/`move` on top-levels (guard test from M1.40 extended); cross-process drops are rejected with a status-bar message.

#### M2.32 — Single instance: `org.freedesktop.Application` + xdg-activation
- **Goal:** Launching `hnxhex FILE` while an instance is running opens the file in it and brings its window to the front with a valid activation token.
- **Files:** `src/ui/app/SingleInstance.hpp`, `src/ui/app/SingleInstance.cpp`, `src/ui/app/Application.cpp`, `src/ui/app/CommandLine.cpp`, `packaging/desktop/io.github.hydranix.HNxHex.desktop`, `tests/ui/SingleInstanceTests.cpp`
- **Depends:** M2.31, M1.42
- **Reqs:** R1.5
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "SingleInstance"`
- **Done when:** the app owns the session-bus name `io.github.hydranix.HNxHex` and exports the `org.freedesktop.Application` interface (`Activate(a{sv})`, `Open(as uris, a{sv})`, `ActivateAction`) at `/io/github/hydranix/HNxHex`; a second process forwards its arguments with `platform_data{"activation-token": $XDG_ACTIVATION_TOKEN (or "desktop-startup-id")}` and exits; the first instance calls `QWindow::requestActivate()` after setting the token through qtwayland's xdg-activation support (`QPlatformNativeInterface`/`QGuiApplication` token handling) so KWin/Mutter/Sway raise instead of flashing the taskbar; `--new-instance` bypasses; the `.desktop` file declares `DBusActivatable=true` and `MimeType=application/octet-stream;` ; works inside Flatpak (bus name allowed via `--own-name=io.github.hydranix.HNxHex`); test runs two processes under `dbus-run-session` and weston and asserts the file opened in the first within 200 ms.

#### M2.33 — Tools: split/join files and secure wipe
- **Goal:** HxD-style file split and join and an in-place secure wipe of a selection (with confirmation), implemented as cancellable background jobs.
- **Files:** `src/core/save/SplitJoin.hpp`, `src/core/save/SplitJoin.cpp`, `src/core/save/Wipe.hpp`, `src/core/save/Wipe.cpp`, `src/ui/dialogs/SplitJoinDialog.cpp`, `src/ui/dialogs/WipeDialog.cpp`, `tests/unit/save/SplitJoinTests.cpp`
- **Depends:** M2.04, M1.10
- **Reqs:** R3.8, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "SplitJoin|Wipe"`
- **Done when:** Split cuts the active document (or selection) into N parts of a chosen size (`name.001`, `.002`…, or by count) by streaming from the snapshot; Join concatenates selected parts in natural-sort order into a new document/file, optionally verifying a checksum file when one exists; Wipe overwrites the selection with zeros / 0xFF / random (1–35 passes selectable, default 1) through the normal edit pipeline with a destructive-action confirmation that explains SSD/journalling limits (a wipe changes the document; on-disk erasure is not guaranteed on SSD/CoW filesystems and the dialog says so); all three are cancellable with a clean result (Split/Join leave no partial files; Wipe commits all-or-nothing); tests cover exact-size parts, zero-length selection and a part-boundary edge.

### M3 — Format engine & CLI (v0.3.0)

**Goal:** Make HNxHex understand what bytes *are*: a declarative YAML format system (strict subset, Kaitai-like semantics, HXE expressions) with a lazy parse engine, a sandboxed Lua 5.4 escape hatch, discovery with hot reload and a trust model for project-local definitions, magic-based auto-apply, a Structure panel with edit-through, format-structure colouring and Go To field paths, a headless `hnxhex-fmt` CLI with golden tests, authoring documentation written for LLM agents, a `.ksy` importer, and the first twelve shipped formats (batch A). After M3 an AI agent can add a format in one file, validate and test it from the CLI, and ship it without touching C++ (R8.9).

**Scope:**
- `hnxformat` library: schema model, YAML loader (strict subset, line/column error marks), `schemas/hnxfmt.schema.json` (draft-07), semantic validation, HXE extensions (field paths, `_root`, `_parent`, `_io`, string/array methods, enum literals, `crc32`/`adler32`), lazy `Parser` (seq, user types with parameters, instances, repeat, switch, bitfields, enums, flags, strings, pointers, computed values, validation, substreams), `process:` transforms with the `hnx::transform::Codec` interface and a zlib codec only.
- Lua 5.4 sandbox (`LuaSandbox`, memory cap, instruction budget, whitelisted libraries) and the `hnx.*` API v1 with bytecode-free `ScriptCache`.
- `FormatRegistry` (built-in, system, user, project-local paths; precedence; inotify hot reload; trust prompt), `MagicIndex` + `Detector`, auto-apply on open with manual override.
- UI: Structure panel (lazy tree, values, offsets, click-to-select both ways, edit-through), structure colouring in both renderers with legend, Go To field paths and named interesting offsets.
- `hnxhex-fmt`: `validate`, `parse`, `detect`, `test`, `schema`, `list`, `import-ksy`; error format `path.to.field @ 0x1F4: message`; CTest golden driver.
- Docs: `docs/formats/AUTHORING.md`, `docs/formats/REFERENCE.md`, `formats/_template.hnxfmt.yaml`, the `AGENTS.md` "Format authoring" section, doc-example validation tool.
- `KsyImporter` (`.ksy` → `.hnxfmt.yaml`) with licence capture, pinned `fetch_ksy.py`, 010/ImHex compatibility evaluation note.
- Format batch A (CC0-1.0 definitions with golden tests): PNG, BMP, GIF, JPEG/JFIF/EXIF, ZIP (+ZIP64), gzip, tar, ELF core, PE/COFF core (DOS, Rich, NT, data directories, sections, imports, exports), RIFF/WAV, SQLite header, Intel HEX.
- Fuzz targets for the loader, HXE, engine, Lua sandbox and importer.

**Out of scope:**
- Custom view API (`views:`), format batch B, ELF symbols/dynamic/notes, PE resources/relocations/TLS/debug/.NET, SQLite pages/B-tree, detector expansion → M8. Classifier use of formats for structural validation → M4. Disk/filesystem/container definitions → M5.
- Codecs other than zlib (zstd, lz4, xz, bzip2, brotli): a format using them gets the engine error `codec 'zstd' not available (arrives in M4)`; full codecs land in M4 (R3.9).
- Native C++ plugins, 010 Binary Template or ImHex Pattern Language *import* (only an evaluation note; see M3.26), YARA → M7/M9.

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M3-01` Loader and schema: every `formats/**/*.hnxfmt.yaml` and every doc example validates against `schemas/hnxfmt.schema.json` (draft-07, via `json-schema-validator` 2.4 and `ajv`-compatible) plus semantic checks (unknown types/enums/params, cyclic type references, undefined fields in expressions); YAML features outside the strict subset (anchors, aliases, merge keys, tags, multi-document, duplicate keys) are rejected with `file:line:col`. Verified by `ctest -R "FormatLoader|SchemaValidate|StrictYaml"`.
2. `AC-M3-02` HXE: ≥ 250 expression test cases incl. field paths, ternary, enum literals, 64-bit edge values, string/array methods and error columns; the HXE fuzz target runs 10 min clean. Verified by `ctest -R "Hxe"` and `ctest --preset fuzz -R FuzzHxe`.
3. `AC-M3-03` Lazy engine: parsing a synthetic 4 GiB ZIP64 with 1 000 000 entries expands the root in ≤ 50 ms, never materialises more than 200 000 nodes per document (LRU subtree eviction, re-expansion yields identical output) and stays within +64 MiB RSS; truncated/corrupt inputs yield a partial tree with an error node naming path and offset instead of aborting. Verified by `ctest -R "EngineLazy|NodeCap|PartialTree"` and `hnxhex-bench parse`.
4. `AC-M3-04` Lua sandbox: scripts cannot reach `io`, `os`, `package`, `debug`, `require`, `dofile`, `loadfile`, `load` with binary chunks, `string.dump`, `collectgarbage`; infinite loops end at the instruction budget (default 50 M instructions), memory bombs at the allocator cap (default 16 MiB), pathological `string.find` patterns are bounded by pattern/subject caps; errors report `script:line` and the owning field path. Verified by `ctest -R "LuaSandbox|LuaEscape"` (≥ 60 escape attempts) and the Lua fuzz target.
5. `AC-M3-05` Registry: discovery order and precedence (project-local > user > system > built-in) hold; saving a definition triggers a reload within ≤ 500 ms; a broken edit keeps the last good definition and reports `file:line:col`; definitions from an untrusted project folder run declaratively but with scripts disabled until the trust prompt is accepted. Verified by `ctest -R "FormatRegistry|HotReload|FormatTrust"`.
6. `AC-M3-06` Detection: each batch-A sample is detected top-1 correctly (`hnxhex-fmt detect`), 200 non-matching files (random, text, other formats) produce no false positive above the auto-apply threshold (0.8), and detect on the first 128 KiB + last 64 KiB costs ≤ 5 ms per file. Verified by `ctest -R "MagicIndex|Detector"`.
7. `AC-M3-07` UI: opening a PNG auto-applies the format ≤ 100 ms after the first page paints (never delaying it), the Structure panel mirrors the cursor and selection both ways, editing `ihdr.width` through the tree rewrites 4 bytes as one undo step, structure colouring matches tree swatches in both renderers, and Go To accepts `png.ihdr.width`, `value(png.ihdr.width)` and named offsets. Verified by `ctest -R "StructurePanel|StructureEdit|StructureColour|GotoFieldPath|AutoApply"`.
8. `AC-M3-08` CLI: `hnxhex-fmt validate|parse|detect|test|schema|list|import-ksy` behave as specified with stable JSON output, exit codes 0 ok / 1 mismatch or invalid / 2 usage, and the exact error text `path.to.field @ 0x1F4: message` (hex offset, no padding). Verified by `ctest -R "HnxhexFmt"` (golden CLI transcripts under `tests/golden/cli/`).
9. `AC-M3-09` Golden coverage: each of the 12 batch-A formats ships ≥ 2 samples (typical + edge/truncated) with `.expected.json`; `ctest -L golden` runs them all via `hnxhex-fmt test`; sample provenance is recorded in `tests/samples/PROVENANCE.md` and each sample is ≤ 64 KiB. Verified by `ctest -L golden` (≥ 12 formats, ≥ 24 samples).
10. `AC-M3-10` Authoring docs: every fenced `hnxfmt` example in `AUTHORING.md` and `REFERENCE.md` passes `hnxhex-fmt validate`; `formats/_template.hnxfmt.yaml` validates and passes `hnxhex-fmt test`; an agent following only `AUTHORING.md` adds a small fresh format (recorded in `docs/formats/dry-run.md`) with no C++ change. Verified by `python3 tools/check_doc_examples.py` (CI job `docs`) and the recorded dry run.
11. `AC-M3-11` `.ksy` import: ≥ 10 pinned formats from `kaitai_struct_formats` (incl. `png`, `gif`, `bmp`, `zip`, `gzip`, `elf`, `wav`, `sqlite3`, `jpeg`, `tar`-like) import into definitions that pass `validate`; unsupported constructs are listed in the report and marked `x-ksy-unsupported`, never silently dropped; `meta.license` is captured as SPDX in `license:`, imports without a known licence are refused unless `--license <SPDX>` is given. Verified by `ctest -R "KsyImporter|ImportKsyCli"`.
12. `AC-M3-12` Fuzzing: `fuzz_format_loader`, `fuzz_hxe`, `fuzz_format_engine` (every batch-A definition × random/mutated samples), `fuzz_lua_sandbox`, `fuzz_ksy_import` each run 10 min with ASan+UBSan and zero crashes/timeouts (> 1 s per input) in the nightly job and 10 s in PR smoke. Verified by `ctest --preset fuzz -R "Fuzz(FormatLoader|Hxe|FormatEngine|LuaSandbox|KsyImport)"`.
13. `AC-M3-13` Performance and bounds: auto-detect + root parse of a 1 MiB PE ≤ 20 ms; node materialisation cap 200 000/doc; Lua per-call overhead ≤ 20 µs for a trivial function (1 M calls ≤ 20 s budget); registry reload of 200 definitions ≤ 300 ms. Verified by `hnxhex-bench parse|detect|registry`.

**Tasks:**

#### M3.01 — Format model: `FormatDef`, `TypeDef`, `FieldDef`
- **Goal:** In-memory representation of a format definition independent of YAML, with stable ids and source positions.
- **Files:** `src/format/schema/Model.hpp`, `src/format/schema/SourcePos.hpp`, `src/format/schema/Model.cpp`, `tests/unit/format/ModelTests.cpp`, `src/format/CMakeLists.txt`
- **Depends:** M0.04
- **Reqs:** R8.1, D3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "FormatModel"`
- **Done when:** `FormatDef{id, name, description, license(SPDX), category, mime[], extensions[], endian default, encoding default, magic[], detectPriority, types{}, seq[], instances{}, enums{}, params, offsets[named interesting offsets], display{colours, hints}, scripts[]}`, `TypeDef`, `FieldDef{name, type|switch, size/size-eos/terminator/consume/include, repeat{expr|eos|until|count}, if, enum, flags/bitfield spec, pos, value, process, valid[], doc, display}`, `EnumDef`, `FlagsDef`, `BitfieldDef` mirror the plan §6 schema keys; every node carries `SourcePos{file, line, col}` for error marks; expressions are stored pre-parsed (`ExprHandle` from `src/core/expr`); the model is immutable after load and shared via `shared_ptr<const FormatDef>`; no YAML or Qt includes in the header.

#### M3.02 — YAML `Loader`: strict subset, error marks
- **Goal:** yaml-cpp → `FormatDef` loader that enforces the strict YAML subset and reports `file:line:col` for every problem.
- **Files:** `src/format/schema/Loader.hpp`, `src/format/schema/Loader.cpp`, `src/format/schema/StrictYaml.hpp`, `src/format/schema/StrictYaml.cpp`, `cmake/HnxDeps.cmake`, `tests/unit/format/LoaderTests.cpp`, `tests/unit/format/StrictYamlTests.cpp`
- **Depends:** M3.01, M1.13
- **Reqs:** R8.1, R8.10, D3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "FormatLoader|StrictYaml"`
- **Done when:** yaml-cpp ≥ 0.8 (Arch `yaml-cpp`; vendored fallback pinned) is the parser; `StrictYaml` rejects anchors/aliases (`&`, `*`), merge keys (`<<`), custom tags (`!!`/`!`), multi-document streams, duplicate mapping keys, non-string keys and non-core-schema scalars (only YAML 1.2 core types: `0o17` octal, `0x` hex, `1_000` rejected with the hint to use plain digits); the "Norway problem" is avoided by treating `no/yes/on/off/y/n` as strings and requiring `true/false` booleans; loader maps keys with did-you-mean suggestions (`seq` for `sequence`, Levenshtein ≤ 2); every `Error` carries `file`, `line`, `col` and the YAML path; max input 4 MiB, depth ≤ 64, node count ≤ 200 000; ≥ 80 negative tests.

#### M3.03 — `schemas/hnxfmt.schema.json` (JSON Schema draft-07)
- **Goal:** Machine-readable schema for format files so editors (yaml-language-server) and agents can validate.
- **Files:** `schemas/hnxfmt.schema.json`, `schemas/hnxdet.schema.json`, `tests/unit/format/SchemaFileTests.cpp`, `tests/golden/schema/valid/*.yaml`, `tests/golden/schema/invalid/*.yaml`, `tools/validate_schema_examples.py`
- **Depends:** M3.01
- **Reqs:** R8.7, D3
- **Checks:** `python3 tools/validate_schema_examples.py`; `cmake --build --preset dev && ctest --preset dev -R "SchemaFile"`
- **Done when:** schema is draft-07 (`$schema: http://json-schema.org/draft-07/schema#`, the newest draft supported by `json-schema-validator` 2.4 and yaml-language-server), covers every key of the plan §6 format file with `description` and `examples` on each property (these descriptions feed `REFERENCE.md` in M3.23), uses `definitions` + `$ref` (no `$dynamicRef`), `additionalProperties: false` except under `x-*` extension keys, `oneOf` for field size/terminator forms; `hnxdet.schema.json` is added as a stub (detectors arrive in M4/M8) with the shared `magic` definition; ≥ 40 valid and ≥ 60 invalid fixtures are checked both with the C++ validator (`nlohmann::json_schema`) and with the Python `jsonschema` package in `validate_schema_examples.py`; the schema is served by `hnxhex-fmt schema` (M3.20) and carries a `$id` of `https://github.com/hydranix/HNxHex/schemas/hnxfmt.schema.json`.

#### M3.04 — Semantic validation: `Validate`
- **Goal:** Catch everything JSON Schema cannot: references, cycles, expression errors, size consistency.
- **Files:** `src/format/schema/Validate.hpp`, `src/format/schema/Validate.cpp`, `cmake/HnxDeps.cmake`, `tests/unit/format/ValidateTests.cpp`
- **Depends:** M3.02, M3.03
- **Reqs:** R8.7, R8.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "FormatValidate"`
- **Done when:** `Validate::run(FormatDef, SourceText) -> Diagnostics{severity, file, line, col, path, message, hint}` performs JSON Schema validation (`json-schema-validator` 2.4 + `nlohmann_json` ≥ 3.11, both added to `cmake/deps.lock.cmake`) on the loaded document and then semantic checks: unknown type/enum/param references (with did-you-mean), type cycles that can recurse without consuming bytes, `repeat: until` without progress, expressions that fail to parse (column reported), identifiers that match no field/instance/param/enum in scope, enum values outside the underlying integer width, duplicate field names, `switch-on` cases of mismatched type, magic rules with empty bytes or offsets beyond 2^40, `process` names not in the supported list, and licence missing (warning for in-repo files, error for `formats/**` CI policy); diagnostics are sorted and deduplicated; ≥ 70 tests.

#### M3.05 — HXE extensions: field paths, `_io`, methods, built-ins
- **Goal:** Extend the M1 HXE evaluator to the full format-expression language and make Go To field paths resolvable.
- **Files:** `src/core/expr/Evaluator.cpp`, `src/core/expr/Parser.cpp`, `src/core/expr/Value.hpp`, `src/core/expr/Builtins.hpp`, `src/core/expr/Builtins.cpp`, `src/core/expr/Scope.hpp`, `tests/unit/expr/HxeTests.cpp`, `tests/fuzz/fuzz_hxe.cpp`
- **Depends:** M1.13, M0.08
- **Reqs:** R4.1, R8.1, D3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Hxe"`; `ctest --preset fuzz -R FuzzHxe`
- **Done when:** `Value = variant<int64 (with unsigned flag), double, bool, string, bytes, EnumValue, NodeRef, Array>`; operators: arithmetic, bitwise, shifts, comparisons, `and`/`or`/`not`, ternary `?:`, `.` member access, `[]` indexing, `::` enum literals (`file_type::regular`), byte-array literals `[0x50, 0x4B]` and string escapes; scope names `_root`, `_parent`, `_io.pos`, `_io.size`, `_io.eof`, `_io.find(bytes, from, to)`, `_io.rfind(bytes, from, to)`, `_index`, `_`; methods `.to_i(base)`, `.to_s`, `.length`, `.size`, `.reverse`, `.first`, `.last`, `.min`, `.max`, `.substring(a,b)`, `.starts_with`, `.contains`, `.trim`; built-ins `crc32(bytes)`, `adler32(bytes)` (zlib-backed; replaced transparently by the M4 hash module), `byte_sum(bytes)`; arithmetic overflow, division by zero, index out of range and type errors are `Error`s with column and path; field paths (`a.b[3].c`) resolve through an injected `NodeResolver` (parse-engine tree) so `GotoResolver` can answer `pe.optional_header.address_of_entry_point` (M3.19); evaluation has a step cap (1 M steps) and depth cap (128); ≥ 250 cases + fuzz target `fuzz_hxe` (replaces the M1 `fuzz_hxe_parse`).

#### M3.06 — Parse engine I: `Stream`, `ParseNode`, primitives, strings, `seq`
- **Goal:** Byte/bit reader over a `Snapshot`, the lazy `ParseNode` tree, and parsing of primitive fields and strings in a `seq`.
- **Files:** `src/format/engine/Stream.hpp`, `src/format/engine/Stream.cpp`, `src/format/engine/Node.hpp`, `src/format/engine/Node.cpp`, `src/format/engine/Parser.hpp`, `src/format/engine/Parser.cpp`, `tests/unit/format/StreamTests.cpp`, `tests/unit/format/EnginePrimitiveTests.cpp`
- **Depends:** M3.01, M3.05, M1.07
- **Reqs:** R8.1, R8.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Stream|EnginePrimitive"`
- **Done when:** `Stream` reads `u1/u2/u4/u8`, `s1…s8`, `f4/f8` in `le`/`be`, bit-level `b1…b64` (LE/BE bit order like Kaitai), byte arrays, `size`, `size-eos`, `terminator` (+ `include`, `consume`, `eos-error`), `pad-right`, `strip`, encodings (ASCII, UTF-8, UTF-16LE/BE, Latin-1, plus any `CodecRegistry` id) through `hnx::Codec`; reads go through `Snapshot::read` with a 64 KiB read-ahead window and report out-of-range as `Error{offset}`; `ParseNode{name, typeName, range, value (lazy), children (lazy via expand()), parent, error?, flags}`; `Parser::parse(def, snapshot, opts)` returns a root node whose seq children are produced on first `expand()`; a failure in field *k* yields children `0…k-1` plus an error child naming `path @ offset` (partial tree); node ids are stable `(parentId, index)` so UI selection survives re-expansion; ≥ 100 tests incl. bit-order cases.

#### M3.07 — Parse engine II: types, parameters, `repeat`, `if`, `switch-on`, enums, flags, bitfields
- **Goal:** User-defined types with parameters and the control-flow features of the format language.
- **Files:** `src/format/engine/Parser.cpp`, `src/format/engine/TypeResolver.hpp`, `src/format/engine/TypeResolver.cpp`, `src/format/engine/Enums.cpp`, `tests/unit/format/EngineTypesTests.cpp`, `tests/unit/format/EngineControlTests.cpp`
- **Depends:** M3.06
- **Reqs:** R8.1, R8.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "EngineTypes|EngineControl"`
- **Done when:** `types` resolve with `params` (typed arguments passed as `type(arg1, arg2)`), type-level and switchable endianness (`endian: {switch-on: …, cases: {…}}` for TIFF `II`/`MM`), `repeat: expr|eos|until` with `repeat-expr`/`repeat-until` (access to `_` and `_index`), `if:` conditionals, `type: {switch-on: expr, cases: {…, _: default}}`, enums (`enum:` maps integers to names; unknown values kept and displayed as `unknown(0x..)`), `flags:` (named bit masks displayed as `A | B | 0x40`), `bitfield:` (named sub-bit fields with width and order) mapping to child nodes; repeat of > 1 M elements is lazy-chunked (children produced in pages of 1 000 on demand with `rangeIndex` lookup so the UI never materialises everything); protection against infinite recursion (depth ≤ 64) and non-progressing repeats (error); ≥ 120 tests.

#### M3.08 — Parse engine III: instances, pointers, computed values, validation, substreams
- **Goal:** Lazy `instances`, absolute/relative pointers, `value:` computed fields, `contents`, `valid`, alignment and sub-stream sizing with resource limits.
- **Files:** `src/format/engine/Instances.hpp`, `src/format/engine/Instances.cpp`, `src/format/engine/Parser.cpp`, `src/format/engine/Limits.hpp`, `tests/unit/format/EngineInstancesTests.cpp`, `tests/unit/format/EngineValidationTests.cpp`
- **Depends:** M3.07
- **Reqs:** R8.1, R8.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "EngineInstances|EngineValidation|NodeCap"`
- **Done when:** `instances` are parsed only when expanded or referenced (memoised per node), support `pos:` (absolute pointer expression, evaluated against the *root* stream unless `io:` selects another), `value:` (pure computed field), `size`, `if`, `repeat`; `contents:` (magic assertion of bytes/string), `valid:` (`eq`, `any-of`, `min`, `max`, `expr`) producing a *warning* node state (`valid=false`, message) unless `strict: true`, in which case an error; `align:` / `pad-right`; sub-streams (`size:` on a typed field parses the child type inside an isolated window so over-reads fail with the path); named interesting `offsets:` evaluated lazily and exposed via `Parser::namedOffsets()`; resource limits in `Limits`: node cap 200 000/doc with LRU eviction of materialised subtrees (evicted nodes re-expand deterministically), max depth 64, max total expression steps per parse 50 M, pointer-follow cap 10 000 per expansion, cycle detection on `pos:` revisits; documented behaviour on exceeding limits (error node, no abort); ≥ 120 tests including a 1 M-element repeat and a pointer cycle.

#### M3.09 — `process:` transforms and the `Codec` interface (zlib only)
- **Goal:** Hook `process:` into the engine with XOR/rotate/zlib and define the `Codec` interface that M4 fills with all codecs.
- **Files:** `src/core/transform/Codec.hpp`, `src/core/transform/Compressors.hpp`, `src/core/transform/ZlibCodec.cpp`, `src/format/engine/Process.hpp`, `src/format/engine/Process.cpp`, `tests/unit/format/ProcessTests.cpp`, `tests/unit/transform/ZlibCodecTests.cpp`
- **Depends:** M3.08, M0.03
- **Reqs:** R8.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Process|ZlibCodec"`
- **Done when:** `hnx::transform::Codec{id, name, decode(in, out, limits, stop_token), encode(...)}` as in spine C/D14 with a registry; `ZlibCodec` (zlib-ng compat API when `zlib-ng-compat` present, else zlib) supports modes `zlib`, `raw` (windowBits −15) and `gzip` (windowBits 31), streaming into a bounded output buffer; `process:` accepts Kaitai's `xor(<int|bytes expr>)`, `rol(n)`, `ror(n)`, `zlib` (plus `gzip`, `deflate-raw` aliases); any other codec name (`zstd`, `lz4`, `xz`, `bzip2`, `brotli`) yields a node error `codec 'zstd' not available (arrives in M4)` that still lists the source range; output limits: ≤ 256 MiB per process step and expansion ratio ≤ 1000:1 (configurable `limits.process_*`), failing with `E_BOMB`; nodes inside a processed sub-stream are flagged `virtual` (their `range` maps to the *source* field range, offsets inside are decoded-stream offsets shown as `decoded+0x..`), so colouring and edit-through ignore them; tests include corrupt streams, truncated streams and a 10 GiB zero-bomb.

#### M3.10 — `LuaSandbox`
- **Goal:** Per-script Lua 5.4 states that are safe to run on untrusted definitions.
- **Files:** `src/format/script/LuaSandbox.hpp`, `src/format/script/LuaSandbox.cpp`, `src/format/script/SafeLib.cpp`, `cmake/HnxDeps.cmake`, `tests/unit/format/LuaSandboxTests.cpp`, `tests/unit/format/LuaEscapeTests.cpp`
- **Depends:** M0.04, M0.03
- **Reqs:** R8.2, D3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "LuaSandbox|LuaEscape"`
- **Done when:** Lua 5.4.9 is vendored via FetchContent (tag + SHA256 in `deps.lock.cmake`) or taken from Arch `lua54` (`HNX_VENDOR_LUA` selects; a conformance test suite also runs against `lua5.5` when installed to guarantee forward compatibility); each script gets its own `lua_State` created with `lua_newstate(HnxAlloc)`: allocator enforces a per-state cap (default 16 MiB, settable `limits.lua_mem`), `luaL_requiref` loads only `_G` (whitelist: `assert error ipairs next pairs pcall select tonumber tostring type xpcall rawequal rawget rawset rawlen setmetatable getmetatable(protected)`), `string` (`byte char find format gmatch gsub len lower match pack packsize rep reverse sub unpack upper`), `table`, `math` (minus `random` seeding from time), `utf8`; `io`, `os`, `package`, `debug`, `coroutine`, `dofile`, `loadfile`, `require`, `collectgarbage` and `string.dump` are absent; `load` is replaced by a text-only wrapper (`mode="t"`, environment = sandbox table); a `lua_sethook` count hook (every 1 000 instructions) enforces the instruction budget (default 50 M per top-level call) and a wall-clock budget (default 2 s); because pattern matching runs in C, `find/match/gmatch/gsub` are wrapped with subject ≤ 64 KiB, pattern ≤ 128 bytes and at most 4 quantifiers of `*`/`-` to bound backtracking; `string.rep` and `table.concat` results are checked against the memory cap before allocation; recursion depth capped (C stack `LUAI_MAXCCALLS` 200); errors are converted to `Result` with `script:line:` and traceback trimmed to 8 frames; ≥ 60 escape/abuse tests.

#### M3.11 — `hnx.*` script API v1 and `ScriptCache`
- **Goal:** The documented Lua surface scripts use to read bytes, parse sub-structures, emit nodes and report errors; hook scripts into the engine.
- **Files:** `src/format/script/LuaApi.hpp`, `src/format/script/LuaApi.cpp`, `src/format/script/ScriptCache.hpp`, `src/format/script/ScriptCache.cpp`, `src/format/engine/Parser.cpp`, `tests/unit/format/LuaApiTests.cpp`
- **Depends:** M3.10, M3.08
- **Reqs:** R8.2, D3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "LuaApi|ScriptCache"`
- **Done when:** the API table of plan §6.6.1 is implemented exactly. That covers `hnx.api_version = 1`, the `ctx.io` / `ctx.root_io` / `ctx.parent_io` stream objects (sized reads, `_at(off)` variants, varints, bits, `substream`), the lazy read-only node views (`ctx.root`, `ctx.parent`, `ctx.this`, `node:_offset()/_size()/_path()/_raw()`), the emitters (`ctx:emit{…}`, `ctx:emit_value{…}`, `ctx:begin_array` → `arr:item{…}`/`arr:finish()`) and diagnostics (`ctx:error` / `ctx:warn`, positioned with path + offset). It also covers the utilities `hnx.crc32`, `hnx.crc(name, s)`, `hnx.adler32`, `hnx.hash`, `hnx.decompress(codec, s, max_out)` (zlib only in M3; other codecs land with M4.12), `hnx.decode`, `hnx.log`, and `hnx.import("common/<id>")` for shared helper modules. The four hook kinds are wired into the engine: `type: lua:<fn>`, `lua.<fn>(…)` from HXE, `process: lua:<fn>` and `valid: { lua: <fn> }`. Unsigned 64-bit reads above 2^63 come back as negative Lua integers, which is documented, with the helper `hnx.u64_to_string`. Scripts are declared with `script:` (a relative path or an inline block scalar). `ScriptCache` memoises compiled chunks by `sha256(source)` per process, keeping source text only and never bytecode. Per-call overhead is ≤ 20 µs for a trivial function (benchmarked). A definition needing a newer `hnx.api_version` is rejected with a clear message.

#### M3.12 — `FormatRegistry`: discovery, precedence and inotify hot reload
- **Goal:** Find definitions in all search paths, resolve id conflicts, and reload changes live without restart.
- **Files:** `src/format/registry/FormatRegistry.hpp`, `src/format/registry/FormatRegistry.cpp`, `src/format/registry/SearchPaths.hpp`, `src/format/registry/SearchPaths.cpp`, `src/format/registry/HotReload.cpp`, `tests/unit/format/FormatRegistryTests.cpp`, `tests/unit/format/HotReloadTests.cpp`
- **Depends:** M3.04, M0.06
- **Reqs:** R8.6, R8.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "FormatRegistry|HotReload"`
- **Done when:** `SearchPaths` lists, highest precedence first: `--format-path` / `HNX_FORMAT_PATH` entries, project-local `<dir-of-target>/.hnxhex/formats/` (walking up ≤ 4 parents or to the project root/home), user `$XDG_DATA_HOME/hnxhex/formats/` (default `~/.local/share/hnxhex/formats/`), system `$XDG_DATA_DIRS/hnxhex/formats/`, built-in `<prefix>/share/hnxhex/formats/` (dev builds: `$HNX_FORMATS_DIR` or the repo's `formats/`); same-`id` conflicts resolve by precedence and log the shadowed path; discovery loads `*.hnxfmt.yaml` recursively (skipping `_*.yaml` templates) in parallel on `TaskScheduler`; the registry exposes `lookup(id)`, `byExtension`, `byMime`, `all()`, `diagnostics()` and an `onChanged` callback; `HotReload` watches each directory tree with inotify (new subdirs added dynamically), debounces 150 ms, re-validates the changed file off-thread and atomically swaps the `shared_ptr<const FormatDef>`; a definition that fails validation keeps the last good version and publishes diagnostics (`file:line:col`); open documents bound to a reloaded id are notified so the Structure panel re-parses lazily keeping expanded paths; reload of 200 definitions ≤ 300 ms (benchmark `hnxhex-bench registry`, implemented in M3.36).

#### M3.13 — Project-local trust model and prompt
- **Goal:** Never execute scripts from a directory the user did not approve, with a clear one-time prompt and CLI equivalent.
- **Files:** `src/format/registry/TrustStore.hpp`, `src/format/registry/TrustStore.cpp`, `src/format/registry/FormatRegistry.cpp`, `src/ui/dialogs/TrustFormatsDialog.hpp`, `src/ui/dialogs/TrustFormatsDialog.cpp`, `tests/unit/format/FormatTrustTests.cpp`, `tests/ui/TrustDialogTests.cpp`
- **Depends:** M3.12, M3.11, M1.19
- **Reqs:** R8.6, R8.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "FormatTrust|TrustDialog"`
- **Done when:** trust levels per directory: `Declarative` (definitions load, every script block is disabled and references to scripts yield a warning node), `Full` (scripts run in the sandbox), `Denied` (nothing loads); built-in, system and user directories are implicitly `Full`; project-local and `--format-path` directories default to `Declarative` until the user decides; decisions persist in `$XDG_STATE_HOME/hnxhex/trust.json` keyed by realpath plus `sha256` over the directory's `*.lua` and script-bearing definitions (any script change re-prompts; pure declarative edits do not); the GUI prompt appears non-modally as an info bar on the document ("Project formats found in <dir>: Trust declarative only / Trust incl. scripts / Don't load / Show files"); the CLI has `--allow-scripts <dir>` and `--trust-project` (default non-interactive: scripts off for untrusted dirs) and prints which blocks were skipped; the prompt wording states exactly what scripts can do and cannot do (sandbox limits); tests cover hash change re-prompt, symlink-escape (`..`, symlinked dirs resolved), and a script in an untrusted dir never executing (a canary side-effect test).

#### M3.14 — `MagicIndex` and `Detector`
- **Goal:** Fast format detection from magic rules with extension/MIME hints and confidence scores.
- **Files:** `src/format/detect/MagicIndex.hpp`, `src/format/detect/MagicIndex.cpp`, `src/format/detect/Detector.hpp`, `src/format/detect/Detector.cpp`, `tests/unit/format/MagicIndexTests.cpp`, `tests/unit/format/DetectorTests.cpp`, `tests/bench/bench_detect.cpp`
- **Depends:** M3.12, M1.14
- **Reqs:** R8.1, R8.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "MagicIndex|Detector"`; `cmake --build --preset bench && build/bench/tests/bench/bench_detect`
- **Done when:** magic rules `{offset: abs | from-end | any-in-range, bytes, mask?, weight}` from all loaded definitions are compiled into (a) a trie keyed by (absolute offset, first bytes) for anchored rules evaluated by direct comparison and (b) an Aho–Corasick automaton for floating rules scanned across the first 128 KiB and last 64 KiB windows; multi-rule `all-of`/`any-of` groups combine into a score; `Detector::detect(Snapshot, nameHint) -> vector<Result{formatId, confidence 0..1, evidence[]}>` ranks candidates (magic score, + extension/MIME hint bonus, + `validate` quick-check by parsing the root header when cheap), ties broken by definition `detect-priority`; the auto-apply threshold is 0.8 (setting); detection of a typical file costs ≤ 5 ms (bench) and reads only the two windows; rule sets rebuild incrementally on registry change; ≥ 60 tests incl. ZIP-vs-OOXML-style ambiguity, offset-0 vs from-end rules, masks.

#### M3.15 — Auto-apply on open and manual format selection
- **Goal:** Documents detect and bind a format automatically (without delaying the first page) and the user can override.
- **Files:** `src/ui/main/FormatController.hpp`, `src/ui/main/FormatController.cpp`, `src/ui/main/StatusBar.cpp`, `src/ui/main/MenuBuilder.cpp`, `src/core/project/ProjectFile.cpp`, `tests/ui/AutoApplyTests.cpp`
- **Depends:** M3.14, M3.13, M2.18, M1.33
- **Reqs:** R8.1, R8.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "AutoApply"`
- **Done when:** after the first page paints, a background `Detector` task runs on the new document (Interactive-low priority) and binds the best candidate ≥ 0.8; the status bar shows a format chip ("PNG") whose click opens a picker (Auto / None / all formats by category, with search); View → Format submenu and `Analysis → Apply Format…` actions replace their `Planned` state; the choice persists in the sidecar (`format.id`, auto vs manual); `Reparse` (F5-style action `analysis.reparse_format`) re-runs; when a format is bound and the Structure panel is hidden, an unobtrusive info bar offers "Show Structure" (setting "Auto-show Structure panel", default off); detection always reads only the two magic windows (head 128 KiB, tail 64 KiB) regardless of document size; a failure to bind never blocks editing; tests assert the first-page paint time is unchanged with detection enabled (< 5 % delta).

#### M3.16 — Structure panel: lazy tree with two-way byte sync
- **Goal:** The dockable Structure / Format Tree showing the parse tree with values, offsets and sizes, synchronised with the cursor and selection.
- **Files:** `src/ui/docks/structure/StructurePanel.hpp`, `src/ui/docks/structure/StructurePanel.cpp`, `src/ui/docks/structure/StructureModel.hpp`, `src/ui/docks/structure/StructureModel.cpp`, `src/ui/docks/structure/ValueFormatter.cpp`, `tests/ui/StructurePanelTests.cpp`
- **Depends:** M3.15, M3.08, M1.38
- **Reqs:** R8.1, R2.12, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "StructurePanel"`
- **Done when:** `StructureModel : QAbstractItemModel` over lazy `ParseNode` (`canFetchMore/fetchMore` expand a node on the scheduler, children paged at 1 000 with a "… N more" row), columns Name | Value | Offset | Size | Type; values are formatted by field kind (decimal and `0x` hex for integers per display hint, enum names, flag sets, strings with the field's encoding, byte previews, timestamps via inspector decoders); selecting a row selects its byte range in the active `HexView` and scrolls to it (centred when off-screen), and moving the caret/selection selects the deepest node containing the cursor (binary search over children by offset, expands along the path asynchronously with a 16 ms frame budget, "Follow cursor" toggle default on); error nodes are red with the `path @ 0x… : message` text and a "Go to error" action; context menu: Copy path, Copy value, Copy as JSON, Select bytes, Go to start/end, Expand to depth N (capped by the node limit with a notice), Reparse; filter box matches already-materialised names/values and says so; parsing runs on `TaskScheduler` using a `Snapshot`, edits invalidate and re-parse lazily (300 ms debounce) retaining expanded paths; expand-collapse of a 100 000-child node stays ≤ 16 ms per frame (paging).

#### M3.17 — Structure edit-through
- **Goal:** Edit a field value in the Structure panel and write the encoded bytes through `EditOp`.
- **Files:** `src/ui/docks/structure/StructureEditor.hpp`, `src/ui/docks/structure/StructureEditor.cpp`, `src/format/engine/FieldCodec.hpp`, `src/format/engine/FieldCodec.cpp`, `tests/unit/format/FieldCodecTests.cpp`, `tests/ui/StructureEditTests.cpp`
- **Depends:** M3.16, M1.31
- **Reqs:** R8.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "FieldCodec|StructureEdit"`
- **Done when:** `FieldCodec::encode(node, userText) -> Result<bytes>` supports integers (endianness, signedness, width, range check), floats, enums (combo of names + numeric), flags (checkbox list), bitfields (read-modify-write of the containing byte(s) without disturbing other bits), fixed-size strings (padding with `pad-right`, truncation refused with an error), booleans; computed (`value:`), virtual (processed) and size-changing edits are read-only with an explanatory tooltip; the editor writes one `EditOp` (undoable, coalescing disabled), respects read-only documents, then re-parses only the edited subtree and refreshes dependent computed values; edited bytes show in the modified highlight; `Ctrl+Enter` commits, `Esc` cancels; tests round-trip every primitive and bitfield pattern (property test: decode(encode(v)) == v) and verify neighbouring bits untouched.

#### M3.18 — Structure colouring in the hex view
- **Goal:** Tint bytes by field with colours that match the Structure panel and respect display hints.
- **Files:** `src/ui/hexview/StructureColourLayer.hpp`, `src/ui/hexview/StructureColourLayer.cpp`, `src/ui/hexview/RasterRenderer.cpp`, `src/ui/hexview/RhiRenderer.cpp`, `src/ui/docks/structure/StructureModel.cpp`, `src/ui/theme/themes/default.json`, `tests/ui/StructureColourTests.cpp`
- **Depends:** M3.16, M2.29, M2.27
- **Reqs:** R2.9, R8.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "StructureColour"`
- **Done when:** a `RangeColourSource` maps byte ranges to colours from format `display:` hints (`colour: "#rrggbb" | role`), else auto-assigned from a 12-colour theme palette by stable hash of the type name (same type = same colour; adjacent fields differ by alternating lightness), leaf fields up to a configurable depth (default 2 levels below the deepest expanded node); spans for the visible rows are queried by binary search (O(log n + k)) and nodes are expanded progressively with a ≤ 4 ms per-frame budget so colouring never stalls scrolling (uncoloured until parsed, then repainted); the tree rows show the same swatch; precedence: selection > modified > annotation > structure > byte-class; `View → Structure colouring` toggle (default on when a format is bound), legend popup (type → colour); both renderers draw tinted backgrounds at 22 % alpha (hex and text columns); `ColourSource` feeds HTML/RTF export; virtual nodes are skipped; test renders a PNG-annotated frame and compares swatches to tree colours.

#### M3.19 — Go To field paths and named offsets
- **Goal:** Go To resolves structure field paths, values and the format's named interesting offsets.
- **Files:** `src/core/expr/GotoResolver.cpp`, `src/format/engine/PathResolver.hpp`, `src/format/engine/PathResolver.cpp`, `src/ui/dialogs/GotoDialog.cpp`, `src/ui/main/FormatController.cpp`, `tests/unit/format/PathResolverTests.cpp`, `tests/ui/GotoFieldPathTests.cpp`
- **Depends:** M3.16, M2.20, M3.05
- **Reqs:** R4.1, R8.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "PathResolver|GotoFieldPath"`
- **Done when:** the first path segment is the bound format's id (or the alias `_root`/`fmt`), e.g. `pe.optional_header.address_of_entry_point`, `png.chunks[2].len`, `zip.eocd.cd_offset`; a bare path resolves to the field's *start offset*, `.end` and `.size` give end offset and length, and `value(path)` (or `path.value`) yields the numeric value for pointer-style arithmetic (`value(pe.dos_header.e_lfanew) + 4`); named offsets declared in `offsets:` resolve as plain identifiers (`entry_point`, `section_table`); resolution expands only the nodes on the path (bounded to 5 000 expansions); unresolved segments report the segment and the offset where the parent ended (R8.10); the Go To dialog auto-completes path segments from materialised nodes and named offsets (and shows the resolved offset live); ambiguity with bookmark names resolved by precedence (bookmark names win unless prefixed `fmt:`); `Search → Go to Field…` action added.

#### M3.20 — `hnxhex-fmt` core: arguments, `validate`, `schema`, `list`, error format
- **Goal:** The CLI skeleton, output conventions and the three non-parsing subcommands.
- **Files:** `src/cli/fmt/main.cpp`, `src/cli/fmt/Commands.hpp`, `src/cli/fmt/CmdValidate.cpp`, `src/cli/fmt/CmdSchema.cpp`, `src/cli/fmt/CmdList.cpp`, `src/cli/fmt/ErrorFormat.hpp`, `src/cli/fmt/ErrorFormat.cpp`, `cmake/HnxDeps.cmake`, `tests/golden/cli/fixtures/min.hnxfmt.yaml`, `tests/golden/cli/fixtures/min.tests/sample.bin`, `tests/golden/cli/fixtures/min.tests/sample.bin.expected.json`, `tests/golden/cli/validate_*.txt`, `tests/unit/cli/HnxhexFmtCliTests.cpp`
- **Depends:** M3.12, M3.03, M0.10
- **Reqs:** R8.8, R8.10, R8.7
- **Checks:** `cmake --build --preset dev && build/dev/src/cli/hnxhex-fmt validate tests/golden/cli/fixtures/min.hnxfmt.yaml; ctest --preset dev -R "HnxhexFmt"`
- **Done when:** CLI11 ≥ 2.4 (Arch `cli11`) drives subcommands; global options `--format-path DIR…`, `--json`, `--quiet`, `--color auto|always|never`, `--allow-scripts DIR`; `validate <def…|dir>` prints diagnostics as `file:line:col: severity: message` plus the path, exits 1 on any error and supports `--strict` (warnings fatal) and `--json`; `schema` prints `hnxfmt.schema.json` (or `--detectors` for the stub), `--version`/`--print-path`; `list` prints id, name, category, extensions, source dir and precedence (`--json`, `--shadowed`); error text for runtime problems follows exactly `path.to.field @ 0x1F4: message` (`ErrorFormat::render(Error)`: field path, `@`, `0x` + upper-case hex offset without padding, `: `, message; offset omitted as `path @ <unknown>: …` only when none exists); exit codes 0/1/2; the binary links no Qt (LinkGraph test from M0.10 still green); golden transcripts compare stdout/stderr byte-for-byte.

#### M3.21 — `hnxhex-fmt parse` and `detect`
- **Goal:** Print the parsed tree as stable JSON and detect formats for a sample file.
- **Files:** `src/cli/fmt/CmdParse.cpp`, `src/cli/fmt/CmdDetect.cpp`, `src/cli/fmt/TreeJson.hpp`, `src/cli/fmt/TreeJson.cpp`, `tests/golden/cli/parse_*.json`, `tests/unit/cli/ParseCliTests.cpp`
- **Depends:** M3.20, M3.08, M3.14, M3.11
- **Reqs:** R8.8, R8.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "HnxhexFmt|ParseCli"`
- **Done when:** `parse <def|id> <sample> [--max-depth N] [--max-nodes N] [--path a.b[2]] [--no-offsets] [--partial]` outputs `{format, sample, size, root:{name, type, offset, size, value?, valid?, children:[…]}, errors:[{path, offset, message}], truncated}` with keys in fixed order, integers as JSON numbers (u64 above 2^53 as decimal strings), bytes as lowercase hex (capped with `…`), enums as `{value, name}`; `--path` parses only that subtree (lazy engine); default node cap 20 000 (`--max-nodes`, `truncated: true` when hit); a parse error prints the tree up to the failure plus `errors[]`, exit code 1 unless `--partial`; `detect <sample> [--top N]` prints ranked `{format, confidence, evidence[]}` (text table or `--json`) using the registry; accepts `-` for stdin (spooled to a memfd) and sparse/large files without reading them fully; golden JSON for two formats is checked in.

#### M3.22 — `hnxhex-fmt test` and the golden-test CTest driver
- **Goal:** Run golden tests (`<id>.tests/<sample>` + `<sample>.expected.json`) from the CLI and integrate them into CTest automatically.
- **Files:** `src/cli/fmt/CmdTest.cpp`, `src/cli/fmt/GoldenCompare.hpp`, `src/cli/fmt/GoldenCompare.cpp`, `tests/golden/CMakeLists.txt`, `cmake/HnxGolden.cmake`, `tests/golden/README.md`, `tests/unit/cli/GoldenCompareTests.cpp`
- **Depends:** M3.21
- **Reqs:** R8.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -L golden`; `build/dev/src/cli/hnxhex-fmt test tests/golden/cli/fixtures/min.hnxfmt.yaml`
- **Done when:** `test <def> [--update] [--filter GLOB] [--junit out.xml]` finds `<def-dir>/<id>.tests/*` samples (every file except `*.expected.json`/`*.meta.yaml`), parses each with the definition and compares against `<sample>.expected.json` with a structural diff that reports the first differing JSON path and shows a unified diff (≤ 40 lines); optional `<sample>.meta.yaml` can declare `expect: error` (error tests: expected `errors[]` compared) and `max-nodes`; `--update` rewrites expectations (refused on CI via `CI=true` unless `--force`); a missing `.tests` dir or sample-less definition fails (`E_NO_TESTS`) for definitions under `formats/` (policy: ≥ 1 valid + ≥ 1 edge sample); `cmake/HnxGolden.cmake` globs `formats/*/*.hnxfmt.yaml` at configure time (re-glob on `--fresh` or CMake `CONFIGURE_DEPENDS`) and registers one CTest per format (`golden.<category>.<id>`, label `golden`) plus a `validate` test per definition; JUnit XML output for CI annotation.

#### M3.23 — `REFERENCE.md` (schema reference) and generator
- **Goal:** Complete format-language reference generated from the JSON Schema descriptions plus hand-written semantics chapters.
- **Files:** `docs/formats/REFERENCE.md`, `tools/gen_schema_docs.py`, `docs/formats/hxe.md`, `docs/formats/lua-api.md`, `tests/unit/tools/test_gen_schema_docs.py`
- **Depends:** M3.03, M3.11, M3.09
- **Reqs:** R8.9, R8.7
- **Checks:** `python3 tools/gen_schema_docs.py --check`; `python3 tools/check_doc_examples.py docs/formats/REFERENCE.md`
- **Done when:** `gen_schema_docs.py` renders every schema property (type, default, description, example) into the keyed tables of `REFERENCE.md` (the check mode fails CI when the checked-in doc is stale); hand-written chapters cover: endianness and bit order, size rules (`size`, `size-eos`, `terminator`, `consume`, `include`), strings and encodings, `repeat` forms, `switch-on`, `instances` and `pos`, enums/flags/bitfields, `valid` vs `strict`, `process` and the zlib-only note (M4), `offsets:`, `display:` hints, resource limits (node cap, depth, steps, bombs), error messages (`path @ 0xOFFSET: message`), the HXE grammar (precedence table, scope names, methods, built-ins) in `hxe.md`, and the `hnx.*` Lua API with sandbox limits in `lua-api.md`; each section has ≥ 1 fenced `hnxfmt` example that is machine-validated by `check_doc_examples.py`; Kaitai differences are tabulated (what is the same, renamed, or unsupported).

#### M3.24 — `AUTHORING.md`, the template, the `AGENTS.md` section and the example checker
- **Goal:** The LLM-oriented authoring guide, a copy-paste template, repo rules for agents and CI enforcement of doc examples.
- **Files:** `docs/formats/AUTHORING.md`, `formats/_template.hnxfmt.yaml`, `formats/_template.tests/sample.bin`, `formats/_template.tests/sample.bin.expected.json`, `tools/check_doc_examples.py`, `AGENTS.md`, `.github/workflows/ci.yml`, `docs/formats/dry-run.md`
- **Depends:** M3.23, M3.22
- **Reqs:** R8.9, R8.1
- **Checks:** `python3 tools/check_doc_examples.py docs/formats/AUTHORING.md docs/formats/REFERENCE.md`; `hnxhex-fmt validate formats/_template.hnxfmt.yaml && hnxhex-fmt test formats/_template.hnxfmt.yaml`
- **Done when:** `AUTHORING.md` has this outline: purpose and contract (one file, one format, CC0-1.0); the 8-step workflow (get a sample → write header/meta → seq → types → validate → `hnxhex-fmt validate` → `parse` → write expected JSON → `test`); a complete annotated PNG-sized example and a PE-fragment example; recipes (TLV chunks, length-prefixed strings, chunk loops until magic, tables via pointers, bitfields, flag fields, conditional fields by version, endian by magic, offsets relative to a base, checksums, compressed payloads with `process`, when to use Lua); pitfalls list (signed/unsigned, bit order, `size-eos` inside substreams, terminator inclusion, off-by-one in `repeat-until`, enum width, unreachable switch default, expression precedence, YAML pitfalls: no anchors, quote `yes`/`no`, hex needs `0x`); the pre-commit checklist; error message cookbook (what each `path @ offset` message means and fixes); `formats/_template.hnxfmt.yaml` is a minimal valid TLV-style definition with a passing golden test; `AGENTS.md` gains the section **Format authoring** (where files go, `formats/<category>/<id>.hnxfmt.yaml` + `.tests/`, CC0 header, run `hnxhex-fmt validate/parse/test`, never touch C++, do not copy `.ksy` without licence capture); `check_doc_examples.py` extracts fenced blocks tagged ```` ```hnxfmt ```` (full definitions → `validate`; fragments tagged `hnxfmt-fragment` are wrapped by a stub header) and CI job `docs` runs it; `dry-run.md` records an agent session adding a small fresh format from `AUTHORING.md` alone (file list, commands, results, fixes made to the guide).

#### M3.25 — `KsyImporter`: `.ksy` → `.hnxfmt.yaml`
- **Goal:** Translate Kaitai Struct YAML definitions (spec 0.11) into HNxHex definitions near-mechanically, reporting everything unsupported.
- **Files:** `src/format/ksy/KsyImporter.hpp`, `src/format/ksy/KsyImporter.cpp`, `src/format/ksy/KsyExpr.hpp`, `src/format/ksy/KsyExpr.cpp`, `src/format/ksy/KsyReport.hpp`, `tests/unit/format/KsyImporterTests.cpp`, `tests/golden/ksy/*.ksy`, `tests/golden/ksy/*.expected.hnxfmt.yaml`
- **Depends:** M3.04, M3.08, M3.09
- **Reqs:** R8.3, D3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "KsyImporter"`
- **Done when:** supported mapping: `meta` (`id`, `title`→`name`, `endian` incl. `switch-on`, `encoding`, `bit-endian`, `license`, `file-extension`, `xref`→doc), `seq`, `types`, `params`, `instances` (`pos`, `value`, `io`), `enums`, `repeat` (`expr`, `eos`, `until`), `if`, `type` with `switch-on`/`cases`, `size`, `size-eos`, `terminator`/`consume`/`include`/`eos-error`, `contents`, `valid` (`eq`, `min`, `max`, `any-of`, `expr`), `process` (xor/rol/ror/zlib; others kept with a `codec-unavailable` note), `doc`/`doc-ref`; expressions translate through `KsyExpr` (Kaitai operators/methods/`_root`/`_parent`/`_io`/enum `::`; `sizeof<>`/`bitsizeof<>` evaluated statically when possible); `meta.imports` are resolved from a `--ksy-path` list and flattened into one file; unsupported (custom `process` types, `substring` variants, `io.read_*` streams, `opaque types`, `cast_to` gaps, `-webide-*`) are recorded in a `KsyReport` and emitted as `x-ksy-unsupported:` entries with the original snippet, never dropped silently; output keeps `source: {kind: ksy, url, commit}` and `license: <SPDX>`; round-trip test: import → validate → parse a sample must equal the golden JSON from the original Kaitai-generated parser output for 6 pinned formats (the goldens are produced offline by `ksc` + Python and checked in).

#### M3.26 — `import-ksy`, licence capture, `fetch_ksy.py` and the compatibility note
- **Goal:** CLI import command with licence policy, a pinned fetcher for the Kaitai format gallery and the written 010/ImHex evaluation (R8.3).
- **Files:** `src/cli/fmt/CmdImportKsy.cpp`, `tools/fetch_ksy.py`, `tools/ksy_licences.json`, `docs/architecture/format-compat.md`, `docs/formats/IMPORTING.md`, `tests/unit/cli/ImportKsyCliTests.cpp`
- **Depends:** M3.25, M3.20
- **Reqs:** R8.3, R8.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ImportKsyCli"`; `python3 tools/fetch_ksy.py --list`
- **Done when:** `hnxhex-fmt import-ksy <file.ksy|URL-less path> [--out PATH] [--ksy-path DIR…] [--license SPDX] [--source URL] [--category CAT]` writes the definition and prints the unsupported-feature report (exit 0 even with unsupported entries unless `--strict`); licence policy: `meta.license` is parsed to SPDX (`CC0-1.0`, `MIT`, `Apache-2.0`, `GPL-2.0-or-later`, …) and stored in `license:`; an import with no declared licence is refused unless `--license` is passed; a licence that is incompatible with CC0 reuse is allowed only into `formats/imported/` with its SPDX id in-file (`REUSE.toml` honours per-file ids, D7) and is **not** auto-bundled in release packages unless listed in `tools/ksy_licences.json` as redistributable; `fetch_ksy.py` downloads from `kaitai_struct_formats` at a pinned commit SHA (recorded, SHA256 per file) into an untracked `build/ksy-cache/` and prints per-file licences; `docs/architecture/format-compat.md` records the evaluation: **010 Editor Binary Templates** (C-like, proprietary, imperative — no import; semantic lessons only; the template repository's licensing prevents bundling), **ImHex Pattern Language** (GPL-2.0; imperative with `std::` library; a mechanical converter is rejected as it needs a full interpreter; decision: link to ImHex's `ImHex-Patterns` repo in docs, and revisit an optional importer in M9 spike), **Kaitai** (declarative, near-mechanical → implemented); `IMPORTING.md` documents licence handling and attribution (`source:`, `license:`, NOTICE entry generated by `tools/gen_notice.py` in M10).

#### M3.27 — Fuzz targets for the format stack
- **Goal:** libFuzzer targets for every parser introduced in M3 with seed corpora and dictionaries.
- **Files:** `tests/fuzz/fuzz_format_loader.cpp`, `tests/fuzz/fuzz_format_engine.cpp`, `tests/fuzz/fuzz_lua_sandbox.cpp`, `tests/fuzz/fuzz_ksy_import.cpp`, `tests/fuzz/CMakeLists.txt`, `tests/fuzz/dict/hnxfmt.dict`, `tests/fuzz/corpus/format_loader/*`, `tests/fuzz/corpus/lua/*`
- **Depends:** M3.25, M3.11, M3.09, M0.08
- **Reqs:** R8.1, R8.2, R8.10
- **Checks:** `cmake --preset fuzz && cmake --build --preset fuzz && ctest --preset fuzz -R "FuzzFormat|FuzzLua|FuzzKsy"`
- **Done when:** `fuzz_format_loader` feeds arbitrary bytes as YAML through `Loader` + `Validate` (no crash, ≤ 1 s, ≤ 512 MiB RSS); `fuzz_format_engine` takes the first byte as an index into the embedded batch-A definitions (falls back to a built-in tiny definition when a definition is missing during bootstrap) and parses the remaining bytes with all limits at their defaults, exercising `expand()` on up to 10 000 nodes; `fuzz_lua_sandbox` runs fuzz-supplied script text through `LuaSandbox` with a 1 M-instruction budget and 4 MiB memory cap; `fuzz_ksy_import` mutates `.ksy` text; corpora are seeded from the golden samples/definitions; a `dict/hnxfmt.dict` of keywords speeds mutation; the nightly `fuzz.yml` job (added in M10 properly) runs each for 10 min; any crash/timeouts are triaged as bugs in the same milestone.

#### M3.28 — Formats: PNG and BMP
- **Goal:** Two image formats with complete golden tests.
- **Files:** `formats/image/png.hnxfmt.yaml`, `formats/image/png.tests/` (≥ 2 samples + `.expected.json`), `formats/image/bmp.hnxfmt.yaml`, `formats/image/bmp.tests/`, `tests/samples/gen/make_png.py`, `tests/samples/gen/make_bmp.py`, `tests/samples/PROVENANCE.md`
- **Depends:** M3.22, M3.09, M3.14
- **Reqs:** R8.11, R8.1, R8.10
- **Checks:** `hnxhex-fmt validate formats/image/png.hnxfmt.yaml formats/image/bmp.hnxfmt.yaml && hnxhex-fmt test formats/image/png.hnxfmt.yaml && hnxhex-fmt test formats/image/bmp.hnxfmt.yaml`; `ctest --preset dev -L golden -R "image"`
- **Done when:** `png`: 8-byte signature `contents`, chunk loop (`len`, `type`, data by `switch-on` type, `crc` validated with `crc32(type + data)`) until `IEND` or EOF; typed chunks IHDR (width, height, bit depth, colour type enum, compression, filter, interlace), PLTE (entries), tRNS, gAMA, cHRM, sRGB, iCCP (`process: zlib` on the profile), pHYs, tIME, bKGD, sBIT, tEXt, zTXt/iTXt (zlib via `process`), eXIf (raw), acTL/fcTL/fdAT (APNG) and unknown chunks kept as raw with the critical/ancillary/private/reserved/safe-to-copy bits as flags; `interesting offsets`: `ihdr`, `first_idat`, `iend`; `bmp`: file header, DIB header selected by `header_size` (12 CORE, 40 INFO, 52/56, 108 V4, 124 V5), bit-fields masks, colour table sized by `colors_used`/bpp, pixel-array range computed from `data_offset` and row stride (`((bpp*width+31)/32)*4`), RLE/bitfield compression enum; samples are generated by the checked-in Python scripts (stdlib only, deterministic) and are CC0; truncated and bad-CRC samples assert the error text `chunks[1].crc @ 0x…: …`; display hints colour IHDR/PLTE/IDAT/IEND distinctly.

#### M3.29 — Formats: GIF and JPEG/JFIF/EXIF
- **Goal:** Two more image formats, including the EXIF/TIFF sub-structure with endian switching.
- **Files:** `formats/image/gif.hnxfmt.yaml`, `formats/image/gif.tests/`, `formats/image/jpeg.hnxfmt.yaml`, `formats/image/jpeg.tests/`, `tests/samples/gen/make_gif.py`, `tests/samples/gen/make_jpeg.py`, `tests/samples/PROVENANCE.md`
- **Depends:** M3.28, M3.11
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt validate formats/image/gif.hnxfmt.yaml formats/image/jpeg.hnxfmt.yaml && hnxhex-fmt test formats/image/gif.hnxfmt.yaml && hnxhex-fmt test formats/image/jpeg.hnxfmt.yaml`
- **Done when:** `gif`: header (`GIF87a`/`GIF89a`), logical screen descriptor with packed bitfields (GCT flag, colour resolution, sort flag, GCT size), GCT, block loop until trailer `0x3B`: image descriptor (+LCT, packed bitfields), LZW min-code-size + data sub-blocks (`repeat-until` zero-length block), extensions (graphic control with disposal/transparency bitfield and delay, comment, plain text, application incl. NETSCAPE2.0 loop count, unknown); `jpeg`: SOI, marker loop with `marker` enum (SOF0–15, DHT, DQT, DRI, SOS, APP0–15, COM, EOI, RSTn), segment lengths, JFIF APP0 (version, units, density, thumbnail), EXIF APP1 (`Exif\0\0` then TIFF header with `II`/`MM` endian switch, IFD0, Exif sub-IFD, GPS IFD and IFD1 via pointer instances at `tiff_base + offset`, 12-byte entries with type enum, count, inline vs offset values, common tags enum: Orientation, Make, Model, DateTime, ExifIFDPointer, GPS tags), DQT/DHT tables, SOFn components; entropy-coded data after SOS measured by a small Lua helper (`jpeg_scan_length`: scans for `0xFF` followed by a byte ≠ `0x00`/`0xD0–0xD7`) with a fallback error when the script is disabled (untrusted); samples are hand-assembled by the generator scripts (a 2×2 baseline JPEG with EXIF and a minimal GIF89a with comment + NETSCAPE loop) and licensed CC0.

#### M3.30 — Formats: ZIP and ZIP64
- **Goal:** ZIP archives via end-of-central-directory discovery, central directory, local headers and ZIP64.
- **Files:** `formats/archive/zip.hnxfmt.yaml`, `formats/archive/zip.tests/`, `tests/samples/gen/make_zip.py`, `tests/samples/PROVENANCE.md`, `tests/golden/synthetic/zip64_big.meta.yaml`
- **Depends:** M3.28, M3.05
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt validate formats/archive/zip.hnxfmt.yaml && hnxhex-fmt test formats/archive/zip.hnxfmt.yaml`; `ctest --preset dev -R "EngineLazy"`
- **Done when:** the root locates the EOCD with `_io.rfind([0x50,0x4B,0x05,0x06], max(0,_io.size-65557), _io.size)`; ZIP64 locator (`PK\x06\x07`, 20 bytes before the EOCD) and ZIP64 EOCD record (`PK\x06\x06`) are parsed when present or when EOCD fields are `0xFFFF`/`0xFFFFFFFF`; the central directory is an `instances` table at `cd_offset + archive_start_adjust` (handles self-extracting prefixes) with `repeat: expr` over `total_entries` (lazy paging, so 1 000 000 entries expand without materialising); each entry: version made by/needed, general-purpose flags bitfield (encrypted, data descriptor, UTF-8 names, …), compression method enum (0 store, 8 deflate, 9 deflate64, 12 bzip2, 14 lzma, 93 zstd, 95 xz, 98 ppmd, 99 AES), DOS time/date bitfields (displayed as timestamps), CRC-32, sizes, name (CP437 or UTF-8 per flag 11), extra field loop (ZIP64 extended info with conditional 64-bit fields exactly when the corresponding 32-bit field is `0xFFFFFFFF`, extended timestamp 0x5455, unix 0x7875, NTFS 0x000A, unknown kept raw), comment; each entry's local file header (instance at `local_header_offset`) with name/extra and `data` as `size` bytes (no decompression), optional data descriptor (with or without signature, 32/64-bit sizes); sequential local-header walk is provided as an alternate instance `local_scan` for archives without a valid central directory; `offsets:` `eocd`, `central_directory`; samples: Python `zipfile` outputs (stored, deflated, zip64 forced, with comment, with a prefix) and a corrupt-EOCD case (expected partial tree error); the 4 GiB/1 M-entry synthetic is generated at test time by `tests/samples/gen/make_zip_big.py` (central directory only, sparse file) for `AC-M3-03`.

#### M3.31 — Formats: gzip and tar
- **Goal:** gzip members (header, optional fields, trailer, optional inflate view) and tar (ustar/pax/GNU) archives.
- **Files:** `formats/archive/gzip.hnxfmt.yaml`, `formats/archive/gzip.tests/`, `formats/archive/tar.hnxfmt.yaml`, `formats/archive/tar.tests/`, `tests/samples/gen/make_gzip.py`, `tests/samples/gen/make_tar.py`, `tests/samples/PROVENANCE.md`
- **Depends:** M3.30, M3.11
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt validate formats/archive/gzip.hnxfmt.yaml formats/archive/tar.hnxfmt.yaml && hnxhex-fmt test formats/archive/gzip.hnxfmt.yaml && hnxhex-fmt test formats/archive/tar.hnxfmt.yaml`
- **Done when:** `gzip`: magic `1F 8B`, compression method enum (8 deflate), flags bitfield (FTEXT, FHCRC, FEXTRA, FNAME, FCOMMENT), `mtime` (displayed as time), `xfl`, `os` enum, optional extra subfields (`SI1 SI2 LEN`), zero-terminated name and comment (Latin-1), header CRC16 when present, deflate payload as an opaque range sized by `_io.size - pos - 8` (first member) and trailer instance at `_io.size - 8` (`crc32`, `isize`); lazy instance `inflated` (`process: gzip` with the zlib codec and bomb limits) demonstrating `process:` in a shipped format and flagged `virtual`; `tar`: 512-byte header (name 100, mode/uid/gid octal strings via `.to_i(8)`, size 12 octal, mtime, checksum, typeflag enum `0 1 2 3 4 5 6 7 x g L K`, linkname, `ustar\0`/`ustar  \0` magic+version, uname/gname, devmajor/minor, prefix 155), entry loop until two consecutive zero blocks, content range rounded up to 512 with `value: (size + 511) & ~511`, pax extended headers (`x`/`g`) parsed as `length key=value\n` records, GNU `L`/`K` long names; header checksum validated by a Lua `valid` hook (sum of bytes with the checksum field as spaces; skipped with a warning when scripts are disabled); samples from Python `gzip`/`tarfile` (ustar, pax, GNU) plus a truncated archive.

#### M3.32 — Formats: ELF (core)
- **Goal:** ELF identification, header, program headers and section headers with names, for 32/64-bit LE/BE.
- **Files:** `formats/executable/elf.hnxfmt.yaml`, `formats/executable/elf.tests/`, `tests/samples/gen/make_elf.py`, `tests/samples/PROVENANCE.md`
- **Depends:** M3.31
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt validate formats/executable/elf.hnxfmt.yaml && hnxhex-fmt test formats/executable/elf.hnxfmt.yaml`
- **Done when:** `e_ident` (magic, class 32/64, data LE/BE, version, OS/ABI enum, ABI version, padding) drives type switching (`header32`/`header64`) and the endianness switch; header fields `e_type`, `e_machine` enum (≥ 40 common: x86, x86-64, ARM, AArch64, RISC-V, MIPS, PPC/PPC64, SPARC, s390, LoongArch, …), `e_entry`, `e_phoff/shoff`, `e_flags`, sizes/counts; program headers (`p_type` enum incl. LOAD/DYNAMIC/INTERP/NOTE/PHDR/TLS/GNU_EH_FRAME/GNU_STACK/GNU_RELRO, `p_flags` flags R/W/X, 32/64 layout differences); section headers table with names resolved lazily through `e_shstrndx` (`strz` instance at `shstrtab.offset + sh_name`), `sh_type` enum, `sh_flags` flags (WRITE, ALLOC, EXEC, MERGE, STRINGS, INFO_LINK, TLS, COMPRESSED…), `sh_link/info/addralign/entsize`; named offsets `entry_point` (via the first LOAD segment mapping implemented in a small Lua `vaddr_to_offset`, with a declarative fallback to `e_entry` when scripts are off), `program_headers`, `section_headers`; symbols, dynamic, notes, relocations and DWARF are explicitly M8; samples: tiny hand-assembled ELF64 LE, ELF32 BE, a stripped (no section headers) file, and a truncated header; generator scripts write bytes directly (no compiler dependency).

#### M3.33 — Formats: PE/COFF core I (DOS, Rich, NT headers, data directories, sections)
- **Goal:** The PE container skeleton with RVA mapping used by later PE structures.
- **Files:** `formats/executable/pe.hnxfmt.yaml`, `formats/executable/pe.tests/`, `formats/executable/pe.lua`, `tests/samples/gen/make_pe.py`, `tests/samples/PROVENANCE.md`
- **Depends:** M3.32, M3.11
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt validate formats/executable/pe.hnxfmt.yaml && hnxhex-fmt test formats/executable/pe.hnxfmt.yaml`
- **Done when:** DOS header (`MZ`, all legacy fields, `e_lfanew`), DOS stub (`size: e_lfanew - 64`), Rich header located by `_io.find("Rich")` with the XOR key and decoded `@comp.id` entries (product id, build, count; XOR via `process: xor(key)` on the bounded range, Lua helper `find_rich_start` when scripts are enabled, otherwise the raw range is shown), NT signature `PE\0\0`, COFF file header (machine enum ≥ 20 values, number of sections, timestamp, symbol table pointer/count, optional-header size, characteristics flags), optional header selected by magic (PE32 `0x10B`, PE32+ `0x20B`, ROM `0x107`) with standard, Windows-specific fields (image base, alignments, versions, subsystem enum, DLL characteristics flags, stack/heap sizes), the 16 data directories with names (`export`, `import`, `resource`, `exception`, `security`, `basereloc`, `debug`, `architecture`, `globalptr`, `tls`, `load_config`, `bound_import`, `iat`, `delay_import`, `clr_runtime`, `reserved`), section table (8-byte names, virtual size/address, raw size/pointer, relocations/lines, characteristics flags incl. alignment bits); `pe.lua` (loaded via `script: file:`) exports `rva_to_offset(rva)` (walks the parsed sections via `hnx.field`) used by instances such as `entry_point_offset`; named offsets `entry_point`, `section_table`, `nt_headers`; samples: handwritten minimal PE32 and PE32+ images (no code beyond a `ret`), a DLL-flag variant, and a corrupt `e_lfanew`; untrusted (script-off) mode degrades gracefully with a documented warning node.

#### M3.34 — Formats: PE/COFF core II (imports and exports)
- **Goal:** Import and export directories with RVA resolution, thunks and name tables.
- **Files:** `formats/executable/pe.hnxfmt.yaml`, `formats/executable/pe.lua`, `formats/executable/pe.tests/` (extra samples), `tests/samples/gen/make_pe.py`
- **Depends:** M3.33
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt validate formats/executable/pe.hnxfmt.yaml && hnxhex-fmt test formats/executable/pe.hnxfmt.yaml`; `ctest --preset dev -L golden -R "executable.pe"`
- **Done when:** import directory: array of `IMAGE_IMPORT_DESCRIPTOR` until the null terminator (OriginalFirstThunk, TimeDateStamp, ForwarderChain, Name RVA, FirstThunk), DLL name via `strz` at `rva_to_offset(name_rva)`, ILT/IAT thunk arrays (`u4` for PE32, `u8` for PE32+, until zero) with by-ordinal detection (high bit) and `IMAGE_IMPORT_BY_NAME` (`hint`, `strz name`) resolved lazily; export directory (characteristics, timestamp, version, name RVA, ordinal base, counts, `AddressOfFunctions`/`AddressOfNames`/`AddressOfNameOrdinals` arrays) with a joined, lazily materialised `exports` view (ordinal, name, function RVA, forwarder string when the RVA lies inside the export directory range); bounds-checked against sections (errors name `import_directory.descriptors[3].name @ 0x…`); ≥ 1 sample with 2 imported DLLs (by name and by ordinal) and one DLL with 3 exports (one forwarded); delay-import, bound-import, resources, relocations, TLS, debug/PDB and CLR are M8; runtime budget: root parse + imports of a 1 MiB PE ≤ 20 ms (`hnxhex-bench parse`).

#### M3.35 — Formats: RIFF/WAV, SQLite header, Intel HEX
- **Goal:** Three small formats covering chunked containers, a fixed binary header and a line-oriented text format.
- **Files:** `formats/media/wav.hnxfmt.yaml`, `formats/media/wav.tests/`, `formats/document/sqlite.hnxfmt.yaml`, `formats/document/sqlite.tests/`, `formats/firmware/intel_hex.hnxfmt.yaml`, `formats/firmware/intel_hex.tests/`, `tests/samples/gen/make_wav.py`, `tests/samples/gen/make_sqlite.py`, `tests/samples/gen/make_ihex.py`
- **Depends:** M3.31
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt validate formats/media/wav.hnxfmt.yaml formats/document/sqlite.hnxfmt.yaml formats/firmware/intel_hex.hnxfmt.yaml && ctest --preset dev -L golden -R "wav|sqlite|intel_hex"`
- **Done when:** `wav`: RIFF header (`RIFF`, size, form type `WAVE`/`AVI `/other recognised and flagged), chunk loop with padding to even size, `fmt ` (format tag enum incl. PCM, IEEE float, ADPCM, A-law, µ-law, extensible with sub-format GUID, channels, sample rate, byte rate, block align, bits per sample), `data` (range only), `LIST`/`INFO` sub-chunks, `fact`, `bext`, unknown chunks raw, with duration computed as a `value:`; `sqlite`: 100-byte database header (magic `SQLite format 3\0`, page size with the `1 = 65536` rule, write/read versions, reserved bytes, payload fractions, file change counter, size in pages, freelist trunk/count, schema cookie/format, cache size, auto-vacuum root, text encoding enum UTF-8/16LE/16BE, user version, incremental vacuum, application id, version-valid-for, SQLITE_VERSION_NUMBER) plus the first page's b-tree page header as an informational type (full pages/B-tree are M8); `intel_hex`: ASCII records (`:` + length + address + type + data + checksum) parsed with fixed-width hex-ASCII fields (`size: 2`, `.to_i(16)`), line terminators `\n`/`\r\n` tolerated, record type enum (00 data … 05 start linear address), checksum validated with a `valid` expression over the decoded record bytes, extended-address records resolve a running base into a `value:` field `absolute_address`; samples generated by stdlib scripts (Python `wave`, `sqlite3`, hand-written records) incl. one with a wrong checksum and a truncated WAV.

#### M3.36 — M3 integration, benchmarks and v0.3.0 readiness
- **Goal:** Prove the milestone end to end: GUI workflow, CLI, performance numbers, the AI authoring dry run and the release checklist.
- **Files:** `tests/ui/FormatWorkflowTests.cpp`, `src/cli/bench/ParseBench.cpp`, `src/cli/bench/DetectBench.cpp`, `src/cli/bench/RegistryBench.cpp`, `tests/bench/baseline/m3.json`, `docs/formats/dry-run.md`, `docs/user/formats.md`, `CHANGELOG.md`, `.github/workflows/ci.yml`
- **Depends:** M3.35, M3.34, M3.27, M3.26, M3.24, M3.19, M3.18, M3.17
- **Reqs:** R8.11, R8.8, R8.9, D3
- **Checks:** `ctest --preset release -L "golden|ui"`; `hnxhex-bench parse && hnxhex-bench detect && hnxhex-bench registry`; `python3 tools/gen_traceability.py --plan plan.md --check`
- **Done when:** `FormatWorkflowTests` drives: open a generated PNG → format chip shows "PNG" → Structure panel expands `chunks` → click `ihdr.width` selects 4 bytes → colouring matches swatches → edit width via tree (undo restores) → Go To `value(png.ihdr.width)`; the same for a ZIP and a PE under weston headless; benchmarks `parse`, `detect`, `registry` implement the AC-M3-13 numbers and the 1 M-entry ZIP64 case; `tests/bench/baseline/m3.json` stores results; `docs/formats/dry-run.md` is refreshed with a second dry run (new small format from the template, e.g. a TLV container) proving no C++ changes were needed; `docs/user/formats.md` documents auto-apply, the Structure panel, trust prompt and format search paths; the CI `golden` job runs on every PR and `docs` job checks examples; all AC-M3 items verified; `CHANGELOG.md` `0.3.0` entry; version bump + tag `v0.3.0` through the `hnx:git-finish` flow (merge commit, no AI trailers, D17).

### M4 — Analysis I + classifier (v0.4.0)

**Goal:** turn HNxHex from an editor into an analysis tool: every hash and checksum over any range at near disk speed, strings, entropy/histogram and disassembly panels, in-place compression and crypto transforms, and the Data Classifier — a signal-based, evidence-producing guesser for "what are these bytes" with a status-bar verdict, a whole-file binwalk-style scan feeding a `RegionMap` minimap layer, carving, and `hnxhex-fmt classify`.

**Scope:**
- `hnx::hash`: Rocksoft-parametrized CRC engine (slicing-by-8, PCLMUL/PMULL fast path) with the reveng catalogue presets and custom polynomials, Adler-32, MD5, SHA-1, SHA-2, SHA-3, BLAKE2b/s (OpenSSL EVP), BLAKE3 (official C), xxHash (XXH32/64/XXH3), MurmurHash3; multithreaded streaming `HashJob` over a `Snapshot`; Hashes panel (selection/whole file, compare against pasted digest, copy, export).
- `StringExtractor` (ASCII, UTF-16LE/BE, min length, jump-to list) + Strings panel; `EntropyProfile` + Entropy graph and byte-histogram panel (Entropy / Visualization dock); minimap entropy layer.
- `Disassembler` (Capstone 5.0.x behind an interface; x86/x64/ARM/ARM64/RISC-V/MIPS) + Disassembly panel synced with the cursor/selection.
- `hnx::transform::Codec` (zlib/gzip, zstd, lz4 frame, xz/lzma, bzip2, brotli) + XOR/AES/RC4 and *Tools ▸ Compress/Decompress/Encrypt/Decrypt Selection* in place with bomb limits.
- Classifier: `BlockStats` signals (Shannon entropy, chi-square, byte histogram, serial correlation, printable ratio, zero/0xFF ratios, longest run), `MagicIndex`, structural validation via the format engine, trial decoding (zlib/deflate, gzip, zstd, lz4, xz/lzma, bzip2), UTF-8/UTF-16 validity, Base64/hex text validity, machine-code heuristics (x86-64, ARM64, ARM/Thumb, RISC-V via Capstone), `Pipeline` scoring with ranked `Candidate{label, category, confidence, evidence[], range, carvable}`, `DetectorRuntime` for `.hnxdet.yaml` (+ optional Lua) and the built-in detector set for the core verdicts: zlib/deflate, gzip, zstd, LZ4, LZMA/XZ, random/encrypted, PE DOS header, ELF program header, x86-64 code, ARM64 code, UTF-16LE text, ASCII text, Base64, zero padding, 0xFF erased flash, repeating pattern, DER/ASN.1, crypto constants (AES S-box, SHA-256 K table, CRC tables).
- `Segmenter` (CUSUM change-point on entropy + histogram L1 distance), whole-file background scan → `RegionMap` (minimap layer + Classifier panel list), `Carver` (to new tab via `SubrangeSource`/`MemorySource`, or to file by streaming), Classifier panel, status-bar verdict field, `hnxhex-fmt classify`.

**Out of scope:**
- Verdicts needing format definitions that do not exist yet (PE section table, image pixel data, audio PCM, X.509, compressed archive member, remaining catalogue) → M8.
- Diff, YARA, digram/trigram, Hilbert, bitmap view → M7.
- Disk/partition-aware scan hints → M5; process-memory scan → M6.

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M4-01` Hash outputs of every algorithm match NIST/RFC/reveng check vectors (`"123456789"` for all catalogued CRCs) and `openssl dgst` on a 64 MiB random file — `ctest --preset dev -R Hash`.
2. `AC-M4-02` On the reference 8-core machine: SHA-256 ≥ 1.5 GB/s (SHA-NI), BLAKE3 ≥ 4 GB/s multithreaded, CRC32 ≥ 8 GB/s, xxh3 ≥ 10 GB/s; hashing a 4 GiB page-cached file via `HashJob` reaches ≥ 90 % of the single-thread `bench_hash` figure — `bench_hash`, `hnxhex-bench` hash scenario.
3. `AC-M4-03` Hashing a 100 GiB sparse file keeps the UI thread at p99 frame ≤ 16.6 ms, progress updates at 10 Hz, cancel returns within 200 ms — `ctest -R HashJobCancel` + `hnxhex-bench scroll` while hashing.
4. `AC-M4-04` Classifier on the labelled corpus `tests/golden/classifier/` (≥ 300 samples across all core verdicts) puts the correct label in top-1 for ≥ 90 % and top-3 for ≥ 98 % of samples, with every candidate carrying ≥ 1 evidence string and a range — `hnxhex-fmt test --classifier tests/golden/classifier`.
5. `AC-M4-05` Cursor-mode classification of a 4 KiB window completes ≤ 30 ms p95 and the status-bar verdict updates ≤ 150 ms + 30 ms after the cursor stops — `bench_classifier`, `ctest -R VerdictLatency`.
6. `AC-M4-06` Whole-file scan of a 1 GiB mixed image (generated by `tools/gen_bench_data.py`) finishes ≥ 300 MB/s end-to-end, peak RSS ≤ 150 MiB + caches, `RegionMap` ≤ 1 M blocks, UI stays responsive, cancel ≤ 200 ms — `hnxhex-bench memory --script scan.json`.
7. `AC-M4-07` A gzip stream embedded at 0x10000 in a random blob is found, range-estimated exactly (start/end ± 0 bytes), carved to a new tab and to a file with identical SHA-256 to the original — `ctest -R CarverGolden`.
8. `AC-M4-08` Compress then decompress selection in place round-trips byte-identically for all 7 codecs; a 1 KiB zip bomb expanding past the 4 GiB/100× guard aborts with a clear error and unchanged document — `ctest -R TransformInPlace`.
9. `AC-M4-09` Machine-code heuristics: x86-64, ARM64, ARM/Thumb, RISC-V classification of 64 KiB `.text` samples ≥ 95 % correct, random data flagged as code < 2 % of the time — `ctest -R MachineCodeHeuristics`.
10. `AC-M4-10` `hnxhex-fmt classify <file> --json` prints the ranked candidates and exit code 0; `--scan` prints a region table identical to the Classifier panel list on the same file — `ctest -R CliClassify`.
11. `AC-M4-11` Fuzz smoke (60 s each) on trial decoders, `DetectorRuntime` loader and `StringExtractor` finds no crash under ASan/UBSan — `ctest --preset fuzz -L smoke`.

**Tasks:**

#### M4.01 — BlockStats: SIMD signal extraction
- **Goal:** compute histogram, Shannon entropy, chi-square vs uniform, serial correlation, printable/whitespace/zero/0xFF ratios, longest run, even/odd-zero ratio, Base64/hex-alphabet ratios per block with AVX2/SSE2/NEON + scalar paths.
- **Files:** `src/analysis/stats/Histogram.hpp`, `src/analysis/stats/Histogram.cpp`, `src/analysis/stats/Entropy.hpp`, `src/analysis/stats/Entropy.cpp`, `src/analysis/stats/ChiSquare.hpp`, `src/analysis/stats/ChiSquare.cpp`, `src/analysis/stats/SerialCorrelation.hpp`, `src/analysis/stats/SerialCorrelation.cpp`, `src/analysis/stats/BlockStats.hpp`, `src/analysis/stats/BlockStats.cpp`, `tests/unit/analysis/BlockStatsTests.cpp`
- **Depends:** M0, M1
- **Reqs:** R6.1, R10.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R BlockStats`
- **Done when:** SIMD and scalar paths agree bit-exactly on 1000 random blocks; entropy of `/dev/urandom` 1 MiB ∈ [7.99, 8.0]; all-zero block = 0; throughput ≥ 2 GB/s per thread.

#### M4.02 — CRC engine and reveng catalogue
- **Goal:** a Rocksoft-model parametrized CRC (width 3–64, poly, init, refin/refout, xorout) with slicing-by-8 plus PCLMUL/PMULL folding, and the reveng catalogue as presets.
- **Files:** `src/core/hash/Hasher.hpp`, `src/core/hash/Crc.hpp`, `src/core/hash/Crc.cpp`, `src/core/hash/CrcCatalogue.hpp`, `src/core/hash/CrcCatalogue.cpp`, `tests/unit/hash/CrcTests.cpp`
- **Depends:** M0
- **Reqs:** R9.1, R10.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Crc`
- **Done when:** every catalogued CRC returns its published check value for `"123456789"`; CRC32 ≥ 8 GB/s on the reference machine; custom polynomial via API works for widths 8/16/32/64.

#### M4.03 — Cryptographic and non-cryptographic hashers
- **Goal:** `Hasher` implementations for MD5, SHA-1, SHA-2, SHA-3, BLAKE2b/s (OpenSSL EVP), BLAKE3 (official C, multithread-capable), xxHash (XXH32/64/XXH3), MurmurHash3 and Adler-32, behind one `Hasher` factory.
- **Files:** `src/core/hash/OpenSslHashers.hpp`, `src/core/hash/OpenSslHashers.cpp`, `src/core/hash/Blake3Hasher.cpp`, `src/core/hash/XxHasher.cpp`, `src/core/hash/Murmur3.cpp`, `src/core/hash/HasherFactory.hpp`, `src/core/hash/HasherFactory.cpp`, `cmake/HnxDeps.cmake`, `tests/unit/hash/HasherTests.cpp`
- **Depends:** M4.02
- **Reqs:** R9.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Hasher`
- **Done when:** published test vectors pass for all algorithms; no deprecated OpenSSL API used (`-Werror=deprecated-declarations` clean); streaming in arbitrary chunk sizes equals one-shot.

#### M4.04 — HashJob: multithreaded streaming hashing
- **Goal:** hash a range of a `Snapshot` with several algorithms in a single read pass, chunk-parallel where the algorithm allows (BLAKE3, CRC combine), cancellable with 10 Hz progress.
- **Files:** `src/core/hash/HashJob.hpp`, `src/core/hash/HashJob.cpp`, `tests/unit/hash/HashJobTests.cpp`, `tests/bench/bench_hash.cpp`
- **Depends:** M4.03, M0 (TaskScheduler), M1 (Snapshot)
- **Reqs:** R9.1, R10.4, R10.6
- **Checks:** `cmake --build --preset bench && build/bench/hnx_bench_micro --benchmark_filter=Hash`; `ctest --preset dev -R HashJob`
- **Done when:** AC-M4-02 numbers met; cancel ≤ 200 ms; the result for an edited document (piece tree with 1000 edits) equals the hash of the saved file.

#### M4.05 — Hashes & Checksums panel
- **Goal:** dock panel to pick algorithms (checkbox list + custom CRC dialog), scope (selection/whole), run `HashJob`, show digests with copy, hex/Base64 toggle, compare-with-clipboard and export to text.
- **Files:** `src/ui/docks/hashes/HashesPanel.hpp`, `src/ui/docks/hashes/HashesPanel.cpp`, `src/ui/docks/hashes/CustomCrcDialog.cpp`, `src/ui/actions/ActionIds.hpp`, `tests/ui/HashesPanelTests.cpp`
- **Depends:** M4.04, M1 (docking)
- **Reqs:** R9.1, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R HashesPanel`
- **Done when:** *Analysis ▸ Hashes & Checksums…* opens the dock; hashing a 1 GiB file shows progress and a cancel button; digests match `sha256sum`/`b3sum`/`cksum`.

#### M4.06 — StringExtractor
- **Goal:** streaming extraction of ASCII and UTF-16LE/BE strings (min length, charset filter, line-break policy) from a `Snapshot` with chunk-boundary carry.
- **Files:** `src/analysis/strings/StringExtractor.hpp`, `src/analysis/strings/StringExtractor.cpp`, `tests/unit/analysis/StringExtractorTests.cpp`, `tests/fuzz/StringExtractorFuzz.cpp`
- **Depends:** M1, M0
- **Reqs:** R9.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R StringExtractor`
- **Done when:** strings straddling 64 KiB page boundaries are found exactly once; output equals `strings -a -n 4` for ASCII on the PE/ELF samples; ≥ 1 GB/s ASCII scanning.

#### M4.07 — Strings panel
- **Goal:** dock panel with live-updating table (offset, encoding, length, text), filter, minimum length control, sort, double-click jump and select.
- **Files:** `src/ui/docks/strings/StringsPanel.hpp`, `src/ui/docks/strings/StringsPanel.cpp`, `src/ui/docks/strings/StringsModel.cpp`, `tests/ui/StringsPanelTests.cpp`
- **Depends:** M4.06, M1
- **Reqs:** R9.4, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R StringsPanel`
- **Done when:** 1 M-row model scrolls at 60 Hz (virtualized); jump selects the exact byte range; hits cap at 1 M then count-only.

#### M4.08 — EntropyProfile and Entropy graph panel
- **Goal:** compute a block entropy profile (≤ 4096 bins for the visible width) in the background and draw it in the Entropy / Visualization dock with click-to-jump and zoom.
- **Files:** `src/analysis/visual/EntropyProfile.hpp`, `src/analysis/visual/EntropyProfile.cpp`, `src/ui/docks/visual/EntropyGraphWidget.hpp`, `src/ui/docks/visual/EntropyGraphWidget.cpp`, `src/ui/docks/visual/VisualPanel.hpp`, `src/ui/docks/visual/VisualPanel.cpp`, `tests/unit/analysis/EntropyProfileTests.cpp`
- **Depends:** M4.01, M1
- **Reqs:** R9.3, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R EntropyProfile`
- **Done when:** profile of 1 GiB computed ≥ 1 GB/s multithreaded; graph redraw ≤ 4 ms; clicking a point moves the cursor to that offset; edits invalidate only touched bins.

#### M4.09 — Byte histogram panel and minimap entropy layer
- **Goal:** add a 256-bin histogram tab (selection or whole file, linear/log, byte-class colours) and feed entropy and byte-class summaries into `MinimapScrollBar` as selectable layers.
- **Files:** `src/ui/docks/visual/HistogramWidget.hpp`, `src/ui/docks/visual/HistogramWidget.cpp`, `src/ui/hexview/MinimapScrollBar.cpp`, `src/ui/hexview/MinimapScrollBar.hpp`, `tests/ui/MinimapLayerTests.cpp`
- **Depends:** M4.08, M2 (MinimapScrollBar)
- **Reqs:** R9.3, R2.11
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Histogram|MinimapLayer"`
- **Done when:** layer menu in the minimap context menu toggles entropy/byte-class layers; minimap repaint ≤ 2 ms from cached bins; histogram matches `BlockStats` bin counts.

#### M4.10 — Disassembler (Capstone) and CodeHeuristics
- **Goal:** `Disassembler` interface over Capstone 5.0.x for x86/x64/ARM/Thumb/ARM64/RISC-V/MIPS and `CodeHeuristics` computing decodable coverage, invalid rate, mean instruction length, prologue hits per ISA over a 4 KiB window.
- **Files:** `src/analysis/disasm/Disassembler.hpp`, `src/analysis/disasm/Disassembler.cpp`, `src/analysis/disasm/CodeHeuristics.hpp`, `src/analysis/disasm/CodeHeuristics.cpp`, `cmake/HnxDeps.cmake`, `tests/unit/analysis/DisassemblerTests.cpp`
- **Depends:** M0
- **Reqs:** R9.5, R6.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Disassembler|CodeHeuristics"`
- **Done when:** known byte sequences disassemble to expected mnemonics for each ISA; heuristics on 4 KiB take ≤ 2 ms per ISA; Capstone behind `HNX_VENDOR_CAPSTONE` fallback builds.

#### M4.11 — Disassembly panel
- **Goal:** dock panel showing instructions at the cursor/selection with architecture + mode selector (auto from ELF/PE format if present), synced both ways with the hex view, and *go to branch target*.
- **Files:** `src/ui/docks/disasm/DisasmPanel.hpp`, `src/ui/docks/disasm/DisasmPanel.cpp`, `src/ui/docks/disasm/DisasmModel.cpp`, `tests/ui/DisasmPanelTests.cpp`
- **Depends:** M4.10, M1
- **Reqs:** R9.5, R2.12, R2.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R DisasmPanel`
- **Done when:** selecting a row highlights its bytes in hex and text columns; moving the cursor re-disassembles ≤ 20 ms; branch target jump works; unreadable bytes shown as `??`.

#### M4.12 — Transform codecs: compression
- **Goal:** `hnx::transform::Codec` interface with streaming compress/decompress for zlib, gzip, zstd, lz4 frame, xz/lzma, bzip2 and brotli, with output-size and ratio guards.
- **Files:** `src/core/transform/Codec.hpp`, `src/core/transform/Compressors.hpp`, `src/core/transform/Compressors.cpp`, `cmake/HnxDeps.cmake`, `tests/unit/transform/CompressorTests.cpp`
- **Depends:** M0
- **Reqs:** R3.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Compressor`
- **Done when:** round-trip passes for 0 B, 1 B, 1 MiB random, 64 MiB zeros; corrupt input returns a typed error (never UB); default guard aborts at output > 4 GiB or ratio > 1000:1 unless overridden.

#### M4.13 — Transform codecs: XOR, AES, RC4
- **Goal:** `Crypto` transforms: repeating-key XOR, AES-128/192/256 (ECB, CBC, CTR, GCM via EVP) with key/IV from hex or passphrase (PBKDF2-SHA256), and own RC4.
- **Files:** `src/core/transform/Crypto.hpp`, `src/core/transform/Crypto.cpp`, `tests/unit/transform/CryptoTests.cpp`
- **Depends:** M4.12
- **Reqs:** R3.9, R9.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Crypto`
- **Done when:** NIST SP 800-38A and RFC 6229 vectors pass; GCM tag failure reported distinctly; no legacy OpenSSL provider loaded.

#### M4.14 — In-place compress/decompress/encrypt/decrypt selection ops
- **Goal:** *Tools* menu operations that run a codec over the selection as a background task and replace it as one undoable edit, with options dialog (algorithm, level, key, IV, mode) and size-change preview.
- **Files:** `src/ui/dialogs/TransformDialog.hpp`, `src/ui/dialogs/TransformDialog.cpp`, `src/core/transform/TransformOp.hpp`, `src/core/transform/TransformOp.cpp`, `src/ui/actions/ActionIds.hpp`, `tests/unit/transform/TransformOpTests.cpp`, `tests/ui/TransformDialogTests.cpp`
- **Depends:** M4.12, M4.13, M1 (UndoStack), M2 (byte operations)
- **Reqs:** R3.9, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "TransformOp|TransformDialog|TransformInPlace"`
- **Done when:** AC-M4-08; one Ctrl+Z restores the original bytes; operation is cancellable and the UI never blocks; read-only documents disable the actions with a tooltip reason.

#### M4.15 — Classifier core: Signal, Candidate, Pipeline, scoring
- **Goal:** `Signal`/`Candidate` types, the `Detector` interface (native), `Pipeline` that runs features → candidates → evidence → scoring (per-detector logistic weights) → range estimate → ranked top-5, with per-detector time budgets.
- **Files:** `src/analysis/classifier/Signal.hpp`, `src/analysis/classifier/Detector.hpp`, `src/analysis/classifier/Pipeline.hpp`, `src/analysis/classifier/Pipeline.cpp`, `src/analysis/classifier/Scoring.cpp`, `tests/unit/analysis/PipelineTests.cpp`
- **Depends:** M4.01
- **Reqs:** R6.1, R6.3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Pipeline`
- **Done when:** with two stub detectors ranking, ties and evidence propagate correctly; a detector exceeding its budget is skipped and reported as `timeout` evidence; specific structures beat generic classes on equal score.

#### M4.16 — Trial-decoding detectors
- **Goal:** native detectors for zlib/deflate, gzip, zstd, LZ4 frame, LZMA/XZ and bzip2 that magic-gate, then trial-decode the first 64 KiB and report success, consumed bytes and ratio as evidence and as the range end.
- **Files:** `src/analysis/classifier/detectors/TrialDecode.hpp`, `src/analysis/classifier/detectors/TrialDecode.cpp`, `src/analysis/classifier/detectors/Compressed.cpp`, `tests/golden/classifier/compressed/`, `tests/unit/analysis/TrialDecodeTests.cpp`
- **Depends:** M4.15, M4.12
- **Reqs:** R6.1, R6.2, R6.3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R TrialDecode`
- **Done when:** headerless raw deflate is detected via trial inflate with confidence ≥ 0.8; truncated streams report "valid prefix, N bytes consumed"; 64 KiB trial ≤ 3 ms for each codec.

#### M4.17 — Text detectors
- **Goal:** detectors for ASCII text, UTF-8 validity, UTF-16LE/BE text (even/odd-zero ratio + validity), Base64 blob, hex-text, each with printable ratio and validity-rate evidence.
- **Files:** `src/analysis/classifier/detectors/Text.cpp`, `src/analysis/classifier/detectors/Base64Hex.cpp`, `tests/golden/classifier/text/`, `tests/unit/analysis/TextDetectorTests.cpp`
- **Depends:** M4.15, M4.01
- **Reqs:** R6.1, R6.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R TextDetector`
- **Done when:** UTF-16LE English text vs UTF-8 vs Latin-1 is separated on the corpus; Base64 vs hex vs random alphabet text separated with ≥ 95 % accuracy; line-wrapped Base64 (PEM) range-estimated.

#### M4.18 — Statistical detectors
- **Goal:** detectors for random/encrypted (entropy ≥ 7.9, χ² p-value, serial correlation ≈ 0, no structure hits), zero padding, 0xFF erased flash, and repeating pattern (period detection via autocorrelation).
- **Files:** `src/analysis/classifier/detectors/Statistical.cpp`, `src/analysis/classifier/detectors/Repeating.cpp`, `tests/golden/classifier/statistical/`, `tests/unit/analysis/StatisticalDetectorTests.cpp`
- **Depends:** M4.15, M4.01
- **Reqs:** R6.1, R6.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R StatisticalDetector`
- **Done when:** AES-CTR output and `/dev/urandom` classify "random or encrypted" with confidence ≥ 0.9 while compressed data (trial-decodable) does not; periods 1–4096 detected; erased-flash 0xFF runs ≥ 512 B flagged.

#### M4.19 — Machine-code detectors
- **Goal:** x86-64, ARM64, ARM/Thumb and RISC-V (RV64GC) code detectors using `CodeHeuristics`, with prologue signatures (`endbr64`, `push rbp; mov rbp,rsp`, `stp x29,x30`) as evidence and the ISA as sub-label.
- **Files:** `src/analysis/classifier/detectors/MachineCode.cpp`, `tests/golden/classifier/code/`, `tests/unit/analysis/MachineCodeDetectorTests.cpp`
- **Depends:** M4.15, M4.10
- **Reqs:** R6.1, R6.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R MachineCodeDetector`
- **Done when:** AC-M4-09; ISA confusions (ARM64 vs Thumb) ≤ 5 %; evidence strings quote coverage %, invalid rate and prologue count.

#### M4.20 — Structural and magic detectors (PE DOS, ELF phdr, DER)
- **Goal:** detectors that use `MagicIndex` plus structural validation via the format engine (10 ms/64 KiB budget) for PE DOS header (`MZ` + valid `e_lfanew` → `PE\0\0`), ELF program header table, and DER/ASN.1 (TLV walk with length consistency).
- **Files:** `src/analysis/classifier/detectors/Structural.cpp`, `src/analysis/classifier/detectors/Der.cpp`, `src/format/detect/MagicIndex.cpp`, `tests/golden/classifier/structural/`, `tests/unit/analysis/StructuralDetectorTests.cpp`
- **Depends:** M4.15, M3 (format engine, MagicIndex)
- **Reqs:** R6.1, R6.2, R8.5
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R StructuralDetector`
- **Done when:** a stray `MZ` without valid `e_lfanew` is rejected; truncated ELF reports phdr count consistent with `e_phnum`; DER certificate and PKCS#8 key distinguished from random; evidence names the failing field path.

#### M4.21 — Crypto-constants detector
- **Goal:** detect AES S-box/inverse S-box, SHA-256 K, SHA-512 K, MD5 T, CRC-32/CRC-16 tables via Aho-Corasick over constant prefixes plus table-consistency checks (CRC table regenerated from polynomial).
- **Files:** `src/analysis/classifier/detectors/CryptoConstants.cpp`, `src/analysis/classifier/detectors/CryptoConstantsData.hpp`, `tests/golden/classifier/crypto/`, `tests/unit/analysis/CryptoConstantsTests.cpp`
- **Depends:** M4.15
- **Reqs:** R6.2, R6.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R CryptoConstants`
- **Done when:** constants found in an OpenSSL `libcrypto.so` sample with exact offsets; CRC table polynomial reported in evidence; word-endian variants (LE/BE) both recognised.

#### M4.22 — DetectorRuntime and `.hnxdet.yaml`
- **Goal:** load detector definitions (`when:` feature predicates, magic rules, `validate:` format reference, optional Lua scorer) through the same `FormatRegistry` discovery and hot reload as formats; ship `schemas/hnxdet.schema.json` and the first built-in `detectors/*.hnxdet.yaml`.
- **Files:** `src/analysis/classifier/DetectorRuntime.hpp`, `src/analysis/classifier/DetectorRuntime.cpp`, `schemas/hnxdet.schema.json`, `detectors/zlib.hnxdet.yaml`, `detectors/gzip.hnxdet.yaml`, `detectors/pe-dos-header.hnxdet.yaml`, `src/format/registry/FormatRegistry.cpp`, `tests/unit/analysis/DetectorRuntimeTests.cpp`
- **Depends:** M4.15, M3 (FormatRegistry, LuaSandbox, schema validation)
- **Reqs:** R6.5, R8.5, R8.6, R8.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R DetectorRuntime`; `hnxhex-fmt validate detectors/*.hnxdet.yaml`
- **Done when:** a user detector dropped into `~/.local/share/hnxhex/detectors/` appears in the next classification without restart; invalid detector yields a schema error naming the path; Lua scorer is sandboxed (instruction cap).

#### M4.23 — Segmenter and RegionMap
- **Goal:** CUSUM change-point `Segmenter` over block features and the `RegionMap` interval structure (insert/merge/query/serialize, ≤ 1 M blocks) holding labelled regions with confidence.
- **Files:** `src/analysis/classifier/Segmenter.hpp`, `src/analysis/classifier/Segmenter.cpp`, `src/analysis/classifier/RegionMap.hpp`, `src/analysis/classifier/RegionMap.cpp`, `tests/unit/analysis/SegmenterTests.cpp`, `tests/property/RegionMapProperty.cpp`
- **Depends:** M4.01, M4.15
- **Reqs:** R6.4, R10.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Segmenter|RegionMapProperty"`
- **Done when:** RegionMap behaves like a naive sorted-interval oracle for 10 000 random op sequences; segmenter boundaries on a synthetic concatenation (text|code|random|zeros) land within one block of truth.

#### M4.24 — Whole-file scan job and minimap layer
- **Goal:** background `ScanJob`: MagicIndex pass over the snapshot (≥ 1 GB/s), BlockStats per block, segmentation, per-region detectors, `RegionMap` published incrementally to the UI and drawn as a minimap layer.
- **Files:** `src/analysis/classifier/ScanJob.hpp`, `src/analysis/classifier/ScanJob.cpp`, `src/ui/hexview/MinimapScrollBar.cpp`, `src/ui/docks/classifier/ScanController.cpp`, `tests/unit/analysis/ScanJobTests.cpp`
- **Depends:** M4.23, M4.20, M4.16, M4.09
- **Reqs:** R6.4, R2.11, R10.6, R10.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ScanJob`; `hnxhex-bench memory --file $HNX_BENCH_DATA/mixed-1g.bin --script scan.json`
- **Done when:** AC-M4-06; edits during a scan restart only affected blocks; results from a stale `Snapshot` are discarded.

#### M4.25 — Classifier panel and status-bar verdict
- **Goal:** Classifier dock (ranked candidates with confidence bars, expandable evidence, range, "select range", "apply format") for cursor (4 KiB window, 150 ms debounce) or selection, plus the status-bar verdict field.
- **Files:** `src/ui/docks/classifier/ClassifierPanel.hpp`, `src/ui/docks/classifier/ClassifierPanel.cpp`, `src/ui/docks/classifier/CandidateModel.cpp`, `src/ui/main/StatusBar.cpp`, `tests/ui/ClassifierPanelTests.cpp`
- **Depends:** M4.15, M4.20
- **Reqs:** R6.3, R2.13, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ClassifierPanel|VerdictLatency"`
- **Done when:** AC-M4-05; clicking a candidate selects its estimated range; "apply format" opens the matching format in the Structure panel; status bar shows `label (conf %)`.

#### M4.26 — Carver: to new tab and to file
- **Goal:** introduce `SubrangeSource` (a windowed read/write view of a parent `ByteSource`, reused by M5 partitions) and `Carver`, which extracts a carvable region as `SubrangeSource` tab, as decoded `MemorySource` tab (compressed streams) or streamed to a file with progress/cancel; region-list context menu and bulk "carve all".
- **Files:** `src/analysis/classifier/Carver.hpp`, `src/analysis/classifier/Carver.cpp`, `src/core/source/SubrangeSource.hpp`, `src/core/source/SubrangeSource.cpp`, `src/ui/docks/classifier/RegionListView.cpp`, `src/ui/docks/classifier/CarveDialog.cpp`, `tests/unit/analysis/CarverTests.cpp`
- **Depends:** M4.24, M4.12, M1 (ByteSource, Document)
- **Reqs:** R6.4, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Carver`
- **Done when:** AC-M4-07; carving a 4 GiB region streams in bounded memory (≤ 16 MiB buffer); overwrite prompts before replacing an existing file.

#### M4.27 — `hnxhex-fmt classify` and labelled corpus harness
- **Goal:** CLI subcommand `classify <file> [--offset N --length M] [--scan] [--json]` and the corpus runner `hnxhex-fmt test --classifier <dir>` with a `corpus.json` of expected labels.
- **Files:** `src/cli/hnxhex-fmt/Classify.cpp`, `src/cli/hnxhex-fmt/main.cpp`, `tests/golden/classifier/corpus.json`, `tools/gen_classifier_corpus.py`, `tests/golden/ClassifierCorpusTests.cpp`
- **Depends:** M4.24, M4.22
- **Reqs:** R6.3, R6.4, R8.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "CliClassify|ClassifierCorpus"`
- **Done when:** AC-M4-04 and AC-M4-10; JSON schema for output documented in `docs/formats/REFERENCE.md`; corpus generation deterministic (seeded) and licence-clean (synthetic or CC0).

#### M4.28 — Fuzz targets and classifier/hash benchmarks
- **Goal:** libFuzzer targets for trial decoders, `DetectorRuntime` YAML loader, `StringExtractor` and `Pipeline`; `bench_classifier`; add hash and classifier results to `bench.yml` gate.
- **Files:** `tests/fuzz/TrialDecodeFuzz.cpp`, `tests/fuzz/DetectorLoaderFuzz.cpp`, `tests/fuzz/PipelineFuzz.cpp`, `tests/bench/bench_classifier.cpp`, `.github/workflows/bench.yml`, `.github/workflows/fuzz.yml`
- **Depends:** M4.16, M4.22, M4.06
- **Reqs:** R10.8, R10.4, R6.1
- **Checks:** `cmake --preset fuzz && cmake --build --preset fuzz && ctest --preset fuzz -L smoke`; `cmake --build --preset bench && build/bench/hnx_bench_micro --benchmark_filter=Classifier`
- **Done when:** AC-M4-11; bench gate fails a synthetic 15 % regression in a dry run; seed corpora committed under `tests/fuzz/corpus/`.

### M5 — Disk & image mode (v0.5.0)

**Goal:** open raw block devices and disk-image containers safely and navigate them like a disk tool: privileged access without ever running the GUI as root (udisks2 `OpenDevice`, else `hnxhex-helper` returning an fd), read-only by default with a typed-name write unlock, a sector-aware view, MBR/GPT partition maps, filesystem structure definitions for the 17 listed filesystem families, and native qcow2/VHD/VHDX/VMDK/VDI (+ optional E01) containers whose virtual disk opens in the same disk UI.

**Scope:**
- `HelperProtocol.hpp` (single source of truth), `hnxhex-helper` skeleton (sd-bus, `sd_event`, 60 s idle exit) with `GetCapabilities` and `OpenDevice`, polkit authorization via `sd_bus_query_sender_creds` + `CheckAuthorization`, `--stdio` pkexec fallback; `packaging/dbus|polkit|systemd/` files; `HelperClient` (QtDBus, udisks2 `Block.OpenDevice` first, helper second, `fstat` verification of returned fds).
- `BlockDevice` ioctls (`BLKGETSIZE64`, `BLKSSZGET`, `BLKPBSZGET`, `BLKROGET`), `BlockDeviceSource`, device enumeration (udisks2 ObjectManager, `/sys/class/block` + `/proc/self/mountinfo` fallback), device picker dialog, read-only default + `DiskUnlockDialog` (type device name) → re-open `rw` through second polkit authorization.
- Sector-aware `HexView` mode (offset as `LBA + offset`, sector grid lines, logical/physical sector sizes), Go To `sector:`/`lba:`/`2048s`, sector navigator.
- `PartitionModel`, MBR (primary, extended, EBR chain/logical) and GPT (header LBA 1, entries, backup header at last LBA, CRC32 of header and entry array, primary-vs-backup comparison) definitions, partition export (JSON/CSV + extract to file), Partition Map panel (bar + table, jump, open as tab via `SubrangeSource`), Disk layout preset.
- Filesystem definitions, batch 1: ext2/3/4, FAT12/16/32, exFAT, NTFS (boot sector + `$MFT` record/attribute parsing), ISO 9660, LUKS1/2, LVM2, mdraid, swap, squashfs; batch 2: btrfs, XFS, HFS+, APFS, UDF — each with `interesting:` offsets and golden tests on tiny generated images.
- Containers: native `Qcow2Source` (v2/v3, backing file read-only chain, zlib/zstd clusters), `VhdSource` (fixed, dynamic, differencing read-only), `VhdxSource`, `VmdkSource` (monolithicSparse, monolithicFlat + text descriptor, twoGbMaxExtent read-only), `VdiSource`, `EwfSource` via `dlopen(libewf)` (optional); container header defs under `formats/container/`; image-mode flow opens header tab + virtual-disk tab.

**Out of scope:**
- File browsing/recovery inside filesystems (non-goal for 1.0); writing to containers other than raw images (container sources are read-only in 1.0).
- Process/system memory and the helper's process methods → M6.
- Flatpak/Flathub host-helper packaging details → M10.

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M5-01` Opening a loop device over a 100 GiB sparse file and a 4 TiB `dm-zero` device shows the first sector ≤ 100 ms p95 and size-independent (100 GiB p95 ≤ 1.5 × 1 MiB p95) — `hnxhex-bench open --device /dev/loopN`.
2. `AC-M5-02` The GUI process never has uid 0 and never opens `/dev/*` directly; device fds arrive only via udisks2 or helper (`SCM_RIGHTS`) — `ctest -R HelperClientNoRoot` (asserts `geteuid()!=0`, strace-based open-syscall audit in the integration test).
3. `AC-M5-03` The helper rejects non-block paths, symlinks to non-block nodes, `/dev/mem`, paths outside `/dev`, and unauthorized callers with the typed errors of §8.4; PID/path TOCTOU re-checks pass — `ctest -R HelperValidation` (runs helper with `--stdio` against a fake polkit).
4. `AC-M5-04` Device tabs open `O_RDONLY`; every edit/write action is disabled with the reason until *Edit ▸ Unlock Writing…* succeeds by typing the exact device name; unlock is per session and re-lock is available — `ctest -R DiskUnlock`.
5. `AC-M5-05` MBR with extended chain of 5 logical partitions and GPT (primary + backup) parse exactly; a corrupted GPT header CRC and a mismatching backup are reported with field path and LBA — `hnxhex-fmt test formats/disk/`.
6. `AC-M5-06` Partition Map shows bar + table for MBR and GPT disks incl. free space; double-click jumps; *Open as tab* gives a `SubrangeSource` tab whose byte 0 equals partition byte 0 and that stays read-only for read-only parents — `ctest -R PartitionMapPanel`.
7. `AC-M5-07` Every filesystem/container definition passes its golden tests, validates against `schemas/hnxfmt.schema.json`, and parses its sample within the 10 ms/64 KiB structural budget — `hnxhex-fmt test formats/filesystem/ formats/container/`.
8. `AC-M5-08` Each container reader returns byte-identical virtual disks to `qemu-img convert -O raw` / `vmdk` references for the generated samples (sparse, compressed, backing-file, differencing) — `ctest -R Containers`.
9. `AC-M5-09` Corrupted/hostile container headers (cluster-table loops, huge `L1 size`, BAT cycles, parent chains > 16) return errors and never allocate > 64 MiB or loop — `ctest --preset fuzz -L smoke -R Container`.
10. `AC-M5-10` Disk layout preset docks Partition Map, Structure tree and Sector navigator; layout persists per mode in `$XDG_CONFIG_HOME/hnxhex/layouts/disk.json` — `ctest -R DiskLayoutPreset`.
11. `AC-M5-11` Systemd unit passes `systemd-analyze verify`, polkit policy and D-Bus XML pass `xmllint --noout` with their DTDs, and `systemd-analyze security hnxhex-helper.service` exposure ≤ 2.0 — `ctest -R PackagingLint`.

**Tasks:**

#### M5.01 — HelperProtocol.hpp and D-Bus interface XML
- **Goal:** define the shared helper protocol (method signatures, typed error names, polkit action IDs, JSON-lines framing for `--stdio`) in one header and generate the introspection XML from it.
- **Files:** `src/helper/HelperProtocol.hpp`, `tools/gen_helper_xml.py`, `packaging/dbus/io.github.hydranix.HNxHex.Helper1.xml`, `tests/unit/helper/ProtocolTests.cpp`
- **Depends:** M0
- **Reqs:** R7.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Protocol`; `python3 tools/gen_helper_xml.py --check`
- **Done when:** CI check fails when the XML differs from the header-generated output; all five spine methods and five polkit action IDs present; error names match plan §8.4.

#### M5.02 — hnxhex-helper skeleton: sd-bus, GetCapabilities
- **Goal:** a single-threaded `sd_event` helper claiming `io.github.hydranix.HNxHex.Helper1`, exiting after 60 s idle, implementing `GetCapabilities() -> a{sv}` (version, udisks2 presence, protocol level).
- **Files:** `src/helper/main.cpp`, `src/helper/Helper.hpp`, `src/helper/Helper.cpp`, `src/helper/CMakeLists.txt`, `tests/unit/helper/CapabilitiesTests.cpp`
- **Depends:** M5.01
- **Reqs:** R7.9, D2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Capabilities`; `ldd build/dev/src/helper/hnxhex-helper` links only libsystemd/libc
- **Done when:** run on a private `dbus-daemon --session` test bus, `busctl call … GetCapabilities` returns the dict; idle exit measured 60 ± 2 s (configurable env for tests); no Qt/ICU/yaml symbols linked.

#### M5.03 — Helper OpenDevice with polkit authorization and validation
- **Goal:** implement `OpenDevice(path, writable) -> h` with caller credentials, polkit `CheckAuthorization` (`device-read` auth_admin_keep, `device-write` auth_admin), path canonicalisation, `S_ISBLK` check after `open(O_NOFOLLOW|O_CLOEXEC|O_NONBLOCK-cleared)`, and audit logging to the journal.
- **Files:** `src/helper/OpenDevice.cpp`, `src/helper/Polkit.hpp`, `src/helper/Polkit.cpp`, `src/helper/Audit.cpp`, `tests/unit/helper/OpenDeviceValidationTests.cpp`
- **Depends:** M5.02
- **Reqs:** R7.9, R7.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R HelperValidation`
- **Done when:** AC-M5-03; `writable=true` requires the write action even if the read action is cached; opened fd is verified `S_ISBLK` and re-`fstat`ed against the path's `st_rdev` after open.

#### M5.04 — Packaging files: D-Bus, polkit, systemd
- **Goal:** install-ready policy files exactly as in spine D plus CMake install rules and a lint test.
- **Files:** `packaging/dbus/io.github.hydranix.HNxHex.Helper1.conf`, `packaging/dbus/io.github.hydranix.HNxHex.Helper1.service`, `packaging/systemd/hnxhex-helper.service`, `packaging/polkit/io.github.hydranix.hnxhex.policy`, `src/helper/CMakeLists.txt`, `tests/packaging/lint.sh`
- **Depends:** M5.03
- **Reqs:** R7.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R PackagingLint`
- **Done when:** AC-M5-11; unit has `NoNewPrivileges`, `CapabilityBoundingSet=CAP_SYS_RAWIO CAP_DAC_READ_SEARCH CAP_SYS_PTRACE`, `ProtectSystem=strict`, `PrivateNetwork`, `SystemCallFilter=@system-service`; `cmake --install` places files at the spine D paths.

#### M5.05 — Helper `--stdio` fallback (pkexec)
- **Goal:** `StdioMode` speaking the same methods as JSON lines over an inherited socketpair with `SCM_RIGHTS` fd return, used by `pkexec /usr/lib/hnxhex/hnxhex-helper --stdio` on non-installed builds.
- **Files:** `src/helper/StdioMode.hpp`, `src/helper/StdioMode.cpp`, `src/helper/main.cpp`, `tests/unit/helper/StdioModeTests.cpp`
- **Depends:** M5.03
- **Reqs:** R7.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R StdioMode`
- **Done when:** framed requests > 64 KiB or malformed JSON are rejected; fd round-trips via `SCM_RIGHTS`; helper exits on parent socket close; same validation code path as D-Bus mode (shared `OpenDevice.cpp`).

#### M5.06 — BlockDevice ioctls and BlockDeviceSource
- **Goal:** `BlockDevice` wrappers and a `ByteSource` over a device fd honoring sector alignment, `pread`/`pwrite`, short reads and `EIO` as `Unreadable` ranges.
- **Files:** `src/disk/BlockDevice.hpp`, `src/disk/BlockDevice.cpp`, `src/core/source/BlockDeviceSource.hpp`, `src/core/source/BlockDeviceSource.cpp`, `tests/unit/disk/BlockDeviceSourceTests.cpp`
- **Depends:** M1, M0
- **Reqs:** R3.1, R7.1, R7.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R BlockDevice`
- **Done when:** `caps()` reports logical/physical sector sizes, `isDevice=true`, `ioAlignment`; tested on a loop device created by the test fixture (`losetup` in an unprivileged user namespace, skipped with reason when unavailable) and on a regular file fallback; reads of failing sectors yield `unreadable` ranges, not exceptions.

#### M5.07 — HelperClient: udisks2 OpenDevice + Helper1 fallback
- **Goal:** QtDBus `HelperClient::openBlockDevice(path, mode)` preferring `org.freedesktop.UDisks2.Block.OpenDevice`, falling back to `Helper1.OpenDevice` then to the `pkexec --stdio` path, validating fds with `fstat`.
- **Files:** `src/ui/helperclient/HelperClient.hpp`, `src/ui/helperclient/HelperClient.cpp`, `src/ui/helperclient/Udisks2.cpp`, `tests/ui/HelperClientTests.cpp`
- **Depends:** M5.03, M5.05, M5.06
- **Reqs:** R7.1, R7.9, R3.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "HelperClient"`
- **Done when:** AC-M5-02; with a mock udisks2 service on a private bus the udisks path is chosen; removing it selects the helper; a non-`S_ISBLK` fd is rejected and closed; errors surface human-readable (polkit dismissed, device busy).

#### M5.08 — Device enumeration and device picker
- **Goal:** list drives/blocks (model, serial, WWN, size, partitions, mount points, read-only flag) from udisks2 ObjectManager or `/sys/class/block` + `/proc/self/mountinfo`, shown in *File ▸ Open Disk…* picker with mounted-state warnings.
- **Files:** `src/disk/DeviceEnumerator.hpp`, `src/disk/DeviceEnumerator.cpp`, `src/ui/dialogs/DevicePickerDialog.hpp`, `src/ui/dialogs/DevicePickerDialog.cpp`, `tests/unit/disk/DeviceEnumeratorTests.cpp`
- **Depends:** M5.07
- **Reqs:** R7.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "DeviceEnumerator|DevicePicker"`
- **Done when:** fixture sysfs tree yields expected device list; mounted devices show a warning badge; loop devices and partitions are listed hierarchically; the picker opens a read-only tab and the tab tooltip shows the device path and model.

#### M5.09 — Read-only default and per-session write unlock
- **Goal:** `DiskUnlockDialog` (warning text, device model/size/mounted partitions, user types the device name e.g. `nvme0n1`), re-open `rw` through the second authorization, session-scoped state, re-lock action, tab read-only marker.
- **Files:** `src/ui/dialogs/DiskUnlockDialog.hpp`, `src/ui/dialogs/DiskUnlockDialog.cpp`, `src/ui/main/DocumentTab.cpp`, `src/core/doc/Document.cpp`, `tests/ui/DiskUnlockTests.cpp`
- **Depends:** M5.07, M5.08
- **Reqs:** R7.1, R7.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R DiskUnlock`
- **Done when:** AC-M5-04; saving a device tab uses in-place patching only (no temp+rename); an unlock is not persisted into `session.json`; mounted-partition writes require a second explicit confirmation.

#### M5.10 — Sector-aware HexView mode
- **Goal:** `ViewOptions.sectorSize` from `caps().logicalSector`, offset column `LBA 2048 + 0x1F0`, sector grid lines, physical-sector boundary markers, setting to toggle.
- **Files:** `src/ui/hexview/ViewLayout.cpp`, `src/ui/hexview/ViewLayout.hpp`, `src/ui/hexview/FrameModel.hpp`, `src/ui/hexview/RasterRenderer.cpp`, `src/ui/hexview/RhiRenderer.cpp`, `tests/unit/ui/SectorLayoutTests.cpp`
- **Depends:** M5.06, M2 (RhiRenderer)
- **Reqs:** R7.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R SectorLayout`
- **Done when:** FrameModel contains grid lines every sector for 512 and 4096 sector sizes; offset formatting round-trips through the Go To parser; both renderers pass the screenshot parity test with sector mode on.

#### M5.11 — Go To sector, sector navigator, status fields
- **Goal:** HXE `sector(n)`/`lba:` forms and `2048s` suffix in Go To, a docked Sector Navigator (sector spinner, prev/next sector, LBA ⇄ byte offset), and status-bar sector/LBA field.
- **Files:** `src/core/expr/GotoResolver.cpp`, `src/core/expr/Evaluator.cpp`, `src/ui/docks/partitions/SectorNavigator.hpp`, `src/ui/docks/partitions/SectorNavigator.cpp`, `src/ui/main/StatusBar.cpp`, `tests/unit/expr/SectorGotoTests.cpp`
- **Depends:** M5.10, M3 (HXE field paths)
- **Reqs:** R7.2, R4.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "SectorGoto|SectorNavigator"`
- **Done when:** `sector:2048`, `lba:2048`, `2048s`, `sector:2048+0x1F0` all resolve identically for 512 and 4096 sectors; navigator updates with the cursor ≤ 16 ms.

#### M5.12 — PartitionModel and `exports: partitions` support
- **Goal:** `PartitionModel` (`{index, start_lba, end_lba, size, type_guid_or_id, name, flags, source: mbr|gpt|ebr}`) consuming the `exports: partitions` table of a parsed format def, with overlap/gap/free-space computation.
- **Files:** `src/disk/PartitionModel.hpp`, `src/disk/PartitionModel.cpp`, `src/format/engine/Exports.cpp`, `src/format/schema/Model.hpp`, `schemas/hnxfmt.schema.json`, `tests/unit/disk/PartitionModelTests.cpp`
- **Depends:** M3, M5.06
- **Reqs:** R7.3, R8.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R PartitionModel`; `hnxhex-fmt validate formats/disk/*.hnxfmt.yaml`
- **Done when:** free-space gaps and overlaps computed on 20 synthetic layouts equal an interval oracle; schema documents `exports:`; unknown export names produce a validation error naming the path.

#### M5.13 — MBR definition with extended/logical partitions
- **Goal:** `formats/disk/mbr.hnxfmt.yaml` (boot code, 4 entries, CHS+LBA, signature 0x55AA, protective-MBR flag) plus an EBR chain walker for logical partitions.
- **Files:** `formats/disk/mbr.hnxfmt.yaml`, `formats/disk/ebr.hnxfmt.yaml`, `formats/disk/mbr.tests/`, `src/format/engine/Instances.cpp`, `tests/golden/DiskFormatsTests.cpp`
- **Depends:** M5.12
- **Reqs:** R7.3, R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/disk/mbr.hnxfmt.yaml && ctest --preset dev -R DiskFormats`
- **Done when:** a disk with 4 primaries and a disk with extended + 5 logicals yield the exact table; EBR loops (cycle) stop at 128 entries with a diagnostic; every field has a `description` and `interesting:` offsets.

#### M5.14 — GPT definition with CRC validation and backup comparison
- **Goal:** `formats/disk/gpt.hnxfmt.yaml` with primary header (LBA 1), entry array, backup header at last LBA, `crc32` validation of header and array, and a primary-vs-backup mismatch diagnostic.
- **Files:** `formats/disk/gpt.hnxfmt.yaml`, `formats/disk/gpt.tests/`, `src/format/engine/Process.cpp`, `tests/golden/DiskFormatsTests.cpp`
- **Depends:** M5.12, M5.13
- **Reqs:** R7.3, R8.11
- **Checks:** `hnxhex-fmt test formats/disk/gpt.hnxfmt.yaml`
- **Done when:** AC-M5-05; sector size 512 and 4096 samples both pass; entry GUIDs render in mixed-endian GUID form with well-known type names (EFI System, Linux filesystem, Microsoft basic data).

#### M5.15 — Partition Map panel and Disk layout preset
- **Goal:** dock with a proportional bar (partitions coloured by type, free space hatched, validity badges) and a table; click selects, double-click jumps; ships the *Disk* layout preset (Partition Map, Structure tree, Sector Navigator docked, annotated offsets).
- **Files:** `src/ui/docks/partitions/PartitionMapPanel.hpp`, `src/ui/docks/partitions/PartitionMapPanel.cpp`, `src/ui/docks/partitions/PartitionBarWidget.cpp`, `src/ui/main/LayoutPresets.cpp`, `tests/ui/PartitionMapPanelTests.cpp`
- **Depends:** M5.12, M5.14, M5.11
- **Reqs:** R7.3, R7.5, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "PartitionMapPanel|DiskLayoutPreset"`
- **Done when:** AC-M5-10; bar hit-testing correct for 1 B … 8 TiB disks (log-safe scaling, minimum 3 px slice); keyboard navigable (arrow keys, Enter) with accessible names.

#### M5.16 — Open partition as tab and partition export
- **Goal:** *Open as tab* via `SubrangeSource` (inherits writability/unlock state, offsets shown partition-relative with optional absolute LBA), *Export partition table…* (JSON/CSV) and *Extract partition to file…* streaming with progress/cancel.
- **Files:** `src/ui/docks/partitions/PartitionActions.cpp`, `src/ui/dialogs/ExportPartitionDialog.cpp`, `src/disk/PartitionExport.cpp`, `tests/unit/disk/PartitionExportTests.cpp`, `tests/ui/OpenPartitionTabTests.cpp`
- **Depends:** M5.15, M4.26
- **Reqs:** R7.3, R3.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "PartitionExport|OpenPartitionTab"`
- **Done when:** AC-M5-06; extracted partition SHA-256 equals `dd | sha256sum`; Ctrl+click opens several partitions; closing the parent warns when children are open.

#### M5.17 — Filesystem defs: ext2/3/4
- **Goal:** `formats/filesystem/ext4.hnxfmt.yaml`: superblock (feature flags, UUID, journal), group descriptors (32/64-bit), inode table entries with extent tree/block map, directory entries, journal superblock.
- **Files:** `formats/filesystem/ext4.hnxfmt.yaml`, `formats/filesystem/ext4.tests/`, `tests/golden/FilesystemFormatsTests.cpp`
- **Depends:** M5.12
- **Reqs:** R7.4, R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/filesystem/ext4.hnxfmt.yaml`
- **Done when:** samples made with `mkfs.ext2/ext3/ext4 -d` parse; `interesting:` offsets include superblock (1024), each group descriptor and inode-table start; incompat feature flags decoded by name.

#### M5.18 — Filesystem defs: FAT12/16/32 and exFAT
- **Goal:** FAT BPB/EBPB variants (type decided by cluster count), FAT tables, root dir/short+long entries, FSInfo; exFAT boot region, VBR checksum sector, allocation bitmap/up-case/file directory entries.
- **Files:** `formats/filesystem/fat.hnxfmt.yaml`, `formats/filesystem/exfat.hnxfmt.yaml`, `formats/filesystem/fat.tests/`, `formats/filesystem/exfat.tests/`
- **Depends:** M5.12
- **Reqs:** R7.4, R8.11
- **Checks:** `hnxhex-fmt test formats/filesystem/fat.hnxfmt.yaml formats/filesystem/exfat.hnxfmt.yaml`
- **Done when:** `mkfs.fat -F 12/16/32` and `mkfs.exfat` samples parse with correct variant; exFAT boot checksum validation field present; LFN entries assembled in the tree.

#### M5.19 — Filesystem def: NTFS boot sector and $MFT records
- **Goal:** NTFS boot sector (BPB, MFT LCN, clusters per record), FILE record header with fixup array, attribute list parsing (`$STANDARD_INFORMATION`, `$FILE_NAME`, `$DATA` incl. runlists, `$INDEX_ROOT`) via declarative structure + Lua helper for runlist decoding.
- **Files:** `formats/filesystem/ntfs.hnxfmt.yaml`, `formats/filesystem/ntfs.lua`, `formats/filesystem/ntfs.tests/`
- **Depends:** M5.12, M3 (Lua sandbox)
- **Reqs:** R7.4, R8.11, R8.2
- **Checks:** `hnxhex-fmt test formats/filesystem/ntfs.hnxfmt.yaml`
- **Done when:** `mkfs.ntfs` sample parses `$MFT` record 0–15 with attribute names; fixups applied; runlist Lua helper stays within instruction cap; FILETIME fields mapped to the inspector type.

#### M5.20 — Filesystem defs: ISO 9660 and squashfs
- **Goal:** ISO 9660 volume descriptors (PVD, Joliet SVD, El Torito boot record), path tables, directory records; squashfs 4.0 superblock, compression id, inode/directory/fragment table pointers.
- **Files:** `formats/filesystem/iso9660.hnxfmt.yaml`, `formats/filesystem/squashfs.hnxfmt.yaml`, `formats/filesystem/iso9660.tests/`, `formats/filesystem/squashfs.tests/`
- **Depends:** M5.12
- **Reqs:** R7.4, R8.11
- **Checks:** `hnxhex-fmt test formats/filesystem/iso9660.hnxfmt.yaml formats/filesystem/squashfs.hnxfmt.yaml`
- **Done when:** `xorriso` and `mksquashfs` samples parse; PVD at sector 16 found by `interesting:`; both-endian ISO fields cross-validated.

#### M5.21 — Filesystem defs: LUKS1/2 and LVM2
- **Goal:** LUKS1 header + key slots, LUKS2 binary header + JSON metadata area (displayed as string with JSON sub-view hint), LVM2 label/PV header, metadata area descriptors and text metadata.
- **Files:** `formats/filesystem/luks.hnxfmt.yaml`, `formats/filesystem/lvm2.hnxfmt.yaml`, `formats/filesystem/luks.tests/`, `formats/filesystem/lvm2.tests/`
- **Depends:** M5.12
- **Reqs:** R7.4, R8.11
- **Checks:** `hnxhex-fmt test formats/filesystem/luks.hnxfmt.yaml formats/filesystem/lvm2.hnxfmt.yaml`
- **Done when:** `cryptsetup luksFormat --type luks1/luks2` (test keys, PBKDF minimal) and `pvcreate` samples parse; LUKS2 header checksum (SHA-256) validated; no secret key material appears in goldens beyond test salts.

#### M5.22 — Filesystem defs: mdraid and swap
- **Goal:** mdadm superblock v0.90/1.x (UUID, level, device roles, data offset, bitmap) and Linux swap header (v1, page size detection by signature position, label/UUID).
- **Files:** `formats/filesystem/mdraid.hnxfmt.yaml`, `formats/filesystem/swap.hnxfmt.yaml`, `formats/filesystem/mdraid.tests/`, `formats/filesystem/swap.tests/`
- **Depends:** M5.12
- **Reqs:** R7.4, R8.11
- **Checks:** `hnxhex-fmt test formats/filesystem/mdraid.hnxfmt.yaml formats/filesystem/swap.hnxfmt.yaml`
- **Done when:** superblock found at the 0.90 (end-aligned), 1.0, 1.1, 1.2 locations; swap signature `SWAPSPACE2` at `pagesize-10` detected for 4 KiB and 64 KiB pages.

#### M5.23 — Filesystem defs batch 2a: btrfs and XFS
- **Goal:** btrfs superblock (at 64 KiB, mirrors at 64 MiB/256 GiB), sys_chunk_array, tree-root pointers; XFS superblock, AG headers (AGF/AGI/AGFL), inode core; Lua helpers with budgets for chunk-tree logical→physical lookup.
- **Files:** `formats/filesystem/btrfs.hnxfmt.yaml`, `formats/filesystem/btrfs.lua`, `formats/filesystem/xfs.hnxfmt.yaml`, `formats/filesystem/btrfs.tests/`, `formats/filesystem/xfs.tests/`
- **Depends:** M5.12, M3 (Lua)
- **Reqs:** R7.4, R8.11, R8.2
- **Checks:** `hnxhex-fmt test formats/filesystem/btrfs.hnxfmt.yaml formats/filesystem/xfs.hnxfmt.yaml`
- **Done when:** `mkfs.btrfs`/`mkfs.xfs` 128 MiB-sparse samples parse; btrfs superblock csum (crc32c) validated; Lua helper limited to 1 M instructions per call.

#### M5.24 — Filesystem defs batch 2b: HFS+ and UDF
- **Goal:** HFS+/HFSX volume header (at 1024), catalog/extents/attributes fork data, HFS+ timestamps; UDF anchor volume descriptor pointer (sector 256), volume descriptor sequence, file set descriptor, ICB basics.
- **Files:** `formats/filesystem/hfsplus.hnxfmt.yaml`, `formats/filesystem/udf.hnxfmt.yaml`, `formats/filesystem/hfsplus.tests/`, `formats/filesystem/udf.tests/`
- **Depends:** M5.12
- **Reqs:** R7.4, R8.11
- **Checks:** `hnxhex-fmt test formats/filesystem/hfsplus.hnxfmt.yaml formats/filesystem/udf.hnxfmt.yaml`
- **Done when:** `mkfs.hfsplus` and `mkudffs` samples parse; HFS+ dates map to the Mac-timestamp inspector type; UDF AVDP found at 256, N-256, N.

#### M5.25 — Filesystem def batch 2c: APFS
- **Goal:** APFS container superblock (`NXSB`), checkpoint descriptor area, object header + Fletcher-64 checksum validation, volume superblock (`APSB`), object-map (`omap`) lookup helper in Lua.
- **Files:** `formats/filesystem/apfs.hnxfmt.yaml`, `formats/filesystem/apfs.lua`, `formats/filesystem/apfs.tests/`
- **Depends:** M5.12, M3 (Lua)
- **Reqs:** R7.4, R8.11, R8.2
- **Checks:** `hnxhex-fmt test formats/filesystem/apfs.hnxfmt.yaml`
- **Done when:** sample (generated with `apfs-fuse` test image or a hand-built minimal container, provenance in `tests/samples/PROVENANCE.md`) parses `NXSB` and latest checkpoint; Fletcher-64 reported valid/invalid; unsupported encrypted volumes labelled, not errored.

#### M5.26 — Qcow2Source and qcow2 header def
- **Goal:** read-only `Qcow2Source` (v2/v3, L1/L2 with cache, zero clusters, compressed clusters deflate/zstd, backing-file chain depth ≤ 16, `unreadable` for missing backing) plus `formats/container/qcow2.hnxfmt.yaml`.
- **Files:** `src/disk/Containers/Qcow2Source.hpp`, `src/disk/Containers/Qcow2Source.cpp`, `formats/container/qcow2.hnxfmt.yaml`, `formats/container/qcow2.tests/`, `tests/unit/disk/Qcow2Tests.cpp`
- **Depends:** M5.06, M4.12
- **Reqs:** R3.1, R7.6, R8.11
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Qcow2`; `hnxhex-fmt test formats/container/qcow2.hnxfmt.yaml`
- **Done when:** virtual disk identical to `qemu-img convert -O raw` for fresh, snapshot-free, compressed and backing-file images; hostile L1 sizes rejected; `regions()` reports holes for unallocated clusters.

#### M5.27 — VhdSource and VHD header def
- **Goal:** `VhdSource` for fixed, dynamic (BAT + sector bitmaps) and differencing (read-only, parent locators, chain ≤ 16) disks plus `formats/container/vhd.hnxfmt.yaml` (footer/header/BAT).
- **Files:** `src/disk/Containers/VhdSource.hpp`, `src/disk/Containers/VhdSource.cpp`, `formats/container/vhd.hnxfmt.yaml`, `formats/container/vhd.tests/`, `tests/unit/disk/VhdTests.cpp`
- **Depends:** M5.06
- **Reqs:** R3.1, R7.6, R8.11
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Vhd`
- **Done when:** AC-M5-08 for fixed/dynamic/differencing samples from `qemu-img create -f vpc`; footer checksum validated; missing parent yields `unreadable` + a banner, not a failure.

#### M5.28 — VhdxSource and VHDX header def
- **Goal:** `VhdxSource` (header pair selection by sequence number, region table, metadata table, BAT with payload/sector-bitmap blocks, log replay detection read-only) plus `formats/container/vhdx.hnxfmt.yaml`.
- **Files:** `src/disk/Containers/VhdxSource.hpp`, `src/disk/Containers/VhdxSource.cpp`, `formats/container/vhdx.hnxfmt.yaml`, `formats/container/vhdx.tests/`, `tests/unit/disk/VhdxTests.cpp`
- **Depends:** M5.06
- **Reqs:** R3.1, R7.6, R8.11
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Vhdx`
- **Done when:** dynamic and fixed samples from `qemu-img create -f vhdx` match raw conversion; CRC-32C of headers/region table validated; dirty log flagged with a warning ("not replayed").

#### M5.29 — VmdkSource and VMDK descriptor/header defs
- **Goal:** `VmdkSource` for monolithicSparse, monolithicFlat (+ text descriptor, extent lines) and twoGbMaxExtent read-only; grain directory/table; stream-optimized (deflate) grains; `formats/container/vmdk.hnxfmt.yaml` for the sparse header and descriptor.
- **Files:** `src/disk/Containers/VmdkSource.hpp`, `src/disk/Containers/VmdkSource.cpp`, `src/disk/Containers/VmdkDescriptor.cpp`, `formats/container/vmdk.hnxfmt.yaml`, `formats/container/vmdk.tests/`, `tests/unit/disk/VmdkTests.cpp`
- **Depends:** M5.06, M4.12
- **Reqs:** R3.1, R7.6, R8.11
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Vmdk`
- **Done when:** samples from `qemu-img create -f vmdk -o subformat=monolithicSparse|monolithicFlat|streamOptimized` match raw; extent paths are confined to the descriptor's directory (no `..`, no absolute paths — security rule §8.7).

#### M5.30 — VdiSource and VDI header def
- **Goal:** `VdiSource` (header v1.1, image map, 1 MiB blocks, dynamic/fixed) plus `formats/container/vdi.hnxfmt.yaml`.
- **Files:** `src/disk/Containers/VdiSource.hpp`, `src/disk/Containers/VdiSource.cpp`, `formats/container/vdi.hnxfmt.yaml`, `formats/container/vdi.tests/`, `tests/unit/disk/VdiTests.cpp`
- **Depends:** M5.06
- **Reqs:** R3.1, R7.6, R8.11
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Vdi`
- **Done when:** `qemu-img create -f vdi` dynamic and static samples match raw; magic `0xBEDA107F` and signature validated; block map entries `0xFFFFFFFF/0xFFFFFFFE` mapped to holes.

#### M5.31 — EwfSource via dlopen(libewf)
- **Goal:** optional E01/EWF support: `dlopen("libewf.so.2")` resolved symbols (`libewf_handle_*`), `EwfSource` read-only, graceful "libewf not found" message with install hint, header def for the EVF file header/section chain.
- **Files:** `src/disk/Containers/EwfSource.hpp`, `src/disk/Containers/EwfSource.cpp`, `formats/container/ewf.hnxfmt.yaml`, `formats/container/ewf.tests/`, `tests/unit/disk/EwfTests.cpp`
- **Depends:** M5.06
- **Reqs:** R7.6, R3.1, R8.11
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Ewf`
- **Done when:** without libewf the tab opens the E01 as a plain file with the header def active and a banner explaining the virtual disk is unavailable; with libewf present (test skipped otherwise) the virtual disk hash equals `ewfinfo`'s stored MD5.

#### M5.32 — Image mode opening flow
- **Goal:** *File ▸ Open Disk Image…* detects container type (magic + header def), opens a *container header* tab (structure view) and a *virtual disk* tab (disk-mode UI, read-only), also raw `.img/.dd/.iso`; links the pair (close/activate together option).
- **Files:** `src/ui/main/ImageOpenFlow.hpp`, `src/ui/main/ImageOpenFlow.cpp`, `src/disk/Containers/ContainerFactory.cpp`, `src/ui/main/TabManager.cpp`, `tests/ui/ImageOpenFlowTests.cpp`
- **Depends:** M5.26, M5.27, M5.28, M5.29, M5.30, M5.31, M5.15
- **Reqs:** R7.6, R7.5, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ImageOpenFlow`
- **Done when:** each container type opens as two tabs; the virtual disk tab shows the Partition Map; `.iso` shows ISO 9660 structure; tab titles read `disk.qcow2 (virtual disk)`.

#### M5.33 — Container fuzzing, loop-device integration tests, disk benchmarks
- **Goal:** libFuzzer targets per container, an integration suite creating loop devices and `dm-zero` in a user namespace (CI container privileged job), and `hnxhex-bench open --device` scenarios.
- **Files:** `tests/fuzz/Qcow2Fuzz.cpp`, `tests/fuzz/VhdxFuzz.cpp`, `tests/fuzz/VmdkFuzz.cpp`, `tests/fuzz/VhdVdiFuzz.cpp`, `tests/integration/LoopDeviceTests.cpp`, `src/cli/hnxhex-bench/OpenScenario.cpp`, `.github/workflows/fuzz.yml`
- **Depends:** M5.26, M5.27, M5.28, M5.29, M5.30, M5.07
- **Reqs:** R10.8, R7.1, R7.6
- **Checks:** `ctest --preset fuzz -L smoke -R Container`; `ctest --preset dev -R LoopDevice`; `hnxhex-bench open --device /dev/loop0 --runs 20`
- **Done when:** AC-M5-01 and AC-M5-09; privileged tests are skipped (not failed) when namespaces unavailable and run in the `package.yml` privileged job.

### M6 — Memory mode (v0.6.0)

**Goal:** inspect and (with explicit unlock) patch live process memory and, where the kernel allows, system memory — through the same privilege model as disk mode (fd returned by `hnxhex-helper`, never proxied bytes) — with a process picker, a Memory Regions panel built from `/proc/<pid>/maps`, graceful handling of unreadable pages, refresh/snapshot, and runtime detection that explains exactly why system memory is unavailable.

**Scope:**
- `hnxmemory`: `ProcMaps`, `ProcessList`, `ProcessMemorySource` (unreadable pages as `Unreadable`, unmapped gaps as `Hole`), `SystemMemory` (kcore/devmem/lockdown/`STRICT_DEVMEM` detection), `Snapshotter` (`.hnxsnap`).
- Helper methods `ListProcesses`, `ReadMaps`, `OpenProcessMemory`, `OpenSystemMemory` with `starttime` PID-reuse protection and polkit IDs `process-read`, `process-write`, `system-memory`; `HelperClient` process methods; own-process fast path without privileges (ptrace scope permitting).
- Process picker dialog (own processes from `/proc`, "Show all processes" via helper), Memory Regions panel (address range, perms, offset, dev, inode, path, size; double-click jump; filters), refresh (F5, auto-refresh 500 ms), snapshot to file/tab, process-write unlock (type process name), system-memory UI with explanations, Memory layout preset.

**Out of scope:**
- Debugger features (breakpoints, ptrace attach/stop, thread registers), pointer scanning and memory search by value across snapshots beyond the normal Find (value search already works on any `ByteSource`) → not planned for 1.0.
- Windows/macOS process memory (Linux only); kernel-module based access (rejected, non-goal).
- Flatpak process/system memory (sandbox cannot reach the helper's authority) → M10 documents the limitation.

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M6-01` For a test process with 3 known mappings (rw anon, r-x file, `PROT_NONE` guard), `ProcMaps` parse equals `/proc/<pid>/maps` field for field, and `ProcessMemorySource::regions()` reports guard = `Unreadable`, gaps = `Hole` — `ctest -R ProcessMemorySource`.
2. `AC-M6-02` Reading across an unmapped page returns the readable prefix with the failing range in `ReadResult.unreadable`; the hex view shows `??` placeholders and never throws — `ctest -R ProcMemUnreadable`.
3. `AC-M6-03` PID reuse: after the target exits and a new process reuses the pid (simulated), `OpenProcessMemory` with the old `starttime` fails with `HNX_ERR_STALE_PROCESS`; the helper re-checks `starttime` after `open()` — `ctest -R HelperPidReuse`.
4. `AC-M6-04` Opening a process owned by another uid is denied without polkit auth and succeeds with the cached `process-read` authorization; writing needs `process-write` and the typed-name unlock — `ctest -R ProcessAuth` (fake polkit).
5. `AC-M6-05` `GetCapabilities` reports `kcore`, `devmem`, `lockdown` (`none|integrity|confidentiality`) and `strict_devmem` correctly on 4 fixture environments (mocked `/proc`, `/sys` roots); the UI explains each unavailable case in ≤ 2 sentences with the specific kernel switch — `ctest -R SystemMemoryDetect`.
6. `AC-M6-06` Snapshot of a 512 MiB-RSS process completes streaming with ≤ 32 MiB buffer, writes a `.hnxsnap` that reopens with identical region table and bytes — `ctest -R Snapshotter`.
7. `AC-M6-07` Opening a 128 TiB-address-space process (sparse `/proc/<pid>/mem` view) shows the first region ≤ 100 ms and the Memory Regions panel lists ≥ 10 000 mappings smoothly (60 Hz scroll) — `hnxhex-bench open --pid` and `ctest -R MemRegionsPanelScale`.
8. `AC-M6-08` The GUI process remains non-root and no process-memory file is opened by path in the GUI (only fds from the helper or own-process `/proc/self`-style direct opens) — `ctest -R MemoryNoRoot`.

**Tasks:**

#### M6.01 — ProcMaps parser
- **Goal:** parse `/proc/<pid>/maps` lines into `{start, end, perms rwxp/s, offset, dev, inode, path, deleted}` robustly (paths with spaces, `(deleted)`, `[heap]`, `[vdso]`).
- **Files:** `src/memory/ProcMaps.hpp`, `src/memory/ProcMaps.cpp`, `tests/unit/memory/ProcMapsTests.cpp`, `tests/fuzz/ProcMapsFuzz.cpp`
- **Depends:** M0
- **Reqs:** R7.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ProcMaps`
- **Done when:** golden maps from 5 real processes (recorded fixtures) parse exactly; fuzz smoke 60 s clean; > 100 000 lines parse ≤ 50 ms.

#### M6.02 — ProcessList
- **Goal:** enumerate own processes from `/proc` (pid, uid, starttime from `/proc/<pid>/stat` field 22, comm, cmdline, RSS), handling races and kernel threads.
- **Files:** `src/memory/ProcessList.hpp`, `src/memory/ProcessList.cpp`, `tests/unit/memory/ProcessListTests.cpp`
- **Depends:** M0
- **Reqs:** R7.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ProcessList`
- **Done when:** comm values containing spaces/parentheses parse correctly (`stat` last-`)` rule); fixture `/proc` root injection works for tests; enumeration of 2000 processes ≤ 30 ms.

#### M6.03 — Helper ListProcesses and ReadMaps
- **Goal:** `ListProcesses() -> a(uutss)` and `ReadMaps(pid, starttime) -> s` in the helper with `process-read` authorization, `hidepid`-aware, starttime re-check, output size caps.
- **Files:** `src/helper/ListProcesses.cpp`, `src/helper/ReadMaps.cpp`, `src/helper/HelperProtocol.hpp`, `packaging/polkit/io.github.hydranix.hnxhex.policy`, `tests/unit/helper/ProcessMethodsTests.cpp`
- **Depends:** M5.03, M6.02, M6.01
- **Reqs:** R7.7, R7.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ProcessMethods|HelperPidReuse"`
- **Done when:** `ReadMaps` for a stale starttime fails with `HNX_ERR_STALE_PROCESS`; results truncated at 16 MiB with an explicit flag; every call audit-logged with caller uid/pid.

#### M6.04 — Helper OpenProcessMemory
- **Goal:** `OpenProcessMemory(pid, starttime, writable) -> h` returning an fd for `/proc/<pid>/mem` after polkit (`process-read` auth_admin_keep, `process-write` auth_admin), ptrace-access check semantics preserved, starttime re-verified after `open()`, `O_CLOEXEC`.
- **Files:** `src/helper/OpenProcessMemory.cpp`, `src/helper/Polkit.cpp`, `tests/unit/helper/OpenProcessMemoryTests.cpp`
- **Depends:** M6.03
- **Reqs:** R7.7, R7.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "OpenProcessMemory|ProcessAuth"`
- **Done when:** AC-M6-03 and AC-M6-04; helper refuses its own pid and pid 1 writes; fd is `S_ISREG` on procfs and verified via `fstatfs` magic `PROC_SUPER_MAGIC`.

#### M6.05 — Helper OpenSystemMemory and extended GetCapabilities
- **Goal:** `OpenSystemMemory("kcore"|"devmem") -> h` (polkit `system-memory`, auth_admin) and capability fields (`kcore_present`, `devmem_present`, `lockdown`, `strict_devmem`, `io_strict_devmem`, trial-open result).
- **Files:** `src/helper/OpenSystemMemory.cpp`, `src/helper/Capabilities.cpp`, `src/memory/SystemMemory.hpp`, `src/memory/SystemMemory.cpp`, `tests/unit/memory/SystemMemoryTests.cpp`
- **Depends:** M6.04
- **Reqs:** R7.8, R7.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "SystemMemory"`
- **Done when:** AC-M6-05; `/proc/config.gz` absence handled; `kcore` fd refused when lockdown=confidentiality; no read of `/dev/mem` beyond a 1-byte trial.

#### M6.06 — ProcessMemorySource
- **Goal:** `ByteSource` over the process mem fd with `Mapped|Hole|Unreadable` region model from `ProcMaps`, chunked reads with `EIO`/`EFAULT` mapped to `unreadable`, optional writability, `generation()` bumped by refresh.
- **Files:** `src/memory/ProcessMemorySource.hpp`, `src/memory/ProcessMemorySource.cpp`, `tests/unit/memory/ProcessMemorySourceTests.cpp`
- **Depends:** M6.01, M1
- **Reqs:** R3.1, R7.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ProcessMemorySource|ProcMemUnreadable"`
- **Done when:** AC-M6-01 and AC-M6-02 against a forked test process; `size()` is the highest mapped address (page aligned) so offsets equal virtual addresses; reads > 64 KiB split by region.

#### M6.07 — HelperClient: process and system-memory methods
- **Goal:** QtDBus wrappers for `ListProcesses`, `ReadMaps`, `OpenProcessMemory`, `OpenSystemMemory`, `GetCapabilities`; own-process direct path; `fstat`/`fstatfs` fd validation.
- **Files:** `src/ui/helperclient/HelperClient.hpp`, `src/ui/helperclient/HelperClient.cpp`, `src/ui/helperclient/ProcessApi.cpp`, `tests/ui/HelperClientProcessTests.cpp`
- **Depends:** M6.04, M6.05, M5.07
- **Reqs:** R7.7, R7.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R HelperClientProcess`
- **Done when:** AC-M6-08; a non-procfs fd is rejected; polkit dismissed → typed error shown in the log panel, no crash.

#### M6.08 — Process picker dialog
- **Goal:** *File ▸ Open Process Memory…* dialog: sortable table (pid, name, user, command line, RSS), search box, "Show all processes" toggle (helper), refresh, double-click open read-only.
- **Files:** `src/ui/dialogs/ProcessPickerDialog.hpp`, `src/ui/dialogs/ProcessPickerDialog.cpp`, `src/ui/dialogs/ProcessModel.cpp`, `tests/ui/ProcessPickerTests.cpp`
- **Depends:** M6.07, M6.02
- **Reqs:** R7.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ProcessPicker`
- **Done when:** own processes list without auth; toggling "Show all" triggers one polkit prompt and caches; tab title `firefox (pid 4242)` with tooltip showing cmdline and starttime.

#### M6.09 — Memory Regions panel
- **Goal:** dock listing mappings with permissions chips, backing file, size, filter (readable/writable/executable/file-backed/anon/stack/heap), double-click jump, and region colours mirrored in the minimap.
- **Files:** `src/ui/docks/memregions/MemRegionsPanel.hpp`, `src/ui/docks/memregions/MemRegionsPanel.cpp`, `src/ui/docks/memregions/MemRegionsModel.cpp`, `tests/ui/MemRegionsPanelTests.cpp`
- **Depends:** M6.06, M2 (minimap layers)
- **Reqs:** R7.7, R2.12, R2.11
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "MemRegionsPanel"`
- **Done when:** AC-M6-07 scale test; offset column shows virtual addresses with region name; unreadable regions are greyed and selectable.

#### M6.10 — Refresh and Snapshotter
- **Goal:** F5 invalidates cached pages (visible rows re-read), optional 500 ms auto-refresh of the visible rows with changed-byte flash, and *Snapshot…* streaming all readable regions into a `.hnxsnap` (JSON region table + raw data) openable in a tab as `MemorySource`-like read-only source.
- **Files:** `src/memory/Snapshotter.hpp`, `src/memory/Snapshotter.cpp`, `src/memory/SnapshotSource.cpp`, `src/ui/main/RefreshController.cpp`, `tests/unit/memory/SnapshotterTests.cpp`
- **Depends:** M6.06, M0 (TaskScheduler)
- **Reqs:** R7.7, R10.6, R10.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "Snapshotter|RefreshController"`
- **Done when:** AC-M6-06; cancel stops within 200 ms leaving no partial file; snapshot file refuses regions > 64 GiB without confirmation; auto-refresh disabled automatically when a read takes > 100 ms.

#### M6.11 — Process-write unlock
- **Goal:** unlock flow reusing `DiskUnlockDialog` style: warning, user types the process name, reopen with `writable=true` through `process-write`; writes use `pwrite` on the fd; write failures surface per range.
- **Files:** `src/ui/dialogs/ProcessUnlockDialog.hpp`, `src/ui/dialogs/ProcessUnlockDialog.cpp`, `src/core/doc/Document.cpp`, `tests/ui/ProcessUnlockTests.cpp`
- **Depends:** M6.07, M5.09
- **Reqs:** R7.7, R7.9
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ProcessUnlock`
- **Done when:** writing a byte into a test process's rw page is visible to the process; writing to an `r-x` page either succeeds (kernel permits via `/proc/pid/mem` FOLL_FORCE) with a warning or reports the error; edits save as in-place patch only.

#### M6.12 — System memory UI and detection explanations
- **Goal:** *File ▸ Open System Memory…* showing a capability table (kcore, devmem, lockdown, strict_devmem) with explanations and remediation (e.g. "`/dev/mem` readable only for the first 1 MiB because `CONFIG_STRICT_DEVMEM=y`; reboot with `iomem=relaxed`"), opening `/proc/kcore` as an ELF core with `PT_LOAD` segments as regions.
- **Files:** `src/ui/dialogs/SystemMemoryDialog.hpp`, `src/ui/dialogs/SystemMemoryDialog.cpp`, `src/memory/KcoreSource.cpp`, `tests/ui/SystemMemoryDialogTests.cpp`
- **Depends:** M6.05, M6.07
- **Reqs:** R7.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "SystemMemoryDialog|SystemMemoryDetect"`
- **Done when:** each of the 4 fixture environments shows the expected explanation; kcore regions list kernel virtual ranges; opening is read-only (write unsupported for system memory in 1.0, stated in the dialog).

#### M6.13 — Memory layout preset and mode-aware window state
- **Goal:** the *Memory* layout preset (Memory Regions, Data Inspector, Strings, Disassembly docked), per-mode layout persistence, toolbar variants (refresh/snapshot buttons only in memory tabs).
- **Files:** `src/ui/main/LayoutPresets.cpp`, `src/ui/main/ToolBar.cpp`, `src/ui/main/DocumentTab.cpp`, `tests/ui/MemoryLayoutPresetTests.cpp`
- **Depends:** M6.09, M4.07, M4.11
- **Reqs:** R2.12, R7.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R MemoryLayoutPreset`
- **Done when:** switching between file, disk and memory tabs swaps layout from `$XDG_CONFIG_HOME/hnxhex/layouts/<mode>.json` without flicker (< 100 ms); user changes persist per mode.

#### M6.14 — Memory mode integration tests and fuzzing
- **Goal:** forked-process fixture harness (maps with every region kind), helper `--stdio` integration test for process methods, fuzz target for the `ReadMaps` response parser in the client.
- **Files:** `tests/integration/ProcessFixture.cpp`, `tests/integration/MemoryModeTests.cpp`, `tests/fuzz/ReadMapsResponseFuzz.cpp`, `.github/workflows/ci.yml`
- **Depends:** M6.04, M6.06, M6.07
- **Reqs:** R7.7, R7.9, R10.8
- **Checks:** `ctest --preset dev -R MemoryMode`; `ctest --preset fuzz -L smoke -R ReadMaps`
- **Done when:** AC-M6-01..04 pass in CI under the Arch container with `ptrace_scope` set to 1 and 2 (tests adapt expectations); fuzz smoke clean.

### M7 — Compare & visualization II (v0.7.0)

**Goal:** compare two documents or regions of any size with an insert/delete-aware chunked diff that never loads whole files, shown side by side with synchronized scrolling and a navigable Diff panel, and add the remaining visualizations (digram/trigram dot plots, Hilbert-curve map, bitmap view with pixel format/width/stride) plus YARA scanning whose matches become annotations.

**Scope:**
- `DiffEngine` (anchored, chunked: content-defined anchors, Myers/patience refinement inside anchor gaps, rolling hash resync), `DiffResult` (sorted run list: equal/replace/insert/delete with both offset ranges), cancellation and progress.
- Compare dialog (documents, regions, byte-exact compare with optional ignore-ranges), synchronized side-by-side `HexView` pair (linked scrolling by diff-aligned rows, difference highlighting, gap placeholders for insertions/deletions), Diff panel (list, next/prev diff keyboard, stats).
- `Digram` (256×256 dot plot, 3D trigram projection → 2D density), `Hilbert` (Hilbert curve map coloured by entropy/byte class/classifier verdict), `BitmapDecode` (1/2/4/8 bpp indexed/grey, RGB565, RGB888, BGR888, RGBA8888, BGRA, YUV420 planar, custom stride and width), Visualization dock tabs for all, click-to-jump.
- `YaraScanner` over libyara ≥ 4.5 (rules from file or editor, timeout, module whitelist) → annotations in the `.hnxproj` sidecar and Search Results–style list.

**Out of scope:**
- Diffing of structured trees/format-aware diff (compare of parsed structure) → post-1.0.
- Three-way merge; patch file generation (IPS/BPS) → post-1.0.
- YARA-X and rule authoring IDE → post-1.0 (rules are loaded from files; `hnxhex` offers a plain text editor field only).

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M7-01` Diffing two 1 GiB files that differ by 1000 random insertions/deletions/replacements finishes ≤ 15 s on the reference machine with RSS ≤ 150 MiB + caches and finds all edits exactly (verified against a generator edit script) — `ctest -R DiffGolden`, `hnxhex-bench memory --script diff.json`.
2. `AC-M7-02` Property test: applying the `DiffResult` edit script to file A reproduces file B for 10 000 random pairs (up to 64 KiB, insert/delete/replace/move) — `ctest -R DiffProperty`.
3. `AC-M7-03` Identical 10 GiB sparse files compare ≤ 2 s via hole-aware skip and chunk-hash equality; cancel returns ≤ 200 ms — `ctest -R DiffIdenticalSparse`.
4. `AC-M7-04` Side-by-side view scrolls both panes at ≥ 60 Hz (p99 frame ≤ 16.6 ms at 1440p) over a 10 000-diff result; *next/previous difference* lands on the exact byte — `hnxhex-bench scroll --scenario compare`, `ctest -R CompareView`.
5. `AC-M7-05` Digram of a 64 MiB buffer renders ≤ 150 ms (SIMD/threaded counting ≥ 1 GB/s); trigram density plot ≤ 400 ms; Hilbert map of a 100 GiB sparse file computed from `RegionMap`/sampled blocks ≤ 2 s — `ctest -R "Digram|Hilbert"`, `bench_classifier`.
6. `AC-M7-06` Bitmap view decodes a known 640×480 RGB888 raw buffer pixel-exact for all supported formats and stride settings; a wrong width shows the expected diagonal skew — `ctest -R BitmapDecode`.
7. `AC-M7-07` YARA scan of a 1 GiB file with 10 000 simple rules runs ≥ 150 MB/s, honours a 60 s timeout, and writes one annotation per match with rule name, namespace, tags and string identifier — `ctest -R YaraScanner`.
8. `AC-M7-08` Rules using `import "console"` or other disabled modules fail to load with a clear error naming the module — `ctest -R YaraModuleWhitelist`.

**Tasks:**

#### M7.01 — DiffEngine core: anchors and gap refinement
- **Goal:** compute diffs over two `Snapshot`s using content-defined anchors (rolling hash, 4 KiB average), match unique anchor pairs in order (patience-style LIS), and refine gaps with a bounded Myers O(ND) at byte level.
- **Files:** `src/analysis/diff/DiffEngine.hpp`, `src/analysis/diff/DiffEngine.cpp`, `src/analysis/diff/Anchors.cpp`, `src/analysis/diff/Myers.cpp`, `tests/unit/analysis/DiffEngineTests.cpp`
- **Depends:** M1, M0
- **Reqs:** R9.2, R10.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R DiffEngine`
- **Done when:** single insert, single delete, replace and move of 4 KiB found exactly in 64 KiB inputs; gap refinement bounded to D ≤ 2048 then falls back to "replace" runs.

#### M7.02 — DiffResult, chunked streaming and sparse awareness
- **Goal:** `DiffResult` run list (equal/replace/insert/delete with A and B ranges, compact 24 B per run, ≤ 1 M runs then coalesced), chunked processing in 64 MiB windows with anchor carry-over, and hole-aware equal-skip using `ByteSource::regions()`.
- **Files:** `src/analysis/diff/DiffResult.hpp`, `src/analysis/diff/DiffResult.cpp`, `src/analysis/diff/ChunkedDiff.cpp`, `tests/unit/analysis/ChunkedDiffTests.cpp`
- **Depends:** M7.01, M0 (TaskScheduler)
- **Reqs:** R9.2, R10.6, R10.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "ChunkedDiff|DiffIdenticalSparse"`
- **Done when:** AC-M7-03; results independent of chunk size (64 KiB vs 64 MiB windows produce equivalent edit scripts); runs spanning chunk boundaries merge.

#### M7.03 — Diff property tests, golden corpus and benchmark
- **Goal:** RapidCheck oracle (apply script A→B), golden generator `tools/gen_bench_data.py --diff`, and `bench_diff` throughput benchmark wired into the CI gate.
- **Files:** `tests/property/DiffProperty.cpp`, `tests/golden/DiffGoldenTests.cpp`, `tests/bench/bench_diff.cpp`, `tools/gen_bench_data.py`, `.github/workflows/bench.yml`
- **Depends:** M7.02
- **Reqs:** R9.2, R10.8
- **Checks:** `ctest --preset dev -R "DiffProperty|DiffGolden"`; `build/bench/hnx_bench_micro --benchmark_filter=Diff`
- **Done when:** AC-M7-01 and AC-M7-02; diff throughput ≥ 400 MB/s on near-identical inputs recorded as baseline.

#### M7.04 — Compare dialog
- **Goal:** *Analysis ▸ Compare…* choosing two open documents or one document pair with explicit ranges, options (ignore ranges list, treat holes as equal), starting the background diff with progress and cancel.
- **Files:** `src/ui/dialogs/CompareDialog.hpp`, `src/ui/dialogs/CompareDialog.cpp`, `src/ui/main/CompareController.cpp`, `tests/ui/CompareDialogTests.cpp`
- **Depends:** M7.02, M1
- **Reqs:** R9.2, R10.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R CompareDialog`
- **Done when:** both documents may be device/image/memory tabs; comparing a document with itself short-circuits; edited (unsaved) buffers compare via their `Snapshot`.

#### M7.05 — Synchronized side-by-side compare view
- **Goal:** `CompareView` hosting two `HexView`s with diff-aligned rows (gap rows for insert/delete), linked scrolling/selection, difference highlighting (replace/insert/delete colours, themeable), and inline legend.
- **Files:** `src/ui/hexview/CompareView.hpp`, `src/ui/hexview/CompareView.cpp`, `src/ui/hexview/ViewLayout.cpp`, `src/ui/hexview/FrameModel.hpp`, `tests/ui/CompareViewTests.cpp`
- **Depends:** M7.04, M2 (RhiRenderer)
- **Reqs:** R9.2, R2.8, R10.3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R CompareView`
- **Done when:** AC-M7-04 frame budget; selecting in one pane highlights the aligned bytes in the other; both panes use the same row width and grouping; read-only unless the user detaches the link.

#### M7.06 — Diff panel and navigation
- **Goal:** dock with a virtualized run list (type, A offset, B offset, length), summary stats (bytes equal/changed/inserted/deleted), next/previous diff (F7/Shift+F7), filter by type, export report (text/JSON).
- **Files:** `src/ui/docks/diff/DiffPanel.hpp`, `src/ui/docks/diff/DiffPanel.cpp`, `src/ui/docks/diff/DiffModel.cpp`, `tests/ui/DiffPanelTests.cpp`
- **Depends:** M7.05
- **Reqs:** R9.2, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R DiffPanel`
- **Done when:** 1 M runs scroll at 60 Hz; next-difference lands on the first byte of the next run and updates both panes; report JSON validates against a documented schema.

#### M7.07 — Digram and trigram dot plots
- **Goal:** `Digram` (256×256 count image with log scaling and colour maps) and trigram density (3D point cloud projected with selectable axes/rotation) computed over a selection or whole file with sampling for huge inputs.
- **Files:** `src/analysis/visual/Digram.hpp`, `src/analysis/visual/Digram.cpp`, `src/ui/docks/visual/DigramWidget.cpp`, `src/ui/docks/visual/TrigramWidget.cpp`, `tests/unit/analysis/DigramTests.cpp`
- **Depends:** M4.08, M0
- **Reqs:** R9.3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Digram`
- **Done when:** AC-M7-05 timings; clicking a cell offers "find next occurrence of this byte pair"; plots update on selection change debounced 150 ms.

#### M7.08 — Hilbert-curve map
- **Goal:** Hilbert-curve rendering of a document (each pixel = a block summarising entropy, byte class or classifier verdict), zoom levels, hover tooltip with offset/verdict, click-to-jump.
- **Files:** `src/analysis/visual/Hilbert.hpp`, `src/analysis/visual/Hilbert.cpp`, `src/ui/docks/visual/HilbertWidget.cpp`, `tests/unit/analysis/HilbertTests.cpp`
- **Depends:** M4.23, M4.08
- **Reqs:** R9.3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Hilbert`
- **Done when:** d↔(x,y) mapping verified bijective for orders 1–12; AC-M7-05 timing for 100 GiB sparse; locality property (adjacent d → adjacent pixels) tested.

#### M7.09 — BitmapDecode pixel formats
- **Goal:** pixel format decoders (Grey1/2/4/8, Indexed8 with palette, RGB565, RGB888, BGR888, RGBA8888, BGRA8888, YUV420 planar, YUY2) with width, height-auto, stride, bit order and byte-swap options to `QImage`-free RGBA buffers (core stays Qt-free).
- **Files:** `src/analysis/visual/BitmapDecode.hpp`, `src/analysis/visual/BitmapDecode.cpp`, `tests/unit/analysis/BitmapDecodeTests.cpp`
- **Depends:** M0
- **Reqs:** R9.3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R BitmapDecode`
- **Done when:** AC-M7-06 pixel-exact on generated fixtures; stride ≠ width*bpp handled; truncated last row padded with a visible marker colour.

#### M7.10 — Visualization panel: bitmap view and tab assembly
- **Goal:** Bitmap tab with controls (format, width slider, stride, offset, zoom, palette) rendered from the cursor/selection with live update, plus assembly of Entropy, Histogram, Digram, Trigram, Hilbert and Bitmap tabs in the Visualization dock.
- **Files:** `src/ui/docks/visual/BitmapWidget.hpp`, `src/ui/docks/visual/BitmapWidget.cpp`, `src/ui/docks/visual/VisualPanel.cpp`, `tests/ui/VisualPanelTests.cpp`
- **Depends:** M7.07, M7.08, M7.09
- **Reqs:** R9.3, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R VisualPanel`
- **Done when:** changing width by arrow keys re-renders ≤ 30 ms for 4 MiB; "send to bitmap view" context action from the hex view selects the offset; dock layout persists tab choice.

#### M7.11 — YaraScanner
- **Goal:** libyara ≥ 4.5 wrapper: compile rules from files/text with include restrictions, module whitelist (`pe`, `elf`, `math`, `hash`, `magic` off), streaming scan via block iterator over a `Snapshot`, timeout and match cap.
- **Files:** `src/analysis/yara/YaraScanner.hpp`, `src/analysis/yara/YaraScanner.cpp`, `cmake/HnxDeps.cmake`, `tests/unit/analysis/YaraScannerTests.cpp`, `tests/fuzz/YaraRuleFuzz.cpp`
- **Depends:** M1, M0
- **Reqs:** R9.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "YaraScanner|YaraModuleWhitelist"`
- **Done when:** AC-M7-07 and AC-M7-08; scans via the block-iterator never map the whole file; rule compile errors carry file:line; fuzz smoke on the rule compiler clean.

#### M7.12 — YARA UI and annotations
- **Goal:** *Analysis ▸ YARA Scan…* dialog (rule file(s), scope), results in a list in the Search Results dock, and conversion of matches into range annotations (name = rule, colour by tag, comment = namespace/strings) in `.hnxproj`.
- **Files:** `src/ui/dialogs/YaraDialog.hpp`, `src/ui/dialogs/YaraDialog.cpp`, `src/core/project/Annotation.cpp`, `src/ui/docks/searchresults/YaraResultsModel.cpp`, `tests/ui/YaraDialogTests.cpp`
- **Depends:** M7.11, M2 (annotations, Search Results)
- **Reqs:** R9.6, R4.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R YaraDialog`
- **Done when:** a 3-rule test file annotates expected ranges; re-scan replaces previous YARA annotations (tagged `source: yara`) and leaves user annotations untouched; annotations appear in the minimap.

#### M7.13 — Compare and visualization fuzz/benchmark closure
- **Goal:** fuzz targets for `DiffEngine` (random pair + chunk size) and `BitmapDecode`, `bench_visual` benchmarks and `hnxhex-bench scroll --scenario compare`.
- **Files:** `tests/fuzz/DiffEngineFuzz.cpp`, `tests/fuzz/BitmapDecodeFuzz.cpp`, `tests/bench/bench_visual.cpp`, `src/cli/hnxhex-bench/CompareScenario.cpp`, `.github/workflows/fuzz.yml`
- **Depends:** M7.05, M7.10, M7.03
- **Reqs:** R10.8, R9.2, R9.3
- **Checks:** `ctest --preset fuzz -L smoke -R "Diff|Bitmap"`; `cmake --build --preset bench && build/bench/hnx_bench_micro --benchmark_filter=Visual`
- **Done when:** AC-M7-04 and AC-M7-05 measured and recorded in the baseline; fuzz smoke 60 s each clean under ASan/UBSan.

### M8 — Format library & extension views (v0.8.0)

**Goal:** complete the shipped format catalogue (everything listed in prompt §3.8 that batch A, M5 and the disk milestones did not cover), add the documented custom-view API so definitions can register image previews, string/import/export tables, disassembly at entry, PCM waveform, colour palette and hex sub-views, finish the Lua script API, and expand the classifier detectors to the full verdict catalogue.

**Scope:**
- View API: `views:` section in `.hnxfmt.yaml` (`ViewSpec.hpp`, data-only), schema + validator support, view host dock in `hnxui`, built-in view kinds `image`, `string_table`, `table` (imports/exports), `disassembly`, `waveform`, `palette`, `hexview` (sub-view of a field's byte range).
- Script API completion: `hnx.read/seek/peek`, `hnx.decompress(codec, bytes, limit)`, `hnx.hash`, `hnx.emit_field/emit_node`, `hnx.warn/error` with field path + offset, `hnx.view.*`, `string.unpack` helpers, deterministic limits; remaining items from AUTHORING.md's "planned" list.
- Detector expansion: PE section table, image pixel data, audio PCM, X.509, compressed archive member, and every remaining verdict in prompt §3.6.
- Format batch B (one or more formats per task, each with golden tests): TIFF, WebP, ICO/CUR, PSD, bzip2, xz, zstd, lz4 frame, 7z, RAR4/5, cpio, ar, PE rest (resources, relocations, TLS, debug/PDB, .NET CLR), ELF rest (symbols, dynamic, notes), Mach-O + fat, DEX, Java class, WebAssembly, LNK, PDF (xref + objects), OLE2/CFB, OOXML, SQLite pages/B-tree, AVI, MP3/ID3v2, FLAC, Ogg, ISO BMFF/MP4/MOV, Matroska/EBML, TTF/OTF/WOFF/WOFF2, pcap/pcapng, DER/ASN.1/X.509, UEFI firmware volumes.
- Catalogue governance: provenance + licence audit of every sample (`tests/samples/PROVENANCE.md`), catalogue coverage check script, REFERENCE.md/AUTHORING.md updates, fuzz target per parser family.

**Out of scope:**
- Executing or rendering embedded content (JavaScript in PDF, macros in OLE2) — structure display only.
- Decompression of 7z/RAR contents into the Structure panel beyond header streams (carving to tab is via classifier M4).
- Full ASN.1 schema-driven decoding (OIDs are named from a built-in table; arbitrary schemas post-1.0).
- Third-party bundled `.ksy` library (importer exists since M3; bundling decisions follow the licence audit in M8.30).

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M8-01` Every format named in prompt §3.8 has a definition under `formats/<category>/` that validates against `schemas/hnxfmt.schema.json` and passes its golden tests — `tools/check_catalogue.py` (compares the checklist in `docs/formats/CATALOGUE.md` with `hnxhex-fmt list`) and `hnxhex-fmt test formats/`.
2. `AC-M8-02` Each format has ≥ 2 golden samples (minimal valid + feature-rich) plus ≥ 1 truncated/corrupt sample whose expected JSON reports an error naming field path and offset — `hnxhex-fmt test formats/` with `--require-negative`.
3. `AC-M8-03` Structure parsing stays within budget: ≤ 10 ms/64 KiB for detection-time validation, ≤ 200 000 materialised nodes per document, 100 MiB sample parses lazily with first tree level ≤ 50 ms — `bench_parse`.
4. `AC-M8-04` The view API renders all 7 view kinds from definitions without any C++ per format: PNG → image, PE → imports table + disassembly at entry, WAV → waveform, GIF/BMP → palette, ELF → string table — `ctest -R "ViewApi|ViewHost"` and Wayland UI smoke screenshots.
5. `AC-M8-05` Classifier full verdict catalogue: corpus accuracy top-1 ≥ 90 % / top-3 ≥ 98 % over all verdicts of prompt §3.6 (≥ 600 samples) with no verdict at 0 samples — `hnxhex-fmt test --classifier tests/golden/classifier`.
6. `AC-M8-06` Lua scripts cannot access `io`, `os`, `package`, `debug`, cannot loop forever (instruction cap 50 M), cannot allocate > 64 MiB, and script errors report script name + line + field path — `ctest -R LuaSandbox`.
7. `AC-M8-07` Every parser family has a libFuzzer target; 10-minute smoke per target is clean under ASan+UBSan; no sample parse exceeds 512 MiB RSS — `ctest --preset fuzz -L smoke`.
8. `AC-M8-08` Licence audit: every file in `tests/samples/` has a PROVENANCE row (source, SPDX licence, generator command); CI fails on missing rows — `python3 tools/check_provenance.py`.

**Tasks:**

#### M8.01 — `views:` schema section and ViewSpec model
- **Goal:** define the data-only view API (`views: [{id, kind, title, source: <field path / expr>, options}]`) in `ViewSpec.hpp`, loader support and JSON-Schema definitions for all 7 kinds.
- **Files:** `src/format/views/ViewSpec.hpp`, `src/format/schema/Loader.cpp`, `src/format/schema/Model.hpp`, `src/format/schema/Validate.cpp`, `schemas/hnxfmt.schema.json`, `tests/unit/format/ViewSpecTests.cpp`
- **Depends:** M3
- **Reqs:** R8.4, R8.7
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ViewSpec`; `hnxhex-fmt schema --check`
- **Done when:** invalid view kind or missing `source` yields an error naming the YAML path; schema regenerated deterministically; unknown options rejected with the list of allowed ones.

#### M8.02 — View host dock and hex sub-view
- **Goal:** a `ViewHost` dock that instantiates views for the active format result on structure selection/auto-apply, with `hexview` kind (read-only sub-`HexView` over a field's range via `SubrangeSource`).
- **Files:** `src/ui/docks/structure/ViewHost.hpp`, `src/ui/docks/structure/ViewHost.cpp`, `src/ui/docks/structure/HexSubView.cpp`, `src/ui/actions/ActionIds.hpp`, `tests/ui/ViewHostTests.cpp`
- **Depends:** M8.01, M3 (Structure panel)
- **Reqs:** R8.4, R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ViewHost`
- **Done when:** views appear as tabs inside the host (View ▸ Format Views); switching documents swaps views; a view exception is caught and shown inline, never crashing the app.

#### M8.03 — Image preview view
- **Goal:** `image` view kind decoding embedded PNG/JPEG/GIF/BMP/WebP/ICO payloads (via Qt image plugins in `hnxui` only, with size caps 64 Mpx) or raw pixel buffers via `BitmapDecode`, with zoom/fit and metadata overlay.
- **Files:** `src/ui/docks/structure/views/ImageView.hpp`, `src/ui/docks/structure/views/ImageView.cpp`, `formats/image/png.hnxfmt.yaml`, `formats/image/bmp.hnxfmt.yaml`, `tests/ui/ImageViewTests.cpp`
- **Depends:** M8.02, M7.09
- **Reqs:** R8.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ImageView`
- **Done when:** PNG/BMP definitions gain `views:` entries and show previews; truncated images show partial decode with a notice; decompression-bomb dimension guard triggers on 100 000×100 000 headers.

#### M8.04 — String table and table views (imports/exports)
- **Goal:** `string_table` (array of offsets/strings, filter, jump) and `table` (columns bound to array element fields: imports, exports, sections) view kinds with sort/filter/double-click-jump.
- **Files:** `src/ui/docks/structure/views/TableView.hpp`, `src/ui/docks/structure/views/TableView.cpp`, `src/ui/docks/structure/views/StringTableView.cpp`, `formats/executable/pe.hnxfmt.yaml`, `formats/executable/elf.hnxfmt.yaml`, `tests/ui/TableViewTests.cpp`
- **Depends:** M8.02
- **Reqs:** R8.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "TableView|StringTableView"`
- **Done when:** PE imports/exports and ELF `.dynstr`/section names show in views; 100 000-row tables virtualize at 60 Hz; row jump selects the field range.

#### M8.05 — Disassembly-at-entry and colour palette views
- **Goal:** `disassembly` view kind (start/length expressions, arch from format, shows `DisasmPanel` model embedded) and `palette` view kind (array of RGB/RGBA/BGR colours as swatch grid).
- **Files:** `src/ui/docks/structure/views/DisasmView.cpp`, `src/ui/docks/structure/views/PaletteView.cpp`, `formats/image/gif.hnxfmt.yaml`, `formats/executable/pe.hnxfmt.yaml`, `tests/ui/DisasmPaletteViewTests.cpp`
- **Depends:** M8.02, M4.11
- **Reqs:** R8.4, R9.5
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "DisasmView|PaletteView"`
- **Done when:** PE view disassembles from `AddressOfEntryPoint` (RVA → file offset mapped) and ELF from `e_entry`; GIF global colour table shows 2–256 swatches; clicking a swatch selects its bytes.

#### M8.06 — PCM waveform view
- **Goal:** `waveform` view kind (sample format, channels, rate, offset, length expression) drawing min/max envelope with zoom and playback-free scrubbing that selects the byte range.
- **Files:** `src/ui/docks/structure/views/WaveformView.hpp`, `src/ui/docks/structure/views/WaveformView.cpp`, `src/analysis/visual/PcmDecode.cpp`, `formats/media/wav.hnxfmt.yaml`, `tests/ui/WaveformViewTests.cpp`
- **Depends:** M8.02
- **Reqs:** R8.4
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R WaveformView`
- **Done when:** 8/16/24/32-bit int and 32/64-bit float PCM, mono/stereo render correctly on generated sine fixtures; a 1 GiB WAV renders its envelope ≤ 300 ms (block min/max cache).

#### M8.07 — Script API completion: I/O, decompression, hashing
- **Goal:** finish the `hnx.*` Lua API: `read/peek/seek/tell/size`, `decompress(codec, offset, len, limit)`, `hash(algo, offset, len)`, `crc(preset,…)`, `string.unpack` helpers, deterministic error objects with field path + offset.
- **Files:** `src/format/script/LuaApi.cpp`, `src/format/script/LuaSandbox.cpp`, `src/format/script/ScriptCache.cpp`, `docs/formats/REFERENCE.md`, `tests/unit/format/LuaApiTests.cpp`
- **Depends:** M3, M4.12, M4.03
- **Reqs:** R8.2, R8.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "LuaApi|LuaSandbox"`
- **Done when:** AC-M8-06; `decompress` honours output limit and ratio guard; scripts see a read-only snapshot; every API function documented in REFERENCE.md with example (docs lint passes).

#### M8.08 — Script API completion: emit, views, diagnostics
- **Goal:** `hnx.emit_field/emit_node/emit_array`, `hnx.warn/error(path, msg)`, `hnx.view.table/…` helpers, `hnx.define_type`, `hnx.import(id)` of other definitions, plus script-defined `process:` transforms.
- **Files:** `src/format/script/LuaApi.cpp`, `src/format/engine/Process.cpp`, `src/format/engine/Parser.cpp`, `tests/golden/script/`, `tests/unit/format/LuaEmitTests.cpp`
- **Depends:** M8.07, M8.01
- **Reqs:** R8.2, R8.4, R8.10
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R "LuaEmit|ScriptGolden"`
- **Done when:** a decompress-then-parse sample (zlib-wrapped struct) parses; emitted nodes count against the 200 000 node cap; recursion depth limit 64 enforced with a path-naming error.

#### M8.09 — Detector expansion A: image pixel data, audio PCM, entropy-class refinements
- **Goal:** detectors for image pixel data (row-correlation + stride autodetect, reports width/format guess) and audio PCM (sample smoothness, 8/16-bit, channel interleave) with parameters feeding "send to bitmap/waveform view".
- **Files:** `src/analysis/classifier/detectors/PixelData.cpp`, `src/analysis/classifier/detectors/AudioPcm.cpp`, `tests/golden/classifier/media/`, `tests/unit/analysis/MediaDetectorTests.cpp`
- **Depends:** M4.15, M7.09
- **Reqs:** R6.2
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R MediaDetector`
- **Done when:** raw RGB888 640×480 and 16-bit stereo 44.1 kHz fixtures labelled with ≥ 0.8 confidence and correct width/channel hints; random data and text are not labelled (false positive < 2 %).

#### M8.10 — Detector expansion B: PE section table, X.509, compressed archive member, remaining verdicts
- **Goal:** detectors via `.hnxdet.yaml` + format validation for PE section table (M3 PE core def), X.509 certificate (DER/PEM; certificate shape checked with the M4.20 DER TLV walker, no dependency on the later X.509 definition), compressed archive member (ZIP local header, 7z/RAR/tar block), and every remaining prompt §3.6 verdict not yet present, completing the catalogue list in `docs/formats/CATALOGUE.md`.
- **Files:** `detectors/pe-section-table.hnxdet.yaml`, `detectors/x509.hnxdet.yaml`, `detectors/archive-member.hnxdet.yaml`, `detectors/*.hnxdet.yaml`, `tests/golden/classifier/corpus.json`, `docs/formats/CATALOGUE.md`
- **Depends:** M4.22, M4.20, M3 (PE core definition)
- **Reqs:** R6.2, R8.5
- **Checks:** `hnxhex-fmt validate detectors/*.hnxdet.yaml && ctest --preset dev -R ClassifierCorpus`
- **Done when:** AC-M8-05 catalogue completeness check (every verdict label has ≥ 1 detector and ≥ 20 corpus samples); detectors use only the documented `.hnxdet` features (no native code).

#### M8.11 — Formats: TIFF and WebP
- **Goal:** TIFF (II/MM, BigTIFF, IFD chain, tag table with names, SubIFD/EXIF/GPS) and WebP (RIFF container, VP8/VP8L/VP8X, ANIM/ANMF, EXIF/XMP/ICCP chunks).
- **Files:** `formats/image/tiff.hnxfmt.yaml`, `formats/image/webp.hnxfmt.yaml`, `formats/image/tiff.tests/`, `formats/image/webp.tests/`
- **Depends:** M3, M8.01
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/image/tiff.hnxfmt.yaml formats/image/webp.hnxfmt.yaml`
- **Done when:** AC-M8-02 for both; IFD cycles terminate; TIFF tag names/types cover baseline + EXIF tag sets.

#### M8.12 — Formats: ICO/CUR and PSD
- **Goal:** ICO/CUR directory + embedded BMP/PNG entries (image views); PSD header, colour mode data, image resources, layer/mask section, channel info.
- **Files:** `formats/image/ico.hnxfmt.yaml`, `formats/image/psd.hnxfmt.yaml`, `formats/image/ico.tests/`, `formats/image/psd.tests/`
- **Depends:** M3, M8.03
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/image/ico.hnxfmt.yaml formats/image/psd.hnxfmt.yaml`
- **Done when:** AC-M8-02; ICO entries preview via `image` view; PSD big-endian fields and PSB (version 2) variant handled.

#### M8.13 — Formats: bzip2, xz, zstd, lz4 frame
- **Goal:** stream/frame structures: bzip2 stream header + block magics, xz stream header/block header/index/footer (varints), zstd frame header/block headers/skippable frames, LZ4 frame descriptor/blocks/checksums.
- **Files:** `formats/archive/bzip2.hnxfmt.yaml`, `formats/archive/xz.hnxfmt.yaml`, `formats/archive/zstd.hnxfmt.yaml`, `formats/archive/lz4.hnxfmt.yaml`, `formats/archive/xz.tests/`, `formats/archive/zstd.tests/`
- **Depends:** M3, M4.12
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/archive/bzip2.hnxfmt.yaml formats/archive/xz.hnxfmt.yaml formats/archive/zstd.hnxfmt.yaml formats/archive/lz4.hnxfmt.yaml`
- **Done when:** AC-M8-02; xz index CRC32 and zstd frame header checksum validated; compressed payload shown as opaque `bytes` with a "decompress" instance guarded by the 4 GiB ratio limit.

#### M8.14 — Formats: 7z and RAR4/5
- **Goal:** 7z signature header, next-header database (property IDs, encoded header folder), RAR4 block headers and RAR5 (vint, header types, extra areas).
- **Files:** `formats/archive/7z.hnxfmt.yaml`, `formats/archive/rar.hnxfmt.yaml`, `formats/archive/7z.tests/`, `formats/archive/rar.tests/`
- **Depends:** M3, M8.07
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/archive/7z.hnxfmt.yaml formats/archive/rar.hnxfmt.yaml`
- **Done when:** AC-M8-02; 7z start-header CRC validated; RAR5 vint parsing via HXE helper; encoded (LZMA-compressed) 7z header decoded through `hnx.decompress`.

#### M8.15 — Formats: cpio and ar
- **Goal:** cpio (newc, crc, odc, binary) entry chain with trailer; `ar` (common + GNU/BSD long-name tables, symbol table) including `.deb` and static library samples.
- **Files:** `formats/archive/cpio.hnxfmt.yaml`, `formats/archive/ar.hnxfmt.yaml`, `formats/archive/cpio.tests/`, `formats/archive/ar.tests/`
- **Depends:** M3
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/archive/cpio.hnxfmt.yaml formats/archive/ar.hnxfmt.yaml`
- **Done when:** AC-M8-02; `find | cpio -o -H newc` and `ar rcs` samples parse; padding/alignment rules covered by goldens.

#### M8.16 — Formats: PE rest A (resources, relocations, TLS)
- **Goal:** extend `pe.hnxfmt.yaml` (M3 core) with resource directory tree (types, names, languages, data entries, VERSIONINFO), base relocation blocks, TLS directory and callbacks.
- **Files:** `formats/executable/pe.hnxfmt.yaml`, `formats/executable/pe-resources.hnxfmt.yaml`, `formats/executable/pe.tests/`
- **Depends:** M3, M8.04
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/executable/pe.hnxfmt.yaml`
- **Done when:** AC-M8-02; resource tree depth limit 8 with cycle protection; relocation entries typed (`HIGHLOW`, `DIR64`); PE32 and PE32+ samples pass.

#### M8.17 — Formats: PE rest B (debug/PDB, .NET CLR)
- **Goal:** debug directory (CodeView RSDS/NB10 → PDB path + GUID, POGO, repro), COM descriptor (CLR header), metadata root, stream headers (`#~`, `#Strings`, `#GUID`), table rows count.
- **Files:** `formats/executable/pe-debug.hnxfmt.yaml`, `formats/executable/pe-clr.hnxfmt.yaml`, `formats/executable/pe-clr.tests/`
- **Depends:** M8.16, M8.07
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/executable/pe-debug.hnxfmt.yaml formats/executable/pe-clr.hnxfmt.yaml`
- **Done when:** AC-M8-02; RSDS GUID shown in inspector GUID form; CLR metadata streams located and named; stripped and non-.NET PEs report "absent" without errors.

#### M8.18 — Formats: ELF rest (symbols, dynamic, notes)
- **Goal:** extend `elf.hnxfmt.yaml` with symbol tables (`.symtab`, `.dynsym`, versioned symbols), dynamic section tags, notes (`NT_GNU_BUILD_ID`, ABI tag, properties), relocation tables (RELA/REL).
- **Files:** `formats/executable/elf.hnxfmt.yaml`, `formats/executable/elf-notes.hnxfmt.yaml`, `formats/executable/elf.tests/`
- **Depends:** M3, M8.04
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/executable/elf.hnxfmt.yaml`
- **Done when:** AC-M8-02; 32/64-bit LE/BE samples (x86-64, AArch64, MIPS BE) pass; symbol names resolve through string tables lazily; `st_info` bitfields decoded.

#### M8.19 — Formats: Mach-O and fat binaries
- **Goal:** Mach-O 32/64 header, load commands (segments/sections, dylib, symtab, dyld info/chained fixups, build version, UUID, code signature blob header) and fat/universal (32/64-bit arch tables).
- **Files:** `formats/executable/macho.hnxfmt.yaml`, `formats/executable/macho-fat.hnxfmt.yaml`, `formats/executable/macho.tests/`
- **Depends:** M3
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/executable/macho.hnxfmt.yaml formats/executable/macho-fat.hnxfmt.yaml`
- **Done when:** AC-M8-02; fat binary entries open as sub-structures at `offset`; both endiannesses (`FEEDFACE/CEFAEDFE`) detected.

#### M8.20 — Formats: DEX, Java class, WebAssembly
- **Goal:** DEX header + id tables + map list; Java class constant pool/fields/methods/attributes (Code, StackMapTable names only); WebAssembly sections (type, import, function, export, code, custom `name`) with LEB128 sizes.
- **Files:** `formats/executable/dex.hnxfmt.yaml`, `formats/executable/java-class.hnxfmt.yaml`, `formats/executable/wasm.hnxfmt.yaml`, `formats/executable/dex.tests/`, `formats/executable/wasm.tests/`
- **Depends:** M3
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/executable/dex.hnxfmt.yaml formats/executable/java-class.hnxfmt.yaml formats/executable/wasm.hnxfmt.yaml`
- **Done when:** AC-M8-02; DEX Adler-32 + SHA-1 signature validated; constant-pool 8-byte-entry double slot rule handled; wasm LEB128 over-long encodings flagged.

#### M8.21 — Formats: LNK and OLE2/CFB
- **Goal:** Windows shortcut (ShellLinkHeader, LinkTargetIDList, LinkInfo, StringData, extra data blocks) and OLE2/CFB (header, FAT/miniFAT/DIFAT chains, directory entries as tree, doc/xls/msi samples).
- **Files:** `formats/document/lnk.hnxfmt.yaml`, `formats/document/ole2.hnxfmt.yaml`, `formats/document/lnk.tests/`, `formats/document/ole2.tests/`
- **Depends:** M3
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/document/lnk.hnxfmt.yaml formats/document/ole2.hnxfmt.yaml`
- **Done when:** AC-M8-02; CFB sector chains cycle-protected (visited bitmap); FILETIME fields map to the inspector time type; 512 and 4096 byte sector variants parse.

#### M8.22 — Format: PDF (xref and objects)
- **Goal:** PDF header, trailer/startxref, classic xref tables and xref streams, indirect objects (dictionary/array/stream parse with `/Length` lookup), object streams, incremental updates chain.
- **Files:** `formats/document/pdf.hnxfmt.yaml`, `formats/document/pdf.lua`, `formats/document/pdf.tests/`
- **Depends:** M3, M8.07, M8.08
- **Reqs:** R8.11, R8.2
- **Checks:** `hnxhex-fmt test formats/document/pdf.hnxfmt.yaml`
- **Done when:** AC-M8-02; linearised and incrementally updated samples parse; object-stream contents expanded via `hnx.decompress` with limits; broken xref falls back to a bounded linear scan and says so.

#### M8.23 — Formats: OOXML and SQLite pages/B-tree
- **Goal:** OOXML as a layered format (ZIP central directory → `[Content_Types].xml`, relationships, part list) and SQLite deep structure: page types, B-tree cell pointer arrays, varint records, freelist, overflow chains.
- **Files:** `formats/document/ooxml.hnxfmt.yaml`, `formats/document/sqlite.hnxfmt.yaml`, `formats/document/sqlite.lua`, `formats/document/ooxml.tests/`, `formats/document/sqlite.tests/`
- **Depends:** M3, M8.07
- **Reqs:** R8.11, R8.2
- **Checks:** `hnxhex-fmt test formats/document/ooxml.hnxfmt.yaml formats/document/sqlite.hnxfmt.yaml`
- **Done when:** AC-M8-02; docx/xlsx/pptx samples list parts by content type; SQLite page 1 header + 3-level B-tree sample parse lazily (≤ 200 000 nodes); freelist cycles guarded.

#### M8.24 — Formats: AVI and MP3/ID3v2
- **Goal:** AVI (RIFF `hdrl`/`strl`/`movi`/`idx1`, OpenDML `indx`) and MP3 (ID3v2.2/2.3/2.4 frames incl. unsynchronisation, MPEG audio frame headers, Xing/Info/VBRI).
- **Files:** `formats/media/avi.hnxfmt.yaml`, `formats/media/mp3.hnxfmt.yaml`, `formats/media/id3v2.hnxfmt.yaml`, `formats/media/avi.tests/`, `formats/media/mp3.tests/`
- **Depends:** M3, M8.06
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/media/avi.hnxfmt.yaml formats/media/mp3.hnxfmt.yaml`
- **Done when:** AC-M8-02; syncsafe integers decoded; frame sequence parse capped (first 10 000 frames then lazy); Xing TOC shown.

#### M8.25 — Formats: FLAC and Ogg
- **Goal:** FLAC metadata blocks (STREAMINFO, SEEKTABLE, VORBIS_COMMENT, PICTURE) + frame headers; Ogg page chain (granule, serial, segment table) with Vorbis/Opus/FLAC-in-Ogg packet identification.
- **Files:** `formats/media/flac.hnxfmt.yaml`, `formats/media/ogg.hnxfmt.yaml`, `formats/media/flac.tests/`, `formats/media/ogg.tests/`
- **Depends:** M3
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/media/flac.hnxfmt.yaml formats/media/ogg.hnxfmt.yaml`
- **Done when:** AC-M8-02; Ogg page CRC32 (poly 0x04C11DB7, no reflection) validated; FLAC UTF-8-coded frame numbers decoded; embedded PICTURE has an `image` view.

#### M8.26 — Formats: ISO BMFF/MP4/MOV and Matroska/EBML
- **Goal:** ISO BMFF box tree (ftyp, moov/trak/mdia/minf/stbl, mdat, moof, 64-bit sizes, uuid boxes, QuickTime atoms) and Matroska/EBML (EBML header, Segment, SeekHead, Info, Tracks, Cluster, Cues, vint IDs and sizes, unknown-size elements).
- **Files:** `formats/media/isobmff.hnxfmt.yaml`, `formats/media/matroska.hnxfmt.yaml`, `formats/media/isobmff.tests/`, `formats/media/matroska.tests/`
- **Depends:** M3
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/media/isobmff.hnxfmt.yaml formats/media/matroska.hnxfmt.yaml`
- **Done when:** AC-M8-02; box nesting depth ≤ 16 enforced; mp4/mov/heic/avif and mkv/webm samples parse; EBML unknown-size clusters terminate at the next level-0/1 ID.

#### M8.27 — Formats: TTF/OTF/WOFF/WOFF2
- **Goal:** sfnt table directory + key tables (`head`, `hhea`, `maxp`, `cmap`, `name`, `OS/2`, `post`, `glyf` index, CFF header), TTC collections, WOFF (zlib tables), WOFF2 header + table directory (UIntBase128, brotli stream).
- **Files:** `formats/font/sfnt.hnxfmt.yaml`, `formats/font/woff.hnxfmt.yaml`, `formats/font/woff2.hnxfmt.yaml`, `formats/font/sfnt.tests/`, `formats/font/woff2.tests/`
- **Depends:** M3, M4.12
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/font/sfnt.hnxfmt.yaml formats/font/woff.hnxfmt.yaml formats/font/woff2.hnxfmt.yaml`
- **Done when:** AC-M8-02; table checksums validated (including `head` adjustment); `name` strings decoded UTF-16BE/MacRoman; WOFF2 transformed tables labelled, not decoded.

#### M8.28 — Formats: pcap/pcapng and DER/ASN.1/X.509
- **Goal:** pcap (both endiannesses, nano), pcapng blocks (SHB, IDB, EPB, SPB, NRB, options) with link-type-aware Ethernet/IP header preview; DER TLV tree with built-in OID name table and X.509 certificate structure (tbsCertificate, extensions, validity as time).
- **Files:** `formats/network/pcap.hnxfmt.yaml`, `formats/network/pcapng.hnxfmt.yaml`, `formats/crypto/der.hnxfmt.yaml`, `formats/crypto/x509.hnxfmt.yaml`, `formats/crypto/x509.tests/`, `formats/network/pcapng.tests/`
- **Depends:** M3, M8.08
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/network/pcap.hnxfmt.yaml formats/network/pcapng.hnxfmt.yaml formats/crypto/der.hnxfmt.yaml formats/crypto/x509.hnxfmt.yaml`
- **Done when:** AC-M8-02; indefinite-length BER rejected as DER with a diagnostic; PEM auto-detected and Base64-decoded via a `process:` step; DER nesting depth ≤ 64 enforced.

#### M8.29 — Format: UEFI firmware volumes
- **Goal:** UEFI FV header, FFS files (types, GUIDs, state bits, checksums), sections (PE32, DXE depex, UI, version, compressed/GUID-defined with LZMA/Tiano marked), NVRAM volume stores; known-GUID name table.
- **Files:** `formats/firmware/uefi-fv.hnxfmt.yaml`, `formats/firmware/uefi-guids.yaml`, `formats/firmware/uefi-fv.tests/`
- **Depends:** M3
- **Reqs:** R8.11, R8.1
- **Checks:** `hnxhex-fmt test formats/firmware/uefi-fv.hnxfmt.yaml`
- **Done when:** AC-M8-02; FV header checksum (16-bit sum) and FFS header/data checksums validated; nested FV in a section parsed recursively to depth ≤ 8.

#### M8.30 — Catalogue checklist, coverage script and licence/provenance audit
- **Goal:** `docs/formats/CATALOGUE.md` (checklist of every prompt §3.8 format → definition path → sample provenance), `tools/check_catalogue.py`, `tools/check_provenance.py`, and the licence audit (CC0 for authored defs, imported `.ksy` SPDX kept) wired into CI.
- **Files:** `docs/formats/CATALOGUE.md`, `tools/check_catalogue.py`, `tools/check_provenance.py`, `tests/samples/PROVENANCE.md`, `.github/workflows/ci.yml`
- **Depends:** M8.11, M8.12, M8.13, M8.14, M8.15, M8.16, M8.17, M8.18, M8.19, M8.20, M8.21, M8.22, M8.23, M8.24, M8.25, M8.26, M8.27, M8.28, M8.29, M5.33
- **Reqs:** R8.11, R8.3, D7
- **Checks:** `python3 tools/check_catalogue.py && python3 tools/check_provenance.py && hnxhex-fmt test formats/`
- **Done when:** AC-M8-01, AC-M8-02 and AC-M8-08; the check fails when a listed format lacks a definition, a negative sample, or a provenance row.

#### M8.31 — Docs: REFERENCE.md and AUTHORING.md completion
- **Goal:** document the view API, full script API, detector features and the catalogue conventions (negative samples, `interesting:` offsets, `exports:`) with copy-paste examples validated by a doc-test that extracts and runs the YAML snippets.
- **Files:** `docs/formats/REFERENCE.md`, `docs/formats/AUTHORING.md`, `AGENTS.md`, `tools/check_doc_snippets.py`, `tests/golden/DocSnippetTests.cpp`
- **Depends:** M8.08, M8.10, M8.05
- **Reqs:** R8.9, R8.4, R8.2
- **Checks:** `python3 tools/check_doc_snippets.py && ctest --preset dev -R DocSnippet`
- **Done when:** every fenced `yaml hnxfmt` block in the docs validates against the schema; AGENTS.md section links AUTHORING.md and lists the CLI loop (`validate`, `parse`, `test`).

#### M8.32 — Parser fuzz targets, bench_parse and full-catalogue CI gate
- **Goal:** libFuzzer target per parser family (image, archive, executable, document, media, font, network, crypto, firmware, disk/filesystem/container) driving `Parser` with random bytes against every definition of the family; `bench_parse` extension; node-cap and RSS assertions.
- **Files:** `tests/fuzz/FormatFamilyFuzz.cpp`, `tests/fuzz/CMakeLists.txt`, `tests/bench/bench_parse.cpp`, `.github/workflows/fuzz.yml`, `.github/workflows/sanitizers.yml`
- **Depends:** M8.30, M5.33
- **Reqs:** R8.11, R8.10, R10.8
- **Checks:** `ctest --preset fuzz -L smoke`; `ctest --preset asan -R "FormatsGolden"`; `build/bench/hnx_bench_micro --benchmark_filter=Parse`
- **Done when:** AC-M8-03 and AC-M8-07; any crash/timeout reproducer is committed as a regression seed; ASan golden run of all formats clean.

### M9 — Polish & platform (v0.9.0)

**Goal:** make HNxHex feel native and finished on every target Wayland desktop: system light/dark + accent theming with in-app and high-contrast themes, screen-reader and keyboard-only operation, a complete Settings dialog, verified behaviour across KWin, Mutter, Sway and Hyprland (fractional scales 125/150/175 %, SSD/CSD, IME, clipboard/DnD, docking), onboarding, i18n readiness, and a whole-product performance pass against every budget in spine H.

**Scope:**
- `ThemeManager`: follows `org.freedesktop.appearance` (`color-scheme`, `accent-color`) via xdg-desktop-portal Settings, in-app themes (`themes/*.json` validated by `schemas/hnxtheme.schema.json`: Dark, Light, Solarized, High Contrast Dark/Light, HxD-classic), colour-vision-safe byte-class palette, per-role overrides.
- Accessibility: AT-SPI roles/names for every dock and dialog, `HexViewAccessible` exposing rows/cursor/selection as text with offset announcements, full keyboard operation (focus ring, tab order, dock focus shortcuts, no mouse-only actions), reduced-motion respect, 200 % font-scale layout checks.
- Settings dialog complete (General, Appearance, Hex View, Text & Encodings, Editing & Saving, Search, Analysis, Formats & Detectors, Disk & Memory, Shortcuts, Advanced/Performance), `hnxhex.conf` schema docs.
- Compositor matrix verification and fixes: KWin (Plasma 6.x), Mutter (GNOME 49+/50), Sway (wlroots), Hyprland, headless weston/sway in CI; fractional scaling 125/150/175 % crisp text checks (golden screenshots), SSD on KDE/CSD on GNOME, IME `text-input-v3` in fields and dialogs, primary selection, DnD between tabs/apps, KDDockWidgets undock/re-dock.
- Onboarding: first-run tips overlay, sample tour with bundled sample files (`tests/samples/tour/`), "What's new".
- i18n readiness: `tr()` everywhere, Qt Linguist `.ts` extraction, plural forms, `hnxhex_en.ts` + pseudo-locale test, RTL layout smoke test.
- Performance pass vs all spine H budgets (startup, open, scroll, search, hash, edit, memory) with profile-driven fixes; optional node-graph/native plugin API design spike (non-blocking).

**Out of scope:**
- Shipping translations other than English (infrastructure only) → post-1.0 community.
- Packaging (AUR/Flatpak/AppImage) → M10.
- Implementing the node-graph/data-processor or native plugin API (design document only) → post-1.0.

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M9-01` Cold start p95 ≤ 300 ms (warm cache) and ≤ 600 ms cold, over 30 runs — `hnxhex-bench startup --runs 30` and `--cold`.
2. `AC-M9-02` Open + first page ≤ 100 ms p95 for 1 MiB, 1 GiB, 100 GiB sparse and 4 TiB loop/`dm-zero` (slope test ≤ 1.5×) — `hnxhex-bench open`.
3. `AC-M9-03` Scroll p99 frame ≤ 6.9 ms at 2560×1440@1.5 and 3840×2160@2.0 with RhiRenderer, resize p99 ≤ 8.3 ms, keystroke-to-pixel p99 ≤ 16 ms — `hnxhex-bench scroll --scenario wheel|pagedown|resize|type`.
4. `AC-M9-04` All spine H budgets pass in `bench.yml` absolute-budget mode and RSS ≤ 150 MiB + caches with one empty tab — `hnxhex-bench memory`, `bench_search`, `bench_hash`, `bench_edit`.
5. `AC-M9-05` At 125 %, 150 %, 175 % scale on headless weston and sway, text is rendered at native device pixel ratio (glyph atlas keyed by `fontsize*dpr`, no bitmap scaling): screenshot diff ≤ 0.5 % against per-scale goldens and an automated check that no `QPixmap` is scaled with `SmoothTransformation` in the paint path — `ctest -R FractionalScale`.
6. `AC-M9-06` Accessibility: an AT-SPI tree dump of the main window shows names/roles for 100 % of interactive widgets (lint: zero unnamed `QPushButton/QToolButton/QAction/QTableView`), Orca (manual) reads the cursor offset and byte value on arrow navigation — `ctest -R A11yTree` + manual checklist `docs/user/accessibility.md`.
7. `AC-M9-07` Every feature in the default workflow (open, navigate, edit, save, search, inspector, bookmarks, panels, settings) is operable by keyboard alone; focus order tests pass — `ctest -R KeyboardOnly`.
8. `AC-M9-08` High-contrast themes meet WCAG 2.2 AA (text contrast ≥ 4.5:1, UI components ≥ 3:1) for all palette roles — `tools/check_theme_contrast.py` in CI.
9. `AC-M9-09` Compositor matrix: on KWin (X.Org-free Wayland session), Mutter, Sway, Hyprland the checklist (native Wayland platform plugin, SSD/CSD, fractional scale, clipboard large copy 256 MiB, primary selection, DnD between tabs/apps, portal file chooser, single-instance activation, IME compose, undock/re-dock) passes; results recorded in `docs/user/compositor-matrix.md` — `tests/ui/matrix/run_matrix.sh` (headless: weston, sway) + manual rows signed by owner (KWin, Mutter, Hyprland).
10. `AC-M9-10` Pseudo-locale run (`--locale=xx_PSEUDO`) shows no untranslated hard-coded strings in 12 core dialogs and no truncated layouts at +40 % text expansion — `ctest -R PseudoLocale`.
11. `AC-M9-11` First run shows the tips overlay once, `--no-tour` and a settings toggle disable it, and the sample tour opens bundled files read-only — `ctest -R Onboarding`.

**Tasks:**

#### M9.01 — ThemeManager: system light/dark and accent
- **Goal:** follow `org.freedesktop.appearance` `color-scheme` and `accent-color` through the portal Settings interface with live updates, fall back to `QStyleHints::colorScheme`, and map to the palette roles used by `HexView`.
- **Files:** `src/ui/theme/ThemeManager.hpp`, `src/ui/theme/ThemeManager.cpp`, `src/ui/platform/Portal.cpp`, `src/ui/theme/PaletteRoles.hpp`, `tests/ui/ThemeManagerTests.cpp`
- **Depends:** M2
- **Reqs:** R1.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R ThemeManager`
- **Done when:** toggling the mock portal's color-scheme repaints all docks and the hex view ≤ 100 ms without restart; accent colour drives selection/caret; works when no portal is present (Qt hints).

#### M9.02 — In-app themes and high-contrast
- **Goal:** `themes/*.json` loader with `schemas/hnxtheme.schema.json`, six shipped themes (Dark, Light, Solarized Dark/Light, High Contrast Dark/Light), theme editor-free per-role overrides in settings, user themes dir `$XDG_DATA_HOME/hnxhex/themes/`.
- **Files:** `src/ui/theme/themes/dark.json`, `src/ui/theme/themes/high-contrast-dark.json`, `src/ui/theme/themes/high-contrast-light.json`, `src/ui/theme/ThemeLoader.cpp`, `schemas/hnxtheme.schema.json`, `tools/check_theme_contrast.py`, `tests/ui/ThemeLoaderTests.cpp`
- **Depends:** M9.01
- **Reqs:** R1.8
- **Checks:** `python3 tools/check_theme_contrast.py && cmake --build --preset dev && ctest --preset dev -R ThemeLoader`
- **Done when:** AC-M9-08; invalid theme files error with the JSON path; byte-class and diff palettes have colour-blind-safe variants (deuteranopia simulation delta-E ≥ 20 between classes).

#### M9.03 — Accessibility: AT-SPI names and roles
- **Goal:** accessible names/descriptions for every widget, dock, dialog and action; `QAccessibleInterface` for custom widgets (partition bar, entropy graph, minimap, tabs); lint test that walks the widget tree.
- **Files:** `src/ui/hexview/HexViewAccessible.hpp`, `src/ui/hexview/HexViewAccessible.cpp`, `src/ui/docks/partitions/PartitionBarAccessible.cpp`, `src/ui/docks/visual/GraphAccessible.cpp`, `tests/ui/A11yTreeTests.cpp`
- **Depends:** M5.15, M4.08
- **Reqs:** R2.12
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R A11yTree`
- **Done when:** AC-M9-06 lint passes; `HexViewAccessible` exposes the row text (`offset: bytes | text`) and caret with `QAccessibleTextInterface` so Orca announces offset + byte value; selection changes emit text-selection events.

#### M9.04 — Keyboard-only operation and focus audit
- **Goal:** audited tab order, focus indicators, dock focus shortcuts (Ctrl+Alt+<n>), menu mnemonics, context-menu key support, no mouse-only actions (minimap, partition bar, histogram clicking have key equivalents), reduced-motion setting.
- **Files:** `src/ui/actions/ShortcutMap.cpp`, `src/ui/main/MainWindow.cpp`, `src/ui/docks/DockFocus.cpp`, `tests/ui/KeyboardOnlyTests.cpp`, `docs/user/accessibility.md`
- **Depends:** M9.03
- **Reqs:** R2.12, R4.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R KeyboardOnly`
- **Done when:** AC-M9-07; scripted key-only session (open, goto, edit, save, find, bookmark, open each dock) passes; every action in `ActionRegistry` has a palette entry reachable by keyboard.

#### M9.05 — Settings dialog complete
- **Goal:** all 11 settings pages bound to `QSettings` keys with live apply, search box, reset-to-default per page, import/export of `hnxhex.conf`, and a generated reference of every key (`docs/user/settings.md`).
- **Files:** `src/ui/dialogs/SettingsDialog.cpp`, `src/ui/dialogs/settings/*.cpp`, `src/ui/dialogs/SettingsSchema.hpp`, `docs/user/settings.md`, `tests/ui/SettingsDialogTests.cpp`
- **Depends:** M9.02, M5.09
- **Reqs:** R2.12, R1.8
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R SettingsDialog`
- **Done when:** every setting visible in the dialog is persisted and applied without restart (except the documented platform ones); settings search finds keys by label and by keyword; invalid values clamp with an inline message.

#### M9.06 — Fractional scaling verification (125/150/175 %)
- **Goal:** golden-screenshot test harness at scale factors 1.25, 1.5, 1.75 and 2.0 on headless weston and sway, fixes for atlas keying, 1 px grid/ruler lines snapped to device pixels, icon rendering via SVG at device ratio.
- **Files:** `tests/ui/FractionalScaleTests.cpp`, `tests/ui/goldens/scale-*/`, `src/ui/hexview/GlyphAtlas.cpp`, `src/ui/hexview/GlyphCache.cpp`, `tests/ui/matrix/scale.sh`
- **Depends:** M2 (RhiRenderer), M9.01
- **Reqs:** R1.2
- **Checks:** `ctest --preset dev -R FractionalScale`
- **Done when:** AC-M9-05; both `RasterRenderer` and `RhiRenderer` match goldens ≤ 0.5 %; moving a window between outputs of different scales re-rasterizes glyphs without blur (scripted on sway multi-output).

#### M9.07 — Compositor matrix harness and checklist
- **Goal:** `tests/ui/matrix/run_matrix.sh` driving the Wayland smoke suite on weston-headless and sway-headless (+ `grim`) in CI, and the manual KWin/Mutter/Hyprland checklist with result table `docs/user/compositor-matrix.md`.
- **Files:** `tests/ui/matrix/run_matrix.sh`, `tests/ui/matrix/checks/*.sh`, `docs/user/compositor-matrix.md`, `.github/workflows/ci.yml`, `tests/ui/WaylandSmokeTests.cpp`
- **Depends:** M9.06, M2
- **Reqs:** R1.1, R1.7, R1.8
- **Checks:** `tests/ui/matrix/run_matrix.sh weston && tests/ui/matrix/run_matrix.sh sway`
- **Done when:** AC-M9-09 headless rows pass in CI; `QT_QPA_PLATFORM=wayland` forced and XWayland absent verified (`WAYLAND_DISPLAY` only, `DISPLAY` unset); checklist file lists compositor versions and pass/fail/notes.

#### M9.08 — Window decorations: SSD on KDE, CSD on GNOME
- **Goal:** verify and fix decoration negotiation (`xdg-decoration`), CSD fallback with working resize/move/shadows, title/markers in header, and detached-window decorations.
- **Files:** `src/ui/main/MainWindow.cpp`, `src/ui/platform/WaylandInfo.cpp`, `src/ui/platform/WaylandInfo.hpp`, `tests/ui/DecorationTests.cpp`, `docs/user/compositor-matrix.md`
- **Depends:** M9.07
- **Reqs:** R1.3
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Decoration`
- **Done when:** under weston (no SSD) CSD works; under sway SSD requested and honoured; `WaylandInfo` reports decoration mode in *Help ▸ About ▸ Diagnostics*; manual rows for KWin (SSD) and Mutter (CSD) signed off.

#### M9.09 — IME (text-input-v3) verification
- **Goal:** `text-input-v3` pre-edit/commit in search, Go To, command palette, settings and dialog fields (not in hex edit mode, which stays key-driven), verified with fcitx5 and IBus (Japanese, Chinese pinyin, Korean).
- **Files:** `src/ui/dialogs/FindReplaceDialog.cpp`, `src/ui/actions/CommandPalette.cpp`, `src/ui/dialogs/GotoDialog.cpp`, `tests/ui/ImeTests.cpp`, `docs/user/compositor-matrix.md`
- **Depends:** M9.07
- **Reqs:** R1.6
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Ime`
- **Done when:** synthetic `QInputMethodEvent` pre-edit text renders underlined and commits correctly in 6 field types; on-screen candidate window anchors to the caret (cursor rectangle reported); manual fcitx5/IBus rows signed.

#### M9.10 — Clipboard, DnD and docking verification across compositors
- **Goal:** automated and manual verification: 256 MiB copy/paste (lazy `QMimeData`), primary selection middle-click paste, DnD tab → tab, tab → other window, file drop from file manager, KDDockWidgets undock/re-dock and layout restore, portal file chooser, xdg-activation single instance.
- **Files:** `tests/ui/matrix/checks/clipboard.sh`, `tests/ui/matrix/checks/dock.sh`, `src/ui/main/TabManager.cpp`, `src/ui/app/SingleInstance.cpp`, `docs/user/compositor-matrix.md`
- **Depends:** M9.07
- **Reqs:** R1.4, R1.5, R1.7
- **Checks:** `tests/ui/matrix/run_matrix.sh weston`; `ctest --preset dev -R "ClipboardLarge|DockUndock|SingleInstance"`
- **Done when:** AC-M9-09 rows for these items; large paste never blocks the UI > 50 ms (copy performed lazily on request in a worker); no code path uses global window coordinates (grep guard in lint).

#### M9.11 — Onboarding: first-run tips and sample tour
- **Goal:** first-run overlay (5 tips: open, row width, inspector, classifier, command palette), *Help ▸ Take the Tour* opening bundled sample files (PNG, ELF, disk image with MBR) with guided steps, and "What's new" panel after upgrades.
- **Files:** `src/ui/main/Onboarding.hpp`, `src/ui/main/Onboarding.cpp`, `tests/samples/tour/`, `src/ui/main/WhatsNewDialog.cpp`, `tests/ui/OnboardingTests.cpp`
- **Depends:** M9.05
- **Reqs:** R2.1
- **Checks:** `cmake --build --preset dev && ctest --preset dev -R Onboarding`
- **Done when:** AC-M9-11; tour files are CC0/generated with PROVENANCE rows; the tour never writes to disk.

#### M9.12 — i18n readiness
- **Goal:** `tr()` audit, `lupdate`/`lrelease` targets, `translations/hnxhex_en.ts` + pseudo-locale generator, plural forms for counts, locale-aware number formatting where shown (not in hex), RTL mirror smoke test, CI check for stray literals.
- **Files:** `translations/hnxhex_en.ts`, `tools/gen_pseudo_locale.py`, `cmake/HnxI18n.cmake`, `tests/ui/PseudoLocaleTests.cpp`, `tools/check_tr_literals.py`
- **Depends:** M9.05
- **Reqs:** R2.1, R2.12
- **Checks:** `cmake --build --preset dev --target update_translations && ctest --preset dev -R PseudoLocale`
- **Done when:** AC-M9-10; `check_tr_literals.py` fails on a new un-wrapped user-visible literal in `src/ui/`; hex digits and offsets are never localized.

#### M9.13 — Performance pass A: startup and open
- **Goal:** profile-driven reduction of cold start and open latency (lazy dock construction, deferred FormatRegistry load, parallel codepage table init, no synchronous inotify setup, ICU lazy load) against AC-M9-01/02.
- **Files:** `src/ui/app/main.cpp`, `src/ui/app/Application.cpp`, `src/format/registry/FormatRegistry.cpp`, `src/core/text/CodecRegistry.cpp`, `src/cli/hnxhex-bench/StartupScenario.cpp`, `tests/bench/startup_budget.json`
- **Depends:** M5.33, M4.28
- **Reqs:** R10.1, R10.2, R10.8
- **Checks:** `hnxhex-bench startup --runs 30 --json out.json && hnxhex-bench open --file $HNX_BENCH_DATA/sparse-100g.bin --runs 20`
- **Done when:** AC-M9-01 and AC-M9-02; `--bench-trace` flamegraph attached to the PR; startup breakdown table committed to `docs/architecture/perf-startup.md`.

#### M9.14 — Performance pass B: scroll, search, hash, memory + plugin-API design spike
- **Goal:** meet AC-M9-03/04 (RhiRenderer batching, atlas churn, minimap layer caching, search/hash tuning) and write the non-blocking design spike for an ImHex-style data-processor node graph and native plugin API (ABI, sandboxing, licensing) as `docs/architecture/plugin-api-spike.md`.
- **Files:** `src/ui/hexview/RhiRenderer.cpp`, `src/ui/hexview/MinimapScrollBar.cpp`, `src/core/search/LiteralSearcher.cpp`, `docs/architecture/plugin-api-spike.md`, `tests/bench/budgets.json`, `.github/workflows/bench.yml`
- **Depends:** M9.13, M7.13
- **Reqs:** R10.3, R10.4, R10.7, R9.7, R10.8
- **Checks:** `hnxhex-bench scroll --file $HNX_BENCH_DATA/seq-1g.bin --size 3840x2160 --scale 2.0 && hnxhex-bench memory --file $HNX_BENCH_DATA/seq-1g.bin && cmake --build --preset bench && build/bench/hnx_bench_micro`
- **Done when:** AC-M9-03 and AC-M9-04; the spike doc states a recommendation (C ABI + out-of-process by default or "defer past 1.0") with threat model and does not add code.

### M10 — 1.0 release (v1.0.0)

**Goal:** ship HNxHex 1.0.0 as installable, reproducible packages (AUR first, then Flatpak, then AppImage), with the privileged helper security-reviewed against the §8.5 checklist, a clean 72-hour fuzz campaign, complete user/format-authoring documentation, a tag-driven release workflow, and a traceability check proving every requirement is covered by a task, test and measured result.

**Scope:**
- Arch packaging: `packaging/arch/PKGBUILD` (release tarball) and `PKGBUILD-git`, split helper into optional `hnxhex-helper` files within the same package (installed D-Bus/polkit/systemd files), `namcap` clean, built in a clean chroot.
- Flatpak: `packaging/flatpak/io.github.hydranix.HNxHex.yml` (runtime `org.kde.Platform//6.8` or newer matching Qt, `--socket=wayland`, `--socket=fallback-x11` omitted, `--device=dri`, `--filesystem=…` via portal, `--talk-name=org.freedesktop.portal.*`, no `--device=all`), documented sandbox limitations (no block devices, no process memory, helper must be host-installed and unreachable → disk/memory modes disabled with an explanation), Flathub submission files and metainfo.
- AppImage: best-effort AppDir build with bundled Qt, no privileged features (disk/memory modes explain they need the distro package).
- Security review sign-off: a written review of `hnxhex-helper` against every item in plan §8.5 by someone other than the implementer, findings fixed or accepted with justification, recorded in `docs/security/review-1.0.md`.
- 72-hour fuzz campaign over every fuzz target (libFuzzer + AFL++ nightly corpora), zero open crashes/timeouts/leaks; coverage report attached.
- Release workflow (`release.yml`: tag `vX.Y.Z` → build, test, bench gate, packages, checksums, GitHub release notes from Conventional Commits), CHANGELOG, version bump to 1.0.0, user guide (`docs/user/*.md`), man pages, final format-authoring doc pass.
- Final requirement traceability check against `plan.md` via `tools/gen_traceability.py`, release gate on benchmarks (R10.8) and quality bar Q1.

**Out of scope:**
- Distro packages other than AUR/Flatpak/AppImage (Debian, Fedora RPM, Nix) → community post-1.0.
- Auto-update, telemetry, crash upload (non-goals: the app makes no network connections).
- Windows/macOS builds; X11-specific polish.

**Acceptance criteria** (all testable; each names how it is verified):
1. `AC-M10-01` `makepkg -si` in a clean Arch chroot builds `hnxhex` from the tagged tarball, `namcap` reports no errors, the package installs the helper files at the exact spine D paths and `pacman -Ql hnxhex` matches the expected list — `packaging/arch/check.sh`.
2. `AC-M10-02` `PKGBUILD-git` builds from `master` and passes the same checks with `pkgver()` derived from `git describe` — `packaging/arch/check.sh --git`.
3. `AC-M10-03` Flatpak builds with `flatpak-builder --force-clean`, passes `flatpak-builder-lint manifest` and `appstreamcli validate --pedantic`, launches under Wayland, opens a file via the portal and shows the "disk and memory modes unavailable in sandbox" notice; `flatpak run --command=sh` shows no `/dev` block access — `packaging/flatpak/check.sh`.
4. `AC-M10-04` AppImage runs on a clean Arch container and an Ubuntu 24.04 container with only Wayland libs, starts in ≤ 600 ms cold, and disk/memory actions are disabled with explanations — `packaging/appimage/check.sh`.
5. `AC-M10-05` Security checklist: every item of plan §8.5 has a recorded verdict (pass/fixed/accepted-with-reason), no open high/medium finding, reviewer ≠ implementer — `docs/security/review-1.0.md` + `ctest -R SecurityChecklist` (verifies the file lists all items).
6. `AC-M10-06` 72 h fuzz campaign: all fuzz targets run ≥ 72 h CPU-time each (parallel), 0 crashes/timeouts/OOM, corpus minimised and committed, coverage ≥ 80 % lines for each parser module — `.github/workflows/fuzz.yml` campaign artifact + `tools/fuzz_report.py`.
7. `AC-M10-07` Release workflow dry-run on a `v1.0.0-rc1` tag produces tarball, SHA256SUMS, signed (minisign/GPG) assets, AppImage and Flatpak bundle, with benchmark gate enforced — `.github/workflows/release.yml` run log.
8. `AC-M10-08` All benchmark absolute budgets (spine H) pass on the reference machine and CI baseline on the release commit; no regression > 10 % vs the last RC — `bench.yml` result attached to the release.
9. `AC-M10-09` Traceability: `tools/gen_traceability.py --check` finds every requirement ID (R1.1…R10.8, D1…D7, Q1) mapped to ≥ 1 task, ≥ 1 passing test or measurement, and writes `docs/traceability.md` — `ctest -R Traceability`.
10. `AC-M10-10` Docs: user guide covers install, every mode, all panels, settings, shortcuts; every code/YAML snippet in docs is validated by `tools/check_doc_snippets.py`; `man hnxhex`, `man hnxhex-fmt` render — `ctest -R Docs`.
11. `AC-M10-11` Quality bar Q1: side-by-side checklist vs GHex and Bless (open 10 GiB file, insert in the middle, undo, search, inspector, row width, themes) and HxD core parity matrix (`docs/user/hxd-parity.md`) all rows "equal or better" — signed by owner.

**Tasks:**

#### M10.01 — Arch PKGBUILD (release)
- **Goal:** `packaging/arch/PKGBUILD` building the tagged tarball with system dependencies, installing the app, CLI tools, formats/detectors/schemas, desktop file, icons, metainfo, and the helper + D-Bus/polkit/systemd files at the spine D paths.
- **Files:** `packaging/arch/PKGBUILD`, `packaging/arch/hnxhex.install`, `packaging/arch/check.sh`, `packaging/desktop/io.github.hydranix.HNxHex.desktop`, `packaging/desktop/io.github.hydranix.HNxHex.metainfo.xml`
- **Depends:** M5.04, M9.05
- **Reqs:** D6, R7.9
- **Checks:** `packaging/arch/check.sh`
- **Done when:** AC-M10-01; `depends=` and `optdepends=` (libewf, udisks2, polkit, yara) correct; `.install` reloads D-Bus/polkit via `systemctl reload`-free standard hooks; `source` has SHA256 and signature.

#### M10.02 — Arch PKGBUILD-git
- **Goal:** `PKGBUILD-git` producing `hnxhex-git` (`provides=hnxhex`, `conflicts=hnxhex`) with `pkgver()` from `git describe --long --tags`, shared install logic with the release PKGBUILD.
- **Files:** `packaging/arch/PKGBUILD-git`, `packaging/arch/check.sh`, `.github/workflows/package.yml`
- **Depends:** M10.01
- **Reqs:** D6
- **Checks:** `packaging/arch/check.sh --git`
- **Done when:** AC-M10-02; `package.yml` builds both PKGBUILDs in an `archlinux:latest` container nightly and on tags; `namcap` warnings tracked.

#### M10.03 — Flatpak manifest and sandbox behaviour
- **Goal:** `io.github.hydranix.HNxHex.yml` with finish-args (`--socket=wayland`, `--device=dri`, `--share=ipc`, `--talk-name=org.freedesktop.portal.Desktop`, `--filesystem=xdg-run/…` only if needed), vendored deps built from source with pinned SHA256, and runtime detection (`/.flatpak-info`) that disables Disk/Memory modes with a message explaining the helper must be installed on the host.
- **Files:** `packaging/flatpak/io.github.hydranix.HNxHex.yml`, `packaging/flatpak/check.sh`, `src/ui/platform/SandboxInfo.cpp`, `src/ui/platform/SandboxInfo.hpp`, `docs/user/flatpak.md`
- **Depends:** M10.01, M5.07, M6.07
- **Reqs:** D6, R7.9, R1.5
- **Checks:** `packaging/flatpak/check.sh`; `ctest --preset dev -R SandboxInfo`
- **Done when:** AC-M10-03; manifest contains no `--device=all`, no `--filesystem=host`; docs list the limits (no block devices, no `/proc/<pid>/mem` of other apps, no udisks2 OpenDevice through portal in 1.0) and the workaround (use the AUR/native package; `flatpak-spawn --host` is deliberately not used).

#### M10.04 — Flathub submission package
- **Goal:** metainfo (screenshots, OARS, releases, branding colours), icons, `flathub.json`, and the checklist/PR template for `flathub/flathub`, validated locally.
- **Files:** `packaging/desktop/io.github.hydranix.HNxHex.metainfo.xml`, `packaging/flatpak/flathub.json`, `packaging/flatpak/FLATHUB_SUBMISSION.md`, `packaging/desktop/icons/`, `docs/screenshots/`
- **Depends:** M10.03
- **Reqs:** D6
- **Checks:** `appstreamcli validate --pedantic packaging/desktop/io.github.hydranix.HNxHex.metainfo.xml && flatpak-builder-lint appstream packaging/desktop/io.github.hydranix.HNxHex.metainfo.xml`
- **Done when:** AC-M10-03 lint parts; screenshots are 16:9 at ≥ 1248×702 generated by the UI smoke harness (`tests/ui/screenshots.sh`) from CC0 sample files.

#### M10.05 — AppImage (best effort, no privileged features)
- **Goal:** AppDir build with `linuxdeploy` + Qt plugin (Wayland platform plugin included), `AppRun`, update-info disabled (no network), and runtime disabling of helper-requiring features.
- **Files:** `packaging/appimage/build.sh`, `packaging/appimage/AppRun`, `packaging/appimage/check.sh`, `packaging/appimage/README.md`, `.github/workflows/package.yml`
- **Depends:** M10.03
- **Reqs:** D6
- **Checks:** `packaging/appimage/check.sh`
- **Done when:** AC-M10-04; `ldd` audit lists no host-incompatible libs; the AppImage never installs helper files or invokes pkexec (grep-guard test).

#### M10.06 — Fuzz campaign infrastructure and corpus management
- **Goal:** `fuzz.yml` campaign mode (matrix per target, 72 h CPU-time budget, AFL++ parallel job, corpus caching/minimisation `-merge=1`, crash triage issue template) and `tools/fuzz_report.py` (coverage + crash summary).
- **Files:** `.github/workflows/fuzz.yml`, `tools/fuzz_report.py`, `tests/fuzz/corpus/`, `tests/fuzz/dictionaries/`, `docs/security/fuzzing.md`
- **Depends:** M8.32, M7.13, M6.14, M5.33
- **Reqs:** R8.11, R10.8
- **Checks:** `python3 tools/fuzz_report.py --self-test`; `ctest --preset fuzz -L smoke`
- **Done when:** every parser, decoder, loader and helper-protocol target from the target list in plan §9 is registered (list diff-checked against `tests/fuzz/` by the script); dictionaries exist for YAML, ZIP, PE, ELF.

#### M10.07 — 72-hour fuzz campaign execution and fixes
- **Goal:** run the campaign on the release candidate, triage and fix every finding with a regression seed, and re-run until a clean 72 h window completes.
- **Files:** `docs/security/fuzz-campaign-1.0.md`, `tests/fuzz/regressions/`, `tests/fuzz/corpus/`
- **Depends:** M10.06
- **Reqs:** R8.11, R7.9
- **Checks:** `python3 tools/fuzz_report.py --campaign fuzz-campaign-1.0 --require-clean`
- **Done when:** AC-M10-06; report lists per-target CPU-hours, executions, coverage, crashes found/fixed; no unfixed finding of any severity.

#### M10.08 — Helper security review and checklist sign-off
- **Goal:** independent review of `hnxhex-helper`, `HelperClient` fd handling, polkit policy and systemd hardening against every item of plan §8.5, with `systemd-analyze security`, `busctl introspect`, and abuse-case tests, recorded in a signed-off document.
- **Files:** `docs/security/review-1.0.md`, `tests/security/SecurityChecklistTests.cpp`, `tests/security/helper_abuse.sh`, `packaging/systemd/hnxhex-helper.service`, `packaging/polkit/io.github.hydranix.hnxhex.policy`
- **Depends:** M6.14, M5.33, M10.01
- **Reqs:** R7.9, D6
- **Checks:** `ctest --preset dev -R SecurityChecklist && tests/security/helper_abuse.sh`
- **Done when:** AC-M10-05; each §8.5 item numbered in the review with evidence (test name, command output, or code reference); owner approval line present.

#### M10.09 — Release workflow and versioning
- **Goal:** `release.yml` (tag `v*.*.*` → matrix build/test, bench gate, tarball with `git archive`, SHA256SUMS + detached signature, AppImage, Flatpak bundle, GitHub release with notes generated from Conventional Commits), `CHANGELOG.md`, version single-sourced in `CMakeLists.txt`, bumped to 1.0.0.
- **Files:** `.github/workflows/release.yml`, `CHANGELOG.md`, `CMakeLists.txt`, `tools/gen_release_notes.py`, `packaging/arch/PKGBUILD`
- **Depends:** M10.02, M10.05, M10.04
- **Reqs:** D6, R10.8
- **Checks:** `python3 tools/gen_release_notes.py --from v0.9.0 --to HEAD --check`; release workflow dry run on `v1.0.0-rc1`
- **Done when:** AC-M10-07; `hnxhex --version` prints `1.0.0`; the release fails if the bench gate or any package job fails; no AI attribution trailers in generated notes (lint).

#### M10.10 — User guide, man pages, format-authoring final pass
- **Goal:** `docs/user/` guide (getting started, every mode, panels, shortcuts, settings, classifier, formats, privileged modes, troubleshooting, Flatpak limits), man pages for `hnxhex` and `hnxhex-fmt`, final consistency pass of `AUTHORING.md`/`REFERENCE.md`, `README.md` with screenshots.
- **Files:** `docs/user/index.md`, `docs/user/modes.md`, `docs/user/shortcuts.md`, `docs/user/troubleshooting.md`, `packaging/man/hnxhex.1`, `packaging/man/hnxhex-fmt.1`, `README.md`
- **Depends:** M9.05, M8.31
- **Reqs:** R8.9, D6
- **Checks:** `python3 tools/check_doc_snippets.py && ctest --preset dev -R Docs && mandoc -Tlint packaging/man/*.1`
- **Done when:** AC-M10-10; shortcut table is generated from `ActionRegistry` (no hand drift); every menu item has a doc anchor.

#### M10.11 — Benchmark release gate and Q1 parity matrix
- **Goal:** run the full benchmark suite on the reference machine for the release commit, record results in `docs/performance/1.0.md`, produce `docs/user/hxd-parity.md` plus GHex/Bless comparison checklist and screenshots, and enforce the absolute budgets as a required release job.
- **Files:** `docs/performance/1.0.md`, `docs/user/hxd-parity.md`, `docs/user/comparison.md`, `.github/workflows/bench.yml`, `tests/bench/budgets.json`
- **Depends:** M9.14, M10.09
- **Reqs:** R10.8, Q1, R10.1, R10.2, R10.3, R10.4, R10.5
- **Checks:** `hnxhex-bench startup --runs 30 && hnxhex-bench open --file $HNX_BENCH_DATA/sparse-100g.bin && hnxhex-bench scroll --file $HNX_BENCH_DATA/seq-1g.bin && build/bench/hnx_bench_micro`
- **Done when:** AC-M10-08 and AC-M10-11; every spine H budget row has a measured value and pass/fail in the report; any miss blocks the tag.

#### M10.12 — Final traceability check and 1.0.0 tag
- **Goal:** extend `tools/gen_traceability.py` with `--check` to verify every requirement ID (R1.1…R10.8, D1…D7, Q1) maps to ≥ 1 task and ≥ 1 passing test/measurement, generate `docs/traceability.md` and `plan.md` appendix, fix gaps, then cut the signed `v1.0.0` tag (merge commit, no AI trailers).
- **Files:** `tools/gen_traceability.py`, `docs/traceability.md`, `plan.md`, `tests/unit/tools/TraceabilityTests.cpp`, `CHANGELOG.md`
- **Depends:** M10.07, M10.08, M10.09, M10.10, M10.11
- **Reqs:** D1, D2, D3, D4, D5, D6, D7, Q1, R10.8
- **Checks:** `python3 tools/gen_traceability.py --check && ctest --preset dev -R Traceability`
- **Done when:** AC-M10-09; zero unmapped requirement IDs; all M10 acceptance criteria green; tag `v1.0.0` pushed only after owner confirmation.

## 11. Repository conventions

### 11.1 Layout

The exact tree is fixed in the repository layout of §4 (spine B): `src/{core,format,analysis,disk,memory,helper,ui,cli}`, `formats/`, `detectors/`, `schemas/`, `docs/`, `tests/`, `tools/`, `packaging/`, `.github/workflows/`. Additional rules:

- **No Qt includes outside `src/ui` (lib `hnxui` and the app)** — enforced by a CI `grep` gate (`tools/check_includes.py`: any `#include <Q` or `#include "Q` under `src/core|format|analysis|disk|memory|helper|cli` fails) and by CMake: those targets do not link `Qt6::*`. `hnxhex-fmt` and `hnxhex-bench`'s non-UI scenarios link core libs only.
- **Dependency direction (arrows = "may depend on"; no cycles, enforced by CMake target links and `tools/check_deps.py`):**

```
 core  ←  format  ←  analysis  ←  disk  ←  ui  ←  app (main)
   ↑         ↑          ↑          ↑       ↑
   └─────────┴──────────┴─── memory ──────┘     (memory: core only; disk: core, format, analysis)
 cli (hnxhex-fmt, hnxhex-bench) → core, format, analysis (+ disk, memory for classify/test of images; never ui*)
 helper (hnxhex-helper)         → libsystemd + core/util (Result, Endian, UniqueFd) only
 (* hnxhex-bench UI scenarios link hnxui in a separate executable target)
```

  `hnxcore` depends on nothing project-internal; `hnxformat` on `hnxcore`; `hnxanalysis` on `hnxcore`, `hnxformat`; `hnxdisk` on `hnxcore`, `hnxformat` (partition/FS definitions); `hnxmemory` on `hnxcore`; `hnxui` on all libs; `src/helper` shares only `HelperProtocol.hpp` and `core/util` with the GUI.
- One directory per concept; **one class per header/source pair named after the class**; tests mirror paths (`src/core/edit/PieceTree.cpp` ↔ `tests/unit/edit/PieceTreeTests.cpp`).
- Public headers live next to sources and are included as `#include "core/edit/PieceTree.hpp"` (target include dir = `src/`); `detail/` subdirectories are private.
- Generated files go to the build tree only (`gen_codepages.py` output is never committed); data files (`formats/`, `detectors/`, `schemas/`) are installed under `share/hnxhex/`.
- Every new file starts with an SPDX line: `// SPDX-License-Identifier: GPL-3.0-or-later` (code) or `# SPDX-License-Identifier: CC0-1.0` (format/detector definitions, D7); `reuse lint` runs in CI.

### 11.2 Coding standards

**C++23 (GCC ≥ 14, Clang ≥ 18, `-std=c++23`, no modules, D4).**

- **Errors:** library APIs return `hnx::Result<T>` = `std::expected<T, hnx::Error>` (`Error{code, message, context path/offset}`); no exceptions cross a library boundary. **Decision:** libraries are compiled with exceptions **enabled** (required by `std::bad_alloc`, standard containers and Catch2/Qt interop), but exceptions are used only internally for allocation failure and are caught at each public entry point and at every thread/task boundary (`TaskScheduler` catches `...` and converts to `Error{code::Internal}`); `throw` in `src/` requires a justification comment. `hnxhex-helper` is built with `-fno-exceptions`. Lua is compiled as C (error handling via `longjmp`), never from C++ code that has non-trivial destructors on the unwound path.
- **Ownership:** RAII everywhere; no raw `new`/`delete` (use `std::make_unique`/`make_shared`, containers, `std::pmr` for arena-style parse nodes); file descriptors are wrapped in `hnx::UniqueFd` (`core/util`); no owning raw pointers; raw pointers/references are non-owning.
- **Views:** `std::span<const std::byte>` for byte data (`std::byte` for bytes, `uint8_t` only for numeric math); `std::string_view` for read-only text; no `gsl` dependency; `Range` (`{u64 begin, end}`) for offsets; `u8/u16/u32/u64/i64` aliases in `core/util`.
- **Integers:** offsets/sizes are `uint64_t`; use `std::in_range`/checked arithmetic for narrowing; `-Wconversion` is an error; no signed/unsigned comparisons.
- **Naming (decision, one style):** types/concepts `PascalCase`; functions and methods `camelCase`; variables/parameters `camelCase`; **private/protected data members `m_camelCase`**, struct (plain data) members without prefix; constants `kPascalCase`; enums `enum class PascalCase { Value }`; namespaces lower-case (`hnx`, `hnx::fmt`, `hnx::an`, `hnx::ui`); macros `HNX_UPPER_SNAKE` (prefix mandatory, avoid macros otherwise); template parameters `PascalCase`. Files `PascalCase.hpp/.cpp` per class, lower-case for non-class files only when listed in the layout.
- **Headers:** extension `.hpp`, `#pragma once` (no include guards), self-contained (each header compiles alone; CI target `hnx_header_check` includes each header in a TU), forward-declare where possible. **Include order** (enforced by `clang-format` `IncludeCategories`): (1) own header, (2) other project headers `"core/…"`, (3) Qt (`<Q…>`, ui only), (4) third-party (`<yaml-cpp/…>`, `<capstone/…>`), (5) C++ standard, (6) C/POSIX/Linux headers.
- **Language rules:** `[[nodiscard]]` on `Result`-returning functions and accessors; `const`/`constexpr`/`noexcept` where true; `explicit` single-arg constructors; `override` always; `enum class` always; `std::format` for formatting (no iostream in hot paths); concepts instead of SFINAE; no `using namespace` in headers; no global mutable state except documented singletons (`CodecRegistry`, `FormatRegistry` accessed through the owning `Application` object).
- **Concurrency:** `std::jthread`/`std::stop_token` only through `TaskScheduler`; no detached threads; atomics need a comment stating the memory-order rationale when not `seq_cst`. **Thread-safety annotations:** Clang `-Wthread-safety` with capability macros from `core/util/ThreadAnnotations.hpp` (`HNX_CAPABILITY("mutex")`, `HNX_GUARDED_BY(m)`, `HNX_REQUIRES(m)`, `HNX_EXCLUDES(m)`, `HNX_ACQUIRE`, `HNX_RELEASE`), applied to `hnx::Mutex`/`hnx::SharedMutex` wrappers (thin `std::mutex` wrappers carrying the capability attributes, no-ops on GCC); every mutex-protected member is annotated; UI-thread-only classes assert with `HNX_ASSERT_UI_THREAD()` (debug builds).
- **Performance hygiene:** no allocation or lock in `ViewLayout`/renderer hot paths (preallocated `FrameModel` buffers); no `std::function` in per-byte loops; SIMD kernels live in `*_avx2.cpp`/`*_neon.cpp` compiled with per-file `-mavx2`/`-march` flags and runtime dispatch.
- **Comments:** explain *why*; public headers carry brief Doxygen-style (`///`) contracts including thread-safety and error semantics; TODOs must reference a task id (`TODO(M2.14)`).

**Qt rules (`src/ui` only).**

- Qt types never appear in core/format/analysis/disk/memory/helper/cli APIs; conversion helpers (`QString` ↔ `std::string_view` UTF-8, `QByteArray` ↔ `span`) live in `ui/platform/QtBridge.hpp`.
- **Widgets only, no QML/Qt Quick** (D1); custom hex view is a `QWidget`/`QRhiWidget`.
- Signals/slots use **function-pointer syntax** (`connect(a, &A::sig, b, &B::slot)`) or lambdas with a context object; `SIGNAL()`/`SLOT()` string macros are forbidden; no `foreach`/`Q_FOREACH`; `QT_NO_KEYWORDS` defined (use `Q_SIGNALS`, `Q_SLOTS`, `Q_EMIT`); `QT_NO_CAST_FROM_ASCII`, `QT_NO_CAST_TO_ASCII`, `QT_USE_QSTRINGBUILDER` and `QT_DISABLE_DEPRECATED_UP_TO=0x060800` set; user-visible strings through `tr()`; object ownership via parent-child or `std::unique_ptr`, never both.
- Long work never on the GUI thread (use `TaskScheduler`, results marshalled with `QMetaObject::invokeMethod(…, Qt::QueuedConnection)` through a `UiBridge`).
- Wayland-specific code only behind `ui/platform/` (no global-coordinate assumptions; no `QWidget::move()` on top-level windows for positioning).

### 11.3 Formatting and linting

**`.clang-format`** (repo root):

```yaml
BasedOnStyle: LLVM
Language: Cpp
Standard: c++20        # clang-format has no c++23 key; accepts c++20 for C++23 code
ColumnLimit: 110
IndentWidth: 4
TabWidth: 4
UseTab: Never
AccessModifierOffset: -4
NamespaceIndentation: None
PointerAlignment: Left
AllowShortFunctionsOnASingleLine: Inline
AllowShortIfStatementsOnASingleLine: Never
AllowShortLoopsOnASingleLine: false
AlwaysBreakTemplateDeclarations: Yes
BreakConstructorInitializers: BeforeComma
PackConstructorInitializers: Never
BinPackArguments: false
BinPackParameters: false
IncludeBlocks: Regroup
SortIncludes: CaseSensitive
IncludeCategories:
  - { Regex: '^"(core|format|analysis|disk|memory|helper|ui|cli)/', Priority: 2 }
  - { Regex: '^<Q',                                                  Priority: 3 }
  - { Regex: '^<(yaml-cpp|capstone|yara|pcre2|lua|openssl|unicode|sdbus|systemd)', Priority: 4 }
  - { Regex: '^<[a-z_]+>$',                                          Priority: 5 }
  - { Regex: '^<.*\.h>$',                                            Priority: 6 }
  - { Regex: '.*',                                                   Priority: 4 }
InsertBraces: true
ReflowComments: true
```

**`.clang-tidy`** (warnings-as-errors for the starred groups; run in CI on changed files with `compile_commands.json`, whole-tree nightly):

```yaml
Checks: >
  -*,
  bugprone-*,-bugprone-easily-swappable-parameters,-bugprone-exception-escape,
  cert-err33-c,cert-err34-c,cert-flp30-c,cert-msc50-cpp,cert-msc51-cpp,
  clang-analyzer-*,
  concurrency-*,
  cppcoreguidelines-init-variables,cppcoreguidelines-pro-type-member-init,
  cppcoreguidelines-slicing,cppcoreguidelines-special-member-functions,
  cppcoreguidelines-owning-memory,cppcoreguidelines-no-malloc,
  misc-*,-misc-non-private-member-variables-in-classes,-misc-include-cleaner,
  modernize-*,-modernize-use-trailing-return-type,-modernize-avoid-c-arrays,
  performance-*,
  portability-simd-intrinsics,
  readability-braces-around-statements,readability-container-size-empty,
  readability-identifier-naming,readability-implicit-bool-conversion,
  readability-redundant-*,readability-simplify-boolean-expr,
  readability-misleading-indentation,readability-else-after-return
WarningsAsErrors: 'bugprone-*,cert-*,clang-analyzer-*,concurrency-*,performance-*,cppcoreguidelines-owning-memory,readability-identifier-naming'
HeaderFilterRegex: '^.*/src/.*'
CheckOptions:
  - { key: readability-identifier-naming.ClassCase,           value: CamelCase }
  - { key: readability-identifier-naming.StructCase,          value: CamelCase }
  - { key: readability-identifier-naming.EnumCase,            value: CamelCase }
  - { key: readability-identifier-naming.FunctionCase,        value: camelBack }
  - { key: readability-identifier-naming.VariableCase,        value: camelBack }
  - { key: readability-identifier-naming.PrivateMemberPrefix, value: m_ }
  - { key: readability-identifier-naming.PrivateMemberCase,   value: camelBack }
  - { key: readability-identifier-naming.ConstexprVariablePrefix, value: k }
  - { key: readability-identifier-naming.ConstexprVariableCase,   value: CamelCase }
  - { key: readability-identifier-naming.NamespaceCase,       value: lower_case }
```

Other tools: **cmake-format** (`.cmake-format.yaml`: `line_width: 100`, `tab_size: 4`, applied to `CMakeLists.txt`, `cmake/*.cmake`, `src/**/CMakeLists.txt`), **yamllint** (`.yamllint.yaml`: extends `default`, `line-length: 140`, `truthy: {allowed-values: ['true','false']}`, applied to `formats/**`, `detectors/**`, `.github/**`, `packaging/**`; format files additionally validated against `schemas/hnxfmt.schema.json` by `hnxhex-fmt validate`), **ruff** (`pyproject.toml` `[tool.ruff]` line-length 100, target `py312`, rules `E,F,I,B,UP,SIM`) for `tools/*.py` and `tests/**/*.py`, `shellcheck` for `*.sh`, `reuse lint` for licences, `markdownlint-cli2` (relaxed: line length off) for `docs/` and `*.md`, `taplo`-free (no TOML in repo). **pre-commit** (`.pre-commit-config.yaml`, optional locally, run by CI as `pre-commit run --all-files`):

```yaml
repos:
  - repo: https://github.com/pre-commit/mirrors-clang-format
    rev: v18.1.8
    hooks: [{ id: clang-format, types_or: [c++, c] }]
  - repo: https://github.com/cheshirekow/cmake-format-precommit
    rev: v0.6.13
    hooks: [{ id: cmake-format }]
  - repo: https://github.com/adrienverge/yamllint
    rev: v1.35.1
    hooks: [{ id: yamllint }]
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0
    hooks: [{ id: ruff }, { id: ruff-format }]
  - repo: https://github.com/shellcheck-py/shellcheck-py
    rev: v0.10.0.1
    hooks: [{ id: shellcheck }]
  - repo: https://github.com/fsfe/reuse-tool
    rev: v4.0.3
    hooks: [{ id: reuse }]
  - repo: local
    hooks:
      - { id: no-qt-in-core, name: no Qt outside src/ui, entry: python tools/check_includes.py, language: system, pass_filenames: false }
      - { id: no-ai-trailer, name: no AI attribution trailers, entry: python tools/check_commit_msg.py, language: system, stages: [commit-msg] }
```

(Hook `rev` pins are the versions current at planning time and are bumped by Dependabot's `pre-commit` ecosystem.)

### 11.4 Commits

- **Conventional Commits 1.0**: `<type>(<scope>): <imperative subject ≤ 72 chars>`. **Types:** `feat`, `fix`, `perf`, `refactor`, `test`, `docs`, `build`, `ci`, `chore`, `style`, `revert`. **Scopes = module names:** `core`, `format`, `analysis`, `disk`, `memory`, `helper`, `ui`, `cli`, `formats` (definitions), `detectors`, `schemas`, `docs`, `tests`, `tools`, `packaging`, `build`, `ci`; optionally sub-module (`core/edit`). Breaking changes: `!` after scope plus a `BREAKING CHANGE:` footer. Example: `feat(core/edit): add persistent PieceTree with path-copying B+tree`.
- **Body explains why** (motivation, trade-offs, perf numbers), wrapped at 72–100 columns; reference the task id in a footer: `Task: M1.07`. Requirement ids may be listed as `Reqs: R3.2, R10.5`.
- **No AI attribution trailers** — no `Co-Authored-By:` lines naming AI tools or models, no "Generated with …" lines, in commits, PR descriptions or code comments. `tools/check_commit_msg.py` (commit-msg hook) and a `ci.yml` job reject commits whose message matches `/co-authored-by:.*(claude|anthropic|copilot|gpt|openai|gemini|codex|cursor|aider)/i` or `/generated (with|by)/i`. Human co-author trailers are fine. `Signed-off-by` (DCO) is optional.
- One logical change per commit; a commit builds and passes tests on its own (supports `git bisect`); no WIP commits on shared branches; never commit generated binaries, build output, datasets or fuzz crashers larger than 1 MiB.

### 11.5 Branch strategy

- `master` is **protected and always green**: required status checks (`ci / build-gcc`, `ci / build-clang`, `ci / format`, `ci / tidy`, `ci / golden`, `sanitizers / asan-ubsan`, `fuzz / smoke`, `ci / commits`), required PR, ≥ 1 approving review (human **or** a `hnx:reviewer` agent review recorded as a PR review/comment; the owner may override), linear-history rule **off** (merge commits are required), force-push and deletion disabled, branches must be up to date before merge, conversations resolved.
- **Branch names:** `feat/<milestone>-<slug>` (e.g. `feat/m1-piecetree`), `fix/<slug>`, `docs/<slug>`, `chore/<slug>`, `release/vX.Y.Z` (release prep only). One branch per task or small task group.
- **Merging:** `git merge --no-ff` (GitHub "Create a merge commit" is the only enabled merge method; **squash and rebase merges are disabled in repository settings**). **Never rebase or squash** — not locally, not on PR branches already pushed; resolve divergence by merging `master` into the feature branch. Merge commit message: `Merge feat/m1-piecetree: <task title> (M1.07)`.
- Feature branches are deleted after merge; tags `vX.Y.Z` are annotated and created only on `master` merge commits.

### 11.6 CI workflows (`.github/workflows/`)

Common rules: every `uses:` is **pinned by full commit SHA** with a trailing `# vX.Y.Z` comment (`step-security/harden-runner` first step; Dependabot `github-actions` ecosystem keeps pins updated); `permissions: contents: read` by default and elevated per job only; `concurrency: group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: true` on PRs; jobs run in `container: archlinux:latest` (initialised with `pacman-key --init && pacman-key --populate archlinux && pacman -Syu --noconfirm --needed base-devel git cmake ninja ccache clang llvm gcc qt6-base qt6-wayland kddockwidgets yaml-cpp nlohmann-json pcre2 icu openssl zlib-ng zstd lz4 xz bzip2 brotli capstone yara lua54 catch2 benchmark libsystemd weston sway grim wl-clipboard polkit` — the package list lives in `.github/arch-deps.txt` to keep one source); **ccache** via `actions/cache` keyed on `${{ runner.os }}-ccache-${{ matrix.compiler }}-${{ github.sha }}` with restore-keys fallback, `CCACHE_MAXSIZE=1G`, `CCACHE_COMPILERCHECK=content`.

| Workflow | Triggers | Jobs |
|---|---|---|
| `ci.yml` | `pull_request`, `push` to `master` | **build-gcc / build-clang** matrix (GCC 14+, Clang 18+; `cmake --preset dev -DCMAKE_CXX_COMPILER=…`, `cmake --build --preset dev`, `ctest --preset dev --output-on-failure -L "unit\|property"`); **format** (`clang-format --dry-run --Werror` on changed files, `cmake-format --check`, `yamllint`, `ruff`, `reuse lint`, `tools/check_includes.py`, `tools/check_deps.py`); **tidy** (`clang-tidy -p build` on files changed vs merge base via `git diff --name-only`; whole tree nightly); **golden** (`ctest -L golden`, then `hnxhex-fmt validate formats/**/*.hnxfmt.yaml detectors/*.hnxdet.yaml` — schema validation of **all** formats — and `hnxhex-fmt test` for all formats, classifier corpus accuracy report); **ui** (offscreen Qt tests + `wayland` label job, `continue-on-error` until stable per §9.6); **coverage** (`coverage` preset, `tools/check_coverage.py`, lcov artifact); **docs/trace** (`tools/gen_traceability.py --check`, markdownlint); **commits** (`tools/check_commit_msg.py` over the PR range); **provenance** (§9.1) |
| `sanitizers.yml` | PR (asan+ubsan), `schedule` nightly 02:30 UTC (tsan) | `asan` preset build + `ctest -L "unit\|property\|golden"` on Clang and GCC; nightly `tsan` job limited to `-R "TaskScheduler\|PageCache\|PieceTree\|Search\|Hash"` |
| `fuzz.yml` | PR touching `src/**` or `tests/fuzz/**` (60 s smoke per target, matrix of targets), nightly 03:30 UTC (1 h per target, libFuzzer + AFL++), `workflow_dispatch` (72 h campaign inputs `hours`) | `fuzz` preset build (Clang); runs `tests/fuzz/run_target.sh <name> <seconds>`; uploads crashers; caches corpora |
| `bench.yml` | PR touching `src/**`, `tests/bench/**`, `cmake/**`; nightly on `master`; `workflow_dispatch` (`update_baseline`) | `bench` preset build; callgrind micro gate + macro scenarios; compare with baseline (§7.7); optional `hnx-bench` self-hosted job; `$GITHUB_STEP_SUMMARY` table |
| `package.yml` | PR touching `packaging/**`; nightly; called by `release.yml` | **arch:** `makepkg -f --nocheck` in container as non-root user (`useradd builder`) using `packaging/arch/PKGBUILD-git`, `namcap` lint; **flatpak:** `flatpak/flatpak-github-actions/flatpak-builder` with `packaging/flatpak/io.github.hydranix.HNxHex.yml` (`org.kde.Platform//6.8`), bundle artifact; **appimage:** best-effort job (`continue-on-error: true`); runs `appstreamcli validate`, `desktop-file-validate`, `polkit` policy validation, D-Bus/service file lint |
| `release.yml` | push of tag `v*.*.*` | verify tag matches `project(VERSION)` and `CHANGELOG.md` section; build release artifacts (source tarball via `git archive`, Arch package, Flatpak bundle, AppImage, SBOM), `sha256sum` checksums + detached signatures (`minisign`/GPG with a repository secret), extract release notes for the tag from `CHANGELOG.md` (`tools/changelog_extract.py`), create the GitHub release (`gh release create`, `permissions: contents: write` for this job only), attach artifacts, trigger AUR update PR (manual maintainer step documented) |

Skeleton of `ci.yml` (abridged, illustrates conventions; `<sha>` placeholders are filled by `pinact`):

```yaml
name: ci
on:
  pull_request:
  push: { branches: [master] }
permissions: { contents: read }
concurrency: { group: "ci-${{ github.ref }}", cancel-in-progress: true }
jobs:
  build:
    runs-on: ubuntu-24.04
    container: archlinux:latest
    strategy:
      fail-fast: false
      matrix:
        compiler: [gcc, clang]
    steps:
      - run: |
          pacman-key --init && pacman-key --populate archlinux
          pacman -Syu --noconfirm --needed git
      - uses: actions/checkout@<sha>   # v4.2.2
        with: { fetch-depth: 0 }
      - run: pacman -S --noconfirm --needed - < .github/arch-deps.txt
      - uses: actions/cache@<sha>      # v4.2.0
        with:
          path: ~/.cache/ccache
          key: ccache-${{ matrix.compiler }}-${{ github.sha }}
          restore-keys: ccache-${{ matrix.compiler }}-
      - run: cmake --preset dev -DHNX_COMPILER=${{ matrix.compiler }}
      - run: cmake --build --preset dev
      - run: ctest --preset dev --output-on-failure
```

### 11.7 Release and versioning

- **SemVer 2.0.** Pre-1.0 milestones map to `0.x.0` per §10 (M1 → v0.1.0 … M9 → v0.9.0, M10 → v1.0.0); patch releases `0.x.y` for fixes. After 1.0: public surfaces covered by compatibility promises are the **format schema (`hnxfmt.schema.json` major version in `schema_version`)**, the `.hnxproj` sidecar format (migrations provided), the `hnxhex-fmt` CLI/JSON output, the helper D-Bus interface (`Helper1`), and the Lua `hnx.*` API; C++ library APIs are internal and unstable.
- **Version single-sourced** in the top-level `CMakeLists.txt` `project(HNxHex VERSION X.Y.Z LANGUAGES C CXX)`; everything else derives from it (`configure_file` → `src/core/util/Version.hpp`, desktop/metainfo release entries generated, PKGBUILD reads `pkgver` from the tag, `--version` output). CI fails when the tag, `project(VERSION)` and top `CHANGELOG.md` heading disagree.
- **`CHANGELOG.md`** follows *Keep a Changelog 1.1* (`[Unreleased]`, then `## [0.1.0] - YYYY-MM-DD` with Added/Changed/Deprecated/Removed/Fixed/Security); every user-visible PR adds a line under `[Unreleased]`.
- **Tags:** annotated `vX.Y.Z` on the merge commit on `master`; pre-releases `vX.Y.Z-rc.N`.
- **Release checklist** (`docs/user/release-checklist.md`; run on a `release/vX.Y.Z` branch merged to `master` with `--no-ff`):
  1. All milestone acceptance criteria met; open `Reqs:` traceability check passes.
  2. `ci`, `sanitizers`, `fuzz` (nightly last 7 days green), `bench` (no unaccepted regression) green on `master`.
  3. Manual matrix (§9.9) executed and pasted into the PR.
  4. Bump `project(VERSION)`; move `[Unreleased]` to the new version with the date; update `docs/` and screenshots/metainfo `<release>`.
  5. M10 only: helper security checklist (§8.5) signed off and 72 h fuzz campaign clean.
  6. Merge, tag `vX.Y.Z`, push tag → `release.yml` builds and publishes.
  7. Update AUR `hnxhex` (pkgver + checksums), submit/refresh Flathub manifest PR, verify downloads and `sha256sum -c`.
  8. Post-release: open `[Unreleased]` section, create next milestone issues.

### 11.8 `AGENTS.md` contents (proposed file text)

````markdown
# AGENTS.md — HNxHex

HNxHex: a fast, native-Wayland hex editor for Linux (C++23 + Qt 6 Widgets). UI-independent core libs,
headless CLI `hnxhex-fmt`, declarative file formats (YAML) + Lua escape hatch. Full plan: `plan.md`.

## Build & test
- Configure/build: `cmake --preset dev && cmake --build --preset dev`
- All tests: `ctest --preset dev --output-on-failure`; one test: `ctest --preset dev -R <regex>`
- Sanitizers: `cmake --preset asan && cmake --build --preset asan && ctest --preset asan`
- Format: `clang-format -i <files>`; lint: `clang-tidy -p build/dev <files>`; all hooks: `pre-commit run --all-files`
- Formats: `build/dev/src/cli/hnxhex-fmt validate|parse|detect|classify|test ...`
- Benchmarks: `cmake --preset bench && ctest --preset bench -L bench-smoke` (full gate runs in CI)
- Deps: system packages first (Arch: `pacman -S - < .github/arch-deps.txt`); `-DHNX_VENDOR_<LIB>=ON` to FetchContent.

## Layout
`src/core` (no Qt) · `src/format` · `src/analysis` · `src/disk` · `src/memory` · `src/helper` · `src/ui` (Qt) ·
`src/cli` · `formats/<category>/` · `detectors/` · `schemas/` · `docs/` · `tests/{unit,property,golden,fuzz,ui,bench,samples}` ·
`tools/` · `packaging/`. Dependency direction: core ← format ← analysis ← disk/memory ← ui. See plan.md §11.1.

## Rules (non-negotiable)
1. **No Qt outside `src/ui`.** Core/format/analysis/disk/memory/helper/cli never include `<Q...>`.
2. **Errors are `hnx::Result<T>` (`std::expected`).** No exceptions across library boundaries; no raw new/delete.
3. **Never block the UI thread; never read a whole file.** Long work runs on `TaskScheduler` with `std::stop_token`.
4. **Tests are required** with every change (unit; property when an oracle exists; golden for formats; fuzz target for parsers).
5. **Parsing untrusted input:** bounds-checked `Stream`, depth/size caps, decompression caps (plan.md §8.7).
6. **Never run the GUI as root.** Privileged access only via `hnxhex-helper` / udisks2 (plan.md §8).
7. **Commits:** Conventional Commits `type(scope): subject`; body says why; **no AI attribution trailers** (no `Co-Authored-By` for AI tools).
8. **Git:** feature branches `feat/<milestone>-<slug>`; merge with `git merge --no-ff`; **never rebase or squash**; never force-push `master`.
9. No network access, telemetry or auto-update code. SPDX header on every new file.
10. Use the names/paths in plan.md exactly; if you must deviate, stop and ask.

## Picking and doing a task
1. Open `plan.md` §10, choose an unblocked task (all `Depends:` merged) from the current milestone, branch `feat/<m>-<slug>`.
2. Touch only the task's **Files**; run its **Checks**; meet its **Done when**. Keep the diff 300–1500 lines.
3. Add the `Reqs:` ids to commit footers; update `CHANGELOG.md` if user-visible; run `python tools/gen_traceability.py --check`.

## Adding a file format (details: `docs/formats/AUTHORING.md`)
Formats are single YAML files; no C++ changes needed. The 6-step loop:
1. Copy the template: `cp formats/_template.hnxfmt.yaml formats/<category>/<id>.hnxfmt.yaml`
2. Edit it (id, magic, `seq`, `types`, `instances`, enums, validation, display hints).
3. `hnxhex-fmt validate formats/<category>/<id>.hnxfmt.yaml`
4. `hnxhex-fmt parse formats/<category>/<id>.hnxfmt.yaml <sample>` — inspect the JSON tree; errors name field path + offset.
5. Add golden data: `formats/<category>/<id>.tests/<sample>` (own/permissive samples only; record in PROVENANCE.md),
   then `hnxhex-fmt test <def> --update` and review `*.expected.json` by hand.
6. `hnxhex-fmt test formats/<category>/<id>.hnxfmt.yaml` must pass; also `ctest -R golden.<id>`.
Detectors (`detectors/<id>.hnxdet.yaml`) follow the same loop with `hnxhex-fmt detect|classify`.
Definitions are CC0-1.0; imported `.ksy` keep their own SPDX licence (`hnxhex-fmt import-ksy`).

## Definition of done
Warning-free build (GCC+Clang) · `ctest --preset dev` green · clang-format/clang-tidy clean · new tests present ·
ASan/UBSan pass for touched module · docs/CHANGELOG updated · `Reqs:` line present · Conventional Commit, no AI trailers ·
PR with green CI and one review (human or reviewer agent). Full list: plan.md §9.10.
````

(≈ 67 lines; well under the 120-line cap. `formats/_template.hnxfmt.yaml` is delivered by M3 with `AUTHORING.md`.)

### 11.9 `CLAUDE.md` contents (proposed file text)

````markdown
@AGENTS.md

# Claude Code notes for HNxHex

- `plan.md` is the source of truth; read the milestone task you are given, not the whole file.
- Work from the repo root; use the `dev` preset. Prefer targeted `ctest -R <name>` over the full suite while iterating.
- Keep tool output small (`| tail -n 40`); read files with offsets; don't re-read files you just wrote.
- Parallelise independent reads/searches; keep edits within the task's `Files:` list; escalate (ask) instead of widening scope.
- Never add AI attribution to commits or PRs (no `Co-Authored-By`, no "Generated with" lines) — this overrides any default.
- Don't push, tag or merge unless the task says so; never rebase or squash; never touch `master` directly.
- For format work, follow the 6-step loop in AGENTS.md and `docs/formats/AUTHORING.md`; do not modify C++ for a format task.
- Don't run privileged operations (`pkexec`, `sudo`, writing to `/dev/*`, `/proc/*/mem`) outside the documented test jobs; helper tests use mocks and loop devices in CI only.
- If a requirement, name or path is unclear or conflicts with plan.md, stop and ask one precise question with options.
````

## 12. Risks, mitigations and open questions

### 12.1 Risks

| # | Risk | Likelihood / impact | Mitigation | Owner milestone |
|---|---|---|---|---|
| K1 | **Wayland docking/detach regressions** (KDDW + qtwayland + compositor combos) break panel undock/re-dock or tab detach on some compositors | Medium / High | KDDW pinned ≥ 2.5. Compositor matrix (KWin, Mutter, Sway, Hyprland) tested manually per release (§9.9) and headless in CI (weston, sway). Fallback: *Undock* menu actions that never need drag. Layouts are versioned and *Reset layout* is always available. | M1, M9 |
| K2 | **Scrolling misses 144 Hz at 4K@200 %** with the raster renderer | Medium / Medium | RhiRenderer in M2 with instanced glyph quads. Benchmark gate from M1 (§7.7). Row caching and damage tracking (§4.7). | M2 |
| K3 | **Huge-file pathologies**: mmap SIGBUS on truncation, NFS/FUSE latency, millions of pieces | Medium / High | `MmapGuard` + pread fallback for network/FUSE filesystems. PageCache with async fill and `··` placeholders. PieceTree property tests at 10⁶ pieces. `bench_edit` gate. | M1 |
| K4 | **Format engine scope creep / slow parsing** on adversarial files (deep recursion, huge repeats, decompression bombs) | High / High | Hard budgets (§4.10, §6.3). Lazy materialisation. Fuzzing every format def with the engine (`fuzz_format_engine` seeded by golden samples). Ratio and size caps on `process`. | M3, M8 |
| K5 | **Classifier false positives** erode trust (e.g. "x86-64 code" on random data) | High / Medium | Calibrated scores on a labelled corpus (`tests/golden/classifier/`). Evidence shown for every verdict. Specificity ordering. "Unknown/insufficient evidence" is a first-class verdict. Precision ≥ 0.9 at the default threshold is an M4 acceptance criterion. | M4 |
| K6 | **Privileged helper vulnerability** (path confusion, PID reuse, D-Bus policy mistakes) | Low / Critical | Fd-passing design (no byte proxying). Pid+starttime checks. polkit per action. Hardened systemd unit. Fuzzed argument parsing. External review checklist (§8.5) before 1.0. Helper ships disabled-by-default in Flatpak (host install only). | M5, M6, M10 |
| K7 | **Kernel restrictions** (lockdown, `STRICT_DEVMEM`, `ptrace_scope`, `proc_mem.force_override`) make memory features look broken | High / Low | Runtime detection via `GetCapabilities` with explicit explanations in the UI (§4.13). Features degrade to "read own processes" or "not available, because …". | M6 |
| K8 | **Licence contamination** from imported definitions (ImHex-Patterns GPL-2.0, unknown-licence 010 templates, non-free samples) | Medium / High | Licence allow-list in `import-ksy --license-check`. REUSE lint in CI. `tests/samples/PROVENANCE.md` required for every sample. No ImHex or 010 content bundled. | M3, M8 |
| K9 | **Dependency churn**: Lua 5.5 becoming Arch default, Capstone 6 API break, OpenSSL 4 deprecations, Qt minor-version Wayland changes | Medium / Medium | Version pins with `FetchContent` fallbacks. Libraries behind interfaces (`Disassembler`, `YaraScanner`, `Codec`, `Hasher`). CI jobs on the Arch container (latest) and on the minimum-versions build (vendored). | all |
| K10 | **AI-agent-written code quality drifts** (inconsistent names, untested paths) | Medium / Medium | Spine names in plan §4/§10 are binding. Tasks are ≤ 12 files with explicit checks. AGENTS.md definition of done. clang-tidy and warnings-as-errors. Review gate before merge (§11.5). Traceability check in CI. | all |
| K11 | **Flatpak limits** make disk/memory mode confusing for Flathub users | High / Low | Capability detection with a guided "install host helper" dialog. AUR is the primary channel. Docs state the limits plainly. | M10 |
| K12 | **Headless Wayland UI tests are flaky in GitHub Actions containers** | Medium / Medium | Prototype in M0 (weston pixman headless + Qt). Retries only for compositor start-up, never for assertions. Sway headless as the second backend. Screenshot tests compare with a tolerance, using a fixed font bundle. | M0, M1 |

### 12.2 Open questions for the owner

1. **Licence confirmation.** Are you happy with **GPL-3.0-or-later** for the code (binaries effectively GPL-3.0 because of KDDockWidgets) and **CC0-1.0** for in-repo format definitions? The alternative is MIT for definitions; CC0 is chosen so they can flow into Kaitai's gallery and other tools.
2. **Project file placement default.** Should `.hnxproj` sidecars go next to the target file by default (current plan, like Synalyze It!) or always into `$XDG_DATA_HOME/hnxhex/projects/` (cleaner directories, but projects don't travel with the file)?
3. **Flathub scope.** Is a Flathub build with memory mode requiring a separate host-installed helper acceptable, or should Flatpak be limited to file and disk features and stop advertising memory mode?
4. **Scripting fallback.** If early format-authoring trials (M3) show agents writing noticeably worse Lua than JS, may QuickJS-ng be added as a second script engine in M8, at the cost of doubling the sandbox surface?
5. **ImHex `.hexpat` translator.** Is a post-1.0 subset translator (structs/enums/bitfields only, user-local files only, nothing bundled) worth planning, or should the porting guide remain the only path?

## 13. Traceability

Generated from the `Reqs:` lines of every §10 task (the same parsing `tools/gen_traceability.py` performs in CI, task M0 traceability). Every requirement of the prompt's §3 (R*), every §4 decision (D*) and the MVP quality bar (Q1) maps to at least one task.

| Requirement | Summary | Milestones | Tasks |
|---|---|---|---|
| R1.1 | native Wayland default, no XWayland | M1, M9 | M1.21, M1.40, M9.07 |
| R1.2 | fractional scaling crisp 125/150/175 | M1, M9 | M1.27, M1.40, M9.06 |
| R1.3 | SSD on KDE / CSD on GNOME | M1, M9 | M1.21, M1.40, M9.08 |
| R1.4 | clipboard (large), primary selection, DnD apps+tabs | M1, M2, M9 | M1.34, M1.40, M2.11, M2.12, M9.10 |
| R1.5 | portal file chooser + xdg-activation single instance | M1, M2, M9, M10 | M1.24, M1.40, M1.42, M2.32, M9.10, M10.03 |
| R1.6 | text-input-v3 IME | M1, M9 | M1.24, M1.35, M1.36, M1.39, M1.40, M9.09 |
| R1.7 | no global coordinates; docking/undocking works | M1, M2, M9 | M1.38, M1.40, M2.31, M9.07, M9.10 |
| R1.8 | system theme/accent + in-app themes | M9 | M9.01, M9.02, M9.05, M9.07 |
| R2.1 | menu bar 8 menus, full tree | M1, M2, M9 | M1.20, M1.21, M1.42, M2.05, M2.10, M9.11, M9.12 |
| R2.2 | toolbar + row-width combo (default 16, presets, auto-fit, custom) + extra items | M1 | M1.22 |
| R2.3 | tab bar (reorder, middle-click, detach, markers, tooltip) | M1, M2 | M1.23, M2.31 |
| R2.4 | monospace + offset column (bases, digits, 0x, relative) | M1, M2 | M1.25, M1.27, M1.30, M1.32, M2.21 |
| R2.5 | hex column (grouping, gap, display bases, case) | M1 | M1.25, M1.32 |
| R2.6 | text column encodings, placeholder, multi-byte across boundaries | M1, M2 | M1.11, M1.12, M1.26, M2.13 |
| R2.7 | column ruler | M1 | M1.25, M1.26, M1.29 |
| R2.8 | synced cursor/selection, distinct active caret | M1, M2, M4, M7 | M1.30, M2.02, M4.11, M7.05 |
| R2.9 | byte-class + structure colouring | M2, M3 | M2.29, M3.18 |
| R2.10 | modified highlight + age fading | M1 | M1.32 |
| R2.11 | minimap scrollbar | M1, M2, M4, M6 | M1.28, M2.28, M4.09, M4.24, M6.09 |
| R2.12 | dockable panels (13) via View, layout per mode | M1, M2, M3, M4, M5, M6, M7, M8, M9 | M1.38, M1.39, M2.17, M2.19, M2.25, M2.30, M3.16, M4.05, M4.07, M4.08, M4.11, M4.25, M5.15, M5.32, M6.09, M6.13, M7.06, M7.10, M8.02, M9.03, M9.04, M9.05, M9.12 |
| R2.13 | status bar fields | M1, M4 | M1.33, M4.25 |
| R3.1 | ByteSource abstraction + 5 implementations + caps | M1, M5, M6 | M1.01, M1.02, M1.03, M1.09, M5.06, M5.07, M5.16, M5.26, M5.27, M5.28, M5.29, M5.30, M5.31, M6.06 |
| R3.2 | piece tree, instant insert/delete 100 GB, insert/overwrite | M1, M2 | M1.05, M1.06, M1.07, M1.08, M1.31, M2.16 |
| R3.3 | unlimited undo/redo, coalescing, history panel | M1, M2 | M1.07, M1.31, M2.25 |
| R3.4 | save strategies (in-place, atomic, streaming+cancel, backup) | M1 | M1.09, M1.10, M1.37 |
| R3.5 | inotify external modification → reload/merge | M2 | M2.24 |
| R3.6 | never read whole file, bounded memory | M1 | M1.01, M1.02, M1.03, M1.04, M1.05, M1.08 |
| R3.7 | selection modes linear/block/multiple | M1, M2 | M1.08, M1.30, M2.01, M2.02, M2.04 |
| R3.8 | byte operations | M2 | M2.03, M2.04, M2.05, M2.33 |
| R3.9 | encrypt/decrypt + compress/decompress in place | M4 | M4.12, M4.13, M4.14 |
| R3.10 | copy/export/paste/import formats | M1, M2 | M1.34, M2.06, M2.07, M2.08, M2.09, M2.10 |
| R4.1 | Go To expression evaluator | M1, M2, M3, M5 | M1.13, M1.35, M2.20, M3.05, M3.19, M5.11 |
| R4.2 | find/replace modes + find-all list | M1, M2 | M1.14, M1.15, M1.36, M2.14, M2.15, M2.16, M2.17 |
| R4.3 | background multithreaded SIMD search, progress, cancel, live | M1, M2 | M1.14, M1.16, M1.36, M2.17 |
| R4.4 | bookmarks + range annotations in sidecar | M2, M7 | M2.18, M2.19, M7.12 |
| R4.5 | back/forward history | M2 | M2.20 |
| R4.6 | command palette + rebindable shortcuts (HxD defaults) | M1, M2, M9 | M1.20, M2.22, M2.23, M9.04 |
| R5.1 | full type list, editable, global LE/BE | M1 | M1.17, M1.18, M1.39 |
| R6.1 | signals | M4 | M4.01, M4.10, M4.15, M4.16, M4.17, M4.18, M4.19, M4.20, M4.21, M4.28 |
| R6.2 | verdict catalogue | M4, M8 | M4.16, M4.17, M4.18, M4.19, M4.20, M4.21, M8.09, M8.10 |
| R6.3 | ranked candidates + confidence + evidence + range | M4 | M4.15, M4.16, M4.25, M4.27 |
| R6.4 | whole-file scan, region map, carving | M4 | M4.23, M4.24, M4.26, M4.27 |
| R6.5 | detectors as plugins | M4 | M4.22 |
| R7.1 | disk mode, read-only default + unlock | M5 | M5.03, M5.06, M5.07, M5.08, M5.09, M5.33 |
| R7.2 | sector-aware view | M5 | M5.06, M5.10, M5.11 |
| R7.3 | partition map MBR/GPT + bar + open as tab | M5 | M5.12, M5.13, M5.14, M5.15, M5.16 |
| R7.4 | filesystem structure views | M5 | M5.17, M5.18, M5.19, M5.20, M5.21, M5.22, M5.23, M5.24, M5.25 |
| R7.5 | disk layout preset | M5 | M5.15, M5.32 |
| R7.6 | image containers + virtual disk | M5 | M5.26, M5.27, M5.28, M5.29, M5.30, M5.31, M5.32, M5.33 |
| R7.7 | process memory | M6 | M6.01, M6.02, M6.03, M6.04, M6.06, M6.07, M6.08, M6.09, M6.10, M6.11, M6.13, M6.14 |
| R7.8 | system memory with detection | M6 | M6.05, M6.12 |
| R7.9 | privilege model (helper, IPC, polkit IDs, checklist) | M5, M6, M10 | M5.01, M5.02, M5.03, M5.04, M5.05, M5.07, M5.09, M6.03, M6.04, M6.05, M6.07, M6.11, M6.14, M10.01, M10.03, M10.07, M10.08 |
| R8.1 | declarative single-file defs (all listed contents) | M3, M5, M8 | M3.01, M3.02, M3.05, M3.06, M3.07, M3.08, M3.09, M3.14, M3.15, M3.16, M3.17, M3.18, M3.19, M3.24, M3.27, M3.28, M3.29, M3.30, M3.31, M3.32, M3.33, M3.34, M3.35, M5.12, M5.13, M5.17, M8.11, M8.12, M8.13, M8.14, M8.15, M8.16, M8.17, M8.18, M8.19, M8.20, M8.21, M8.24, M8.25, M8.26, M8.27, M8.28, M8.29 |
| R8.2 | scripting escape hatch | M3, M5, M8 | M3.10, M3.11, M3.13, M3.27, M5.19, M5.23, M5.25, M8.07, M8.08, M8.22, M8.23, M8.31 |
| R8.3 | .ksy import + 010/ImHex evaluation + licensing | M3, M8 | M3.25, M3.26, M8.30 |
| R8.4 | custom view API | M8 | M8.01, M8.02, M8.03, M8.04, M8.05, M8.06, M8.08, M8.31 |
| R8.5 | detectors via same system | M4, M8 | M4.20, M4.22, M8.10 |
| R8.6 | discovery dirs + hot reload | M3, M4 | M3.12, M3.13, M3.15, M4.22 |
| R8.7 | JSON Schema | M3, M4, M8 | M3.03, M3.04, M3.20, M3.23, M4.22, M8.01 |
| R8.8 | hnxhex-fmt validate/parse/detect/test | M3, M4 | M3.12, M3.14, M3.20, M3.21, M3.22, M3.26, M3.36, M4.27 |
| R8.9 | AUTHORING.md + AGENTS.md section | M3, M8, M10 | M3.23, M3.24, M3.36, M8.31, M10.10 |
| R8.10 | errors name field path + offset | M3, M8 | M3.02, M3.04, M3.06, M3.07, M3.08, M3.20, M3.21, M3.27, M3.28, M8.07, M8.08, M8.32 |
| R8.11 | shipped format catalogue | M3, M5, M8, M10 | M3.28, M3.29, M3.30, M3.31, M3.32, M3.33, M3.34, M3.35, M3.36, M5.13, M5.14, M5.17, M5.18, M5.19, M5.20, M5.21, M5.22, M5.23, M5.24, M5.25, M5.26, M5.27, M5.28, M5.29, M5.30, M5.31, M8.11, M8.12, M8.13, M8.14, M8.15, M8.16, M8.17, M8.18, M8.19, M8.20, M8.21, M8.22, M8.23, M8.24, M8.25, M8.26, M8.27, M8.28, M8.29, M8.30, M8.32, M10.06, M10.07 |
| R9.1 | hashes/checksums | M4 | M4.02, M4.03, M4.04, M4.05, M4.13 |
| R9.2 | compare/diff | M7 | M7.01, M7.02, M7.03, M7.04, M7.05, M7.06, M7.13 |
| R9.3 | visualizations | M4, M7 | M4.08, M4.09, M7.07, M7.08, M7.09, M7.10, M7.13 |
| R9.4 | strings | M4 | M4.06, M4.07 |
| R9.5 | disassembly | M4, M8 | M4.10, M4.11, M8.05 |
| R9.6 | YARA | M7 | M7.11, M7.12 |
| R9.7 | (optional) node graph / native plugin API | M9 | M9.14 |
| R10.1 | cold start ≤ 300 ms | M1, M9, M10 | M1.41, M1.43, M9.13, M10.11 |
| R10.2 | first page ≤ 100 ms any size | M1, M9, M10 | M1.03, M1.04, M1.28, M1.29, M1.41, M1.43, M9.13, M10.11 |
| R10.3 | refresh-rate scrolling incl. 4K@200% | M1, M2, M7, M9, M10 | M1.25, M1.27, M1.29, M1.41, M1.43, M2.26, M2.27, M7.05, M9.14, M10.11 |
| R10.4 | search ≥ 1 GB/s, hashing near disk speed | M1, M4, M9, M10 | M1.14, M1.16, M4.01, M4.02, M4.04, M4.28, M9.14, M10.11 |
| R10.5 | O(log n) edits, instant undo | M1, M10 | M1.06, M1.07, M1.41, M10.11 |
| R10.6 | UI never blocked, cancellable | M0, M1, M2, M3, M4, M6, M7 | M0.06, M1.10, M1.16, M1.29, M1.33, M1.36, M1.37, M2.04, M2.33, M3.16, M4.04, M4.14, M4.24, M4.26, M6.10, M7.02, M7.04 |
| R10.7 | bounded memory caps | M1, M4, M6, M7, M9 | M1.03, M1.04, M1.41, M1.43, M4.23, M4.24, M6.10, M7.01, M7.02, M9.14 |
| R10.8 | benchmark suite + CI gate | M0, M1, M4, M5, M6, M7, M8, M9, M10 | M0.07, M0.08, M0.10, M1.41, M4.28, M5.33, M6.14, M7.03, M7.13, M8.32, M9.13, M9.14, M10.06, M10.09, M10.11, M10.12 |
| D1 | Language + UI toolkit (C++23, Qt 6 Widgets, KDDockWidgets) | M1, M2, M10 | M1.19, M1.21, M1.38, M2.26, M2.27, M10.12 |
| D2 | UI-independent core libraries + thin UI + headless CLI | M0, M5, M10 | M0.01, M0.02, M0.04, M0.05, M0.06, M0.07, M0.10, M0.11, M5.02, M10.12 |
| D3 | Format syntax (YAML) + scripting language (Lua 5.4) | M3, M10 | M3.01, M3.02, M3.03, M3.05, M3.10, M3.11, M3.25, M3.36, M10.12 |
| D4 | Build system, dependency policy, minimum compilers | M0, M10 | M0.02, M0.03, M0.04, M0.05, M0.08, M0.09, M0.11, M0.12, M0.13, M10.12 |
| D5 | Project file / session / layout storage | M1, M2, M10 | M1.19, M2.18, M2.30, M10.12 |
| D6 | Packaging: AUR, Flatpak, AppImage | M10 | M10.01, M10.02, M10.03, M10.04, M10.05, M10.08, M10.09, M10.10, M10.12 |
| D7 | Licence (GPL-3.0-or-later, CC0 definitions) | M0, M8, M10 | M0.01, M0.09, M0.12, M0.13, M8.30, M10.12 |
| Q1 | MVP faster/better-looking than GHex/Bless, on par with HxD core | M1, M10 | M1.42, M1.43, M10.11, M10.12 |
