# Tech landscape (verified 2026-12-20)

Method: local `pacman -Si/-Qi/-Ss` on Arch (kernel 7.2.14-arch1-1) plus web searches. "Arch" facts are authoritative for the local repos at this date. Web facts carry a URL; anything not confirmed is marked **unverified**. Search snippets were thin for protocol/kernel/udisks details, so those rows lean on local files (`/usr/share/polkit-1/actions`, `/proc/config.gz`) where possible.

## 1. Qt

| Item | Fact / version | Licence | Source | Implication for HNxHex |
|---|---|---|---|---|
| Current Qt on Arch | qt6-base / qt6-wayland **6.12.1** (extra); 6.13.0beta1 in kde-unstable | GPL-3.0-only, LGPL-3.0-only, commercial, Qt-GPL-exception-1.0 | local `pacman -Si qt6-base` | Target 6.12 on Arch. App GPL-3.0-or-later is compatible with Qt GPL-3.0/LGPL-3.0. |
| Latest LTS | **Qt 6.12 LTS**, released 2026-09-30 (5-year support, CRA-compliance noted) | as above | https://qt.io/blog/qt-6.12-released , https://www.phoronix.com/news/qt-6.12-lts-released | Set minimum Qt 6.8 (previous LTS, **unverified** still supported) for distro users; CI on 6.12. |
| Qt 6.12 new features | QML hot reload, Qt Canvas Painter graduated, Flexbox, HarmonyOS; no Wayland-specific item found | – | https://doc.qt.io/qt-6.12/whatsnew612.html | Nothing in 6.12 changes the Widgets plan. |
| wp_fractional_scale_v1 + wp_viewporter | Client impl committed 2022-12-07 (so Qt 6.5+; exact first release **unverified**) | – | https://code.qt.io/cgit/qt/qtwayland.git/log/src | Fine on any Qt >= 6.5. Hex view must handle fractional devicePixelRatio (render at device pixels). |
| cursor-shape-v1 | Client impl 2023-06-01 (Qt 6.6+ likely; **unverified** exact) | – | https://code.qt.io/cgit/qt/qtwayland.git/log/src | OK on 6.8+. |
| xdg-toplevel-drag | Switched from qt-toplevel-drag to xdg-toplevel-drag 2024-02-02 (Qt 6.8-era; **unverified** exact) | – | https://code.qt.io/cgit/qt/qtwayland.git/log/src | Needed for tab/window detach drag; require >= 6.8, test on KWin/Mutter. |
| xdg-dialog-v1 | Client 2024-03-27; listed in Qt 6.8 docs | – | https://doc.qt.io/qt-6.8/qtwaylandcompositor-attribution-xdg-dialog-v1.html | Modal dialog parenting works on 6.8+. |
| text-input-v3 | Listed in Qt 6.9 client docs; v3 support commit 2023-12-13 | – | https://doc.qt.io/qt-6.9/qtwaylandclient-index.html | IME for hex/ASCII edit fields OK on 6.8+ (**unverified** earlier). |
| xdg-activation-v1, xdg-decoration, primary selection | Not confirmed by search (**unverified** first versions; all long-standing in qtwayland) | – | – | Do not rely on specific versions; feature-detect, no hard dependency. |
| QRhiWidget | **Since Qt 6.7**, tech-preview-grade compatibility in 6.7; class is in QtWidgets, needs Qt::GuiPrivate for QRhi types, shaders via `qt_add_shaders()` | – | https://doc.qt.io/qt-6/qrhiwidget.html | GPU phase feasible on >= 6.8. Isolate behind an interface; QRhi API is private-API so pin to Qt minor. |
| AT-SPI on Wayland | Qt accessibility uses AT-SPI over D-Bus, independent of display server; **unverified** in search | – | – | Implement QAccessibleInterface for the hex view; works on Wayland via AT-SPI. |
| QDockWidget floating/re-dock on Wayland | Not verified; floating window position cannot be set by client on Wayland (see KDDW) | – | https://docs.kdab.com/kddockwidgets-manual/2.0.0/qpa-wayland.html | Another reason to use KDDockWidgets, not QDockWidget. |

## 2. Docking

| Item | Fact / version | Licence | Source | Implication |
|---|---|---|---|---|
| KDDockWidgets | Arch `kddockwidgets` **2.5.1-1** (extra, Qt6); v2.5.0 added LayoutSaver per-window save/restore | **GPL-2.0-only OR GPL-3.0-only** (Arch: GPL-2.0-only, GPL-3.0-only) + KDAB commercial | https://newreleases.io/project/github/KDAB/KDDockWidgets/release/v2.5.0 , https://docs.kdab.com/kddockwidgets-manual/latest/licensing.html | Licence matches GPL-3.0-or-later app (use under GPL-3.0-only terms; GPL-3.0-or-later app combining with GPL-3.0-only lib yields effective GPL-3.0). Exact SPDX string for the lib should be confirmed from upstream `LICENSES/` (**unverified**). |
| KDDW Wayland | Supported since 1.2.0, tested on KWin and weston; layout restore cannot restore floating-window positions (protocol forbids client geometry); QPA wayland notes in manual | – | https://kdab.com/kddockwidgets-1-2-0-released , https://docs.kdab.com/kddockwidgets-manual/2.0.0/qpa-wayland.html | Accept that floats restore without position on Wayland. |
| KDDW layout format | LayoutSaver serialises to JSON (**unverified** in this pass; widely documented) | – | https://docs.kdab.com/kddockwidgets-manual/2.0.0/print.html | Store dock layouts as JSON in user config; version them. |
| Qt Advanced Docking System | LGPL-2.1; Arch package only in AUR (`qt5-advanced-docking-system` seen; Qt6 variant **unverified**); Wayland support claim on a mirror only, **unverified** | LGPL-2.1 | https://aur.archlinux.org/packages/qt5-advanced-docking-system , https://index.ros.org/r/qt_advanced_docking_system/ | Not in official repos. |
| Recommendation | **KDDockWidgets 2.x** | | | In Arch extra, documented Wayland story, GPL-compatible. |

## 3. Capstone

| Item | Fact / version | Licence | Source | Implication |
|---|---|---|---|---|
| Latest stable | **5.0.9** (2026-05-28); 6.0.0 still alpha (Alpha11 latest seen) | BSD-3-Clause | https://www.capstone-engine.org/ (via search), https://github.com/capstone-engine/capstone/releases | Build against 5.x API; abstract behind our own interface so 6.0 (breaking API) can be adopted later. |
| Arch | `capstone` 5.0.9-1 (extra) | BSD-3-Clause | local | Available. |
| Architectures | x86/x64, ARM, ARM64, MIPS, RISC-V, PPC, etc. are in 5.x; per-arch RISC-V completeness **unverified** | – | https://github.com/capstone-engine/capstone | Offer x86/x64/ARM/ARM64 first; RISC-V/MIPS as "supported if built". |

## 4. YARA vs YARA-X

| Item | Fact / version | Licence | Source | Implication |
|---|---|---|---|---|
| libyara | Arch `yara` **4.5.8-2** (extra) | BSD-3-Clause | local | Stable, packaged, C API. |
| YARA-X | 1.0.0 stable 2025-06-04; PyPI shows 1.23.0 (2026-11-05); C API crate `yara-x-capi` 1.17.0 on docs.rs; **not in Arch repos** | BSD-3-Clause (**unverified** in this pass) | https://blog.virustotal.com/2025/06/yara-x-100-stable-release-and-its.html , https://docs.rs/yara-x-capi , https://pypi.org/project/yara-x | C API exists but needs Rust toolchain/cargo-c build; no distro package. Start with libyara behind an interface; YARA-X as optional backend later. |

## 5. Scripting

| Item | Fact / version | Licence | Source | Implication |
|---|---|---|---|---|
| Lua 5.5 | **5.5.0 released 2025-12-22**; Arch `lua` is **5.5.1-1**; `lua54` 5.4.9-1 also in extra. 5.4.8 was upstream 5.4 as of 2025-06 per lua.org; Arch ships 5.4.9 | MIT | https://lua.org/versions.html , https://groups.google.com/g/lua-l/c/jW6vCnhVy_s , local | Plan said Lua 5.4: still available as `lua54`, but default `lua` is now 5.5. Decide: pin 5.4 (vendored/`lua54`) for stability or move to 5.5. Recommend 5.4 now, evaluate 5.5. |
| Sandbox facts | Lua: custom `lua_Alloc` for memory cap, `lua_sethook` count hooks for instruction limits, `string.unpack` handles 64-bit ints with `j`/`J`; standard Lua knowledge, **unverified** by fetch this pass | – | https://www.lua.org/manual/5.4/ | Build sandbox from `luaL_requiref` of safe libs only; allocator limit + count hook + no `io/os/debug/package`. |
| Luau | Arch `luau` pkg exists (version "1", MIT); integer support / sandbox features **unverified** | MIT | local | Not needed; Luau has no 64-bit ints (**unverified**), poor fit for binary work. |
| quickjs-ng | Arch 0.18.0-1 | MIT | local | Alternative only; not planned. |

## 6. Config / data libs

| Item | Fact / version | Licence | Source | Implication |
|---|---|---|---|---|
| yaml-cpp | Arch **0.9.0-1**; exceptions carry `mark` (line/column) — **unverified** by fetch, well-known API (`YAML::Mark`) | MIT | local; https://github.com/jbeder/yaml-cpp | Usable for error positions in format-definition diagnostics. |
| rapidyaml | Not in Arch repos | MIT | local | Skip. |
| nlohmann/json | Arch **3.12.0-3** | MIT | local | OK. |
| json-schema-validator (pboettch) | Arch `json-schema-validator` **2.4.1-1**; supported drafts **unverified** (project documents draft-7) | MIT | local; https://github.com/pboettch/json-schema-validator | Pin schemas to draft-7. |

## 7. Regex

| Item | Fact / version | Licence | Source | Implication |
|---|---|---|---|---|
| PCRE2 | Arch `pcre2` **10.50-1** (core); 10.47 announced 2025-10-21; JIT supports normal and soft/hard partial modes via distinct code paths; non-UTF mode is default build mode | BSD-3-Clause WITH PCRE2-exception | https://groups.google.com/g/pcre2-dev/c/CiTSA5FYZHU , https://man.archlinux.org/man/pcre2jit.3.en | Use 8-bit lib without PCRE2_UTF for byte search; enable partial matching for chunk-boundary scans; JIT optional. |
| Hyperscan / Vectorscan | `hyperscan` 5.4.2-3 in extra (x86 only); `vectorscan` not in Arch repos | BSD-3-Clause | local | Optional accelerator; x86-only. Skip for v1. |

## 8. Disk images

| Item | Fact / version | Licence | Source | Implication |
|---|---|---|---|---|
| libewf | Arch `libewf` **20140816-1** (very old snapshot) ; upstream status experimental | LGPL-3.0-or-later | local; https://github.com/libyal/libewf | Arch version is a 2014 snapshot: do not depend by default; optional, build from source for newer. |
| libqcow / libvhdi / libvmdk | **Not in official Arch repos**; AUR **unverified**; upstream alpha status; libvhdi alpha, libvmdk alpha | LGPL-3.0-or-later | https://github.com/libyal/libvhdi , https://github.com/libyal/libvmdk | LGPL-3 is GPL-3 compatible; treat as optional dynamic plugins. |
| qemu-img | Arch `qemu-img` 11.1.4-1; specs: https://www.qemu.org/docs/master/interop/qcow2.html , https://github.com/libyal/libvmdk (VMDK), https://learn.microsoft.com/openspecs/windows_protocols/ms-vhdx/ (VHDX) | GPL-2.0 | local | Fallback: shell out to `qemu-img convert`/`qemu-nbd` for formats we lack, or implement qcow2 reader from spec. URL contents not re-verified this pass. |

## 9. udisks2 / polkit / sd-bus

| Item | Fact / version | Licence | Source | Implication |
|---|---|---|---|---|
| udisks2 | Arch **2.12.1-1** | GPL-2.0-or-later / LGPL-2.0-or-later | local | OK. |
| OpenDevice | `Block.OpenDevice(mode s, options a{sv}) -> (fd h)`, present since 2.7.x series (changelog evidence) | – | https://storaged.org/udisks/docs/gdbus-org.freedesktop.UDisks2.Block.html , https://src.opensuse.org/pool/udisks2/src/commit/729777b50dbcd68d794adc7b6edc5573c1ba5b0886cb81a061b050a9b8fd7abb/udisks2.changes | Minimum udisks 2.8 is safe. Signature stated from docs; verify with introspection at runtime. |
| Polkit actions | **Confirmed locally**: `org.freedesktop.udisks2.open-device` and `org.freedesktop.udisks2.open-device-system` in `/usr/share/polkit-1/actions/org.freedesktop.UDisks2.policy`. Docs warn action IDs are not guaranteed stable | – | local; https://storaged.org/udisks/docs/udisks-polkit-actions.html | Prefer udisks OpenDevice for block devices; our own helper only for what udisks cannot do. |
| Flatpak | `--system-talk-name=org.freedesktop.UDisks2` grants system-bus name access; whether OpenDevice fd passing works from sandbox **unverified** (fd passing over D-Bus is supported by the bus; not tested) | – | https://docs.flatpak.org/en/latest/sandbox-permissions.html | Test early. |
| sd-bus fd passing | `SD_BUS_TYPE_UNIX_FD` ('h') supported by sd-bus; systemd on Arch is 262.2 | LGPL-2.1-or-later | local; https://www.freedesktop.org/software/systemd/man/latest/sd_bus_message_append.html (not fetched) | OK. |

## 10. Linux kernel memory access (local kernel 7.2.14 verified)

| Item | Fact | Licence | Source | Implication |
|---|---|---|---|---|
| proc_mem.force_override | Boot param `always\|ptrace\|never`; added by 2024 patch (backported to stable 6.6/6.11 series); Arch config: `CONFIG_PROC_MEM_ALWAYS_FORCE=y` (default always) | – | https://github.molgen.mpg.de/mariux64/linux/commit/41e8149c8892ed1962bd15350b3c3e6e90cba7f4 , local `/proc/config.gz` | Writes to read-only mappings via /proc/PID/mem work on Arch by default; other distros may differ. Read-only viewer should not need force. |
| /proc/PID/mem access check | Checked at **open** (ptrace-access mode at open; later read uses the stored mm); fd passed via SCM_RIGHTS stays usable — standard kernel behaviour, **unverified** by fetch | – | https://man7.org/linux/man-pages/man5/proc_pid_mem.5.html (not fetched) | Helper can open and pass fd; confirm with a test. |
| Yama ptrace_scope | Local value **1** (restricted: only descendants unless CAP_SYS_PTRACE) | – | local `/proc/sys/kernel/yama/ptrace_scope` | Attach to arbitrary processes needs the helper (CAP_SYS_PTRACE) or user is parent. |
| process_vm_readv | Same ptrace_may_access(PTRACE_MODE_ATTACH_REALCREDS) rules as ptrace; **unverified** by fetch | – | https://man7.org/linux/man-pages/man2/process_vm_readv.2.html (not fetched) | Same permission model as /proc/PID/mem. |
| /dev/mem | Local: `CONFIG_DEVMEM=y`, `CONFIG_STRICT_DEVMEM=y`, `CONFIG_IO_STRICT_DEVMEM=y` | – | local | Only low 1 MiB / non-RAM ranges readable; physical RAM viewing via /dev/mem is effectively unavailable. |
| /proc/kcore | `CONFIG_PROC_KCORE=y`; needs root/CAP_SYS_RAWIO at open (**unverified**) | – | local | Kernel memory view = optional, root-only helper feature. |
| Lockdown | `CONFIG_SECURITY_LOCKDOWN_LSM=y`; current mode `[none]`; integrity/confidentiality modes block /dev/mem and kcore (**unverified** by fetch) | – | local `/sys/kernel/security/lockdown` | Detect lockdown at runtime and show a clear message. |

## 11. Format-library licences

| Item | Fact | Licence | Source | Implication |
|---|---|---|---|---|
| Kaitai formats gallery | Licence is **per file** via `meta/license`/comments; entries are CC0-1.0 or MIT | per file | https://github.com/kaitai-io/kaitai_struct , https://formats.kaitai.io/xref.html | Bundle only files whose `meta/license` is checked and recorded; ship an attribution list. |
| Kaitai compiler / runtimes | Compiler GPLv3+, runtimes MIT or Apache-2.0; C++ STL runtime exact licence **unverified** | GPL-3.0+ / MIT | https://github.com/kaitai-io/kaitai_struct/blob/master/README.md | Generated code is usable in a GPL app. |
| ImHex-Patterns | **GPL-2.0** (per mirror/index; **unverified** upstream); ImHex GPL-2.0 | GPL-2.0 | https://awesome.ecosyste.ms/projects/github.com%2FWerWolv%2FImHex-Patterns , https://en.wikipedia.org/wiki/ImHex | GPL-2.0-only is **not** compatible with GPL-3.0-or-later when combined; do not copy patterns into the app. Reference only, or ask upstream. |
| ImHex PatternLanguage (libpl) | Licence **unverified** (separate repo) | ? | https://github.com/iTrooz/PatternLanguage | Do not link until verified. |
| 010 Editor templates | Not researched (**unverified**) | ? | – | Do not bundle; user-supplied import only. |

## 12. Packaging

| Item | Fact | Source | Implication |
|---|---|---|---|
| Flatpak sandbox | PID namespace hides host processes by default; `--device=all` gives device nodes; `--system-talk-name=NAME` narrow system-bus access; broad system-bus discouraged | https://docs.flatpak.org/en/latest/sandbox-permissions.html , https://blogs.gnome.org/alexl/2017/01/20/the-flatpak-security-model-part-2-who-needs-sandboxing-anyway/ | Process-memory view is impractical in Flatpak; block devices via udisks OpenDevice plus `--system-talk-name=org.freedesktop.UDisks2` is the viable route. Portal file chooser and xdg-activation in Flatpak **unverified**. |
| AppImage | Polkit helpers must be installed system-wide; **unverified** by fetch | – | Ship helper via distro package; AppImage runs without privileged features. |

## 13. Headless Wayland for CI

| Item | Fact | Source | Implication |
|---|---|---|---|
| weston | Arch **15.0.1-3**; `--backend=headless` renders in memory, usable to capture outputs/test clients; known EGL "surfaceless" pitfalls in CI | https://man.archlinux.org/man/weston.1.en , https://gitlab.freedesktop.org/wayland/weston/-/issues/729 | Use with software rendering (`--renderer=pixman`, **unverified** flag name in 15). |
| cage 0.3.1, sway 1:1.12 + grim 1.5.0 | Available in extra; sway headless via `WLR_BACKENDS=headless` + `WLR_RENDERER=pixman`; not tested here | local | Candidate with grim for screenshots. |
| kwin_wayland --virtual | Not verified | – | Skip. |
| Recommendation | weston headless (pixman) first; fall back to Qt `offscreen` platform for most tests | | Reliability in GitHub container **unverified**; prototype early. |

## 14. Hash/compression

| Item | Arch version | Licence | Implication |
|---|---|---|---|
| BLAKE3 (`libblake3`) | 1.8.7-1 | CC0-1.0 OR Apache-2.0 (OR Apache-2.0 WITH LLVM-exception) | Use system lib. |
| xxHash | 0.8.4-1 | BSD (lib) / GPL2 (CLI) | Use. |
| zlib-ng | 2.3.3-1 | Zlib | Use compat mode if needed. |
| zstd | 1.6.0-1 | BSD-3-Clause OR GPL-2.0-only | Use under BSD. |
| lz4 | 1:1.11.1-1 | BSD-2 lib / GPL CLI | Use. |
| xz | 5.8.5-1 | 0BSD/PD/LGPL/GPL | Post-CVE-2024-3094 status: current 5.8.x; only build from signed official tarballs. |
| brotli | 1.2.1-1 | MIT | Use. |
| bzip2 | 1.0.8-6 | BSD | Use. |
| OpenSSL | **Arch has 4.1.1-1**, not 3.x (Apache-2.0) | Apache-2.0 | Plan said "OpenSSL 3": Arch now ships 4.x; support both, avoid deprecated APIs. RC4/MD4 etc. in legacy provider (3.x behaviour; 4.x **unverified**); SHA-3/BLAKE2 present in default provider (BLAKE2 yes, **unverified** for 4.x). |

Sources: local `pacman -Si`; zstd/xz upstream: https://github.com/facebook/zstd , https://tukaani.org/xz/ (not fetched).

## 15. Testing tooling

| Item | Arch version | Licence | Implication |
|---|---|---|---|
| Catch2 | 3.16.1-1 | BSL-1.0 | v3 OK. |
| rapidcheck | r1056.ff6af6f-5 (snapshot) | BSD | Low-activity project (maintenance status **unverified**); acceptable, vendor via FetchContent pin. |
| Google Benchmark | 1.10.0-1 | Apache-2.0 | OK. |
| AFL++ | 5.03c-1 | Apache-2.0 | OK. |
| libFuzzer | in LLVM/clang 23.1.7 (maintenance mode, **unverified** statement) | Apache-2.0 WITH LLVM-exception | Use clang `-fsanitize=fuzzer`. |

## 16. GitHub Actions

Not verified by search this pass (**unverified**). Known practice: `archlinux:latest` container needs `pacman-key --init && pacman-key --populate` and `pacman -Syu` first; ccache via cache action; pin actions to full SHAs. See https://docs.github.com/actions and https://hub.docker.com/_/archlinux .

## 17. Toolchain

| Item | Fact | Licence | Source | Implication |
|---|---|---|---|---|
| CMake | Arch **4.5.2-1** | BSD-3-Clause | local | Presets v6+ available (>=3.25 gives v6). Minimum 3.28 is conservative. |
| GCC | Arch **16.2.1** | GPL-3.0-or-later WITH GCC-exception-3.1 | local | std::expected, std::print, std::flat_map all available on GCC 16 (flat_map since libstdc++ 15, from knowledge, **unverified** by fetch). |
| Clang | Arch **23.1.7** | Apache-2.0 WITH LLVM-exception | local | Min Clang 18 is fine; flat_map in libc++ since 20 (knowledge, **unverified**). |
| Ninja | 1.13.2-3 | Apache-2.0 | local | OK. |

## Recommendations

- Target Qt 6.12 LTS (min 6.8) because 6.12.1 is in Arch and 6.8 has xdg-toplevel-drag/xdg-dialog.
- Use KDDockWidgets 2.5.x because it is in Arch extra, GPL-licensed, and has documented Wayland support.
- Use Capstone 5.0.9 behind an abstraction because 6.0 is still alpha with breaking API.
- Use libyara 4.5.8 first, YARA-X optional later, because YARA-X has no Arch package and needs Rust for its C API.
- Pin Lua 5.4 (`lua54`) initially because Arch default `lua` is now 5.5.1; reassess 5.5.
- Use PCRE2 8-bit non-UTF with partial matching because byte-oriented search over chunks is the use case.
- Use udisks2 `OpenDevice` for block devices because polkit actions `open-device`/`open-device-system` exist locally.
- Treat libewf/libqcow/libvhdi/libvmdk as optional dlopen plugins because Arch only has a 2014 libewf and the rest are alpha.
- Do not copy ImHex-Patterns (GPL-2.0) or libpl into the tree until licence compatibility is confirmed.
- Bundle only Kaitai formats with an explicit per-file CC0/MIT `meta/license`.
- Support OpenSSL 3.x and 4.x because Arch already ships 4.1.1.
- Use weston headless with pixman plus Qt `offscreen` for CI, and prototype early because reliability is unverified.
- Re-check all **unverified** rows before the plan is frozen: Qt Wayland first-version mapping, KDDW SPDX, YARA-X licence, kernel lockdown behaviour, Flatpak fd passing, GitHub Actions notes.
