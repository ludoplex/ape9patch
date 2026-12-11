# ape9patch

**APE (Actually Portable Executable) binary rewriting and live delta patching.**

`ape9patch` extends [e9patch](https://github.com/GJDuck/e9patch) — Gregory J. Duck's static
binary rewriter — from `x86_64` Linux **ELF** binaries to
[Cosmopolitan](https://github.com/jart/cosmopolitan) **APE polyglot** binaries, across
AMD64 and AArch64.

Upstream e9patch is ELF-only: it reads an ELF header at the start of the file. An APE binary
is a single file that is simultaneously a DOS MZ executable, a shell script, a PE executable
and an ELF for each CPU architecture, and **its ELF headers are not at a fixed offset**. Each
one is text: the body of a shell `printf '\177ELF...'` statement in the first 8192 bytes. The
header that upstream expects at offset 0 is not there. `ape9patch` is the layer that makes APE
a rewritable target.

## Why APE needs its own layer

Structure as the APE specification defines it (`ape/specification.md` in jart/cosmopolitan),
measured on `cosmocc` 5.0.0 output (hello world, 542089 bytes). Background:
[`doc/ape-anatomy-analysis.md`](doc/ape-anatomy-analysis.md).

```
0x00000   "MZqFpD='" + MZ stub + shell-script bootstrap
0x0038D   printf '...'   x86-64 ELF header   (e_machine 62,  e_phoff 0xB48)
0x004AA   printf '...'   AArch64 ELF header  (e_machine 183, e_phoff 0xEA8)
0x00C98   x86-64 Mach-O header  (dd bs=1 skip=3224 count=528)
0x10000   x86-64 PT_LOAD R+X, vaddr 0x4200000
0x10A90   PE header, ImageBase 0x41F0000  (.text RVA 0x11000 at file 0x11000)
0x4C000   AArch64 PT_LOAD R+X, vaddr 0x800000000
0x844A5   ZipOS central directory (.cosmo, .symtab.amd64, .symtab.arm64)
```

Consequences that drive the design:

- **ELF headers are shell text.** There is one `printf` statement for each architecture, and
  `e_machine` of the decoded header says which one it is. The program headers at its
  `e_phoff` map virtual addresses to file offsets.
- **x86-64 code has two names.** Virtual address `0x4201000` through the ELF program headers
  and RVA `0x11000` through the PE section table give the same file offset. Each mapping is
  computed from its own headers; neither is assumed.
- **The AArch64 image is a separate range** with its own ELF header and program headers.
  Patching x86-64 bytes does not touch it, and vice versa.
- **ZipOS occupies the tail of the file**, holding `.cosmo` and the per-architecture symbol
  tables. A patch that overlaps it is refused unless the caller turns that protection off.

## What ships today

| Capability | Entry point |
|---|---|
| APE detection | `e9_ape_detect()` |
| APE parsing into image views | `e9_ape_parse()` -> `E9_APEInfo` |
| Address translation, ELF view per architecture | `e9_ape_vaddr_to_offset()` / `e9_ape_offset_to_vaddr()` |
| Address translation, PE view | `e9_ape_rva_to_offset()` / `e9_ape_offset_to_rva()` |
| In-place delta patching | `e9_ape_patch_offset()` / `e9_ape_patch_vaddr()` / `e9_ape_patch_rva()` / `e9_ape_patch()` |
| ZipOS entry enumeration | `e9_ape_zipos_list()` / `e9_ape_zipos_exists()` / `e9_ape_zipos_free_list()` |
| Live reload / hot patching | `src/e9patch/e9livereload.c` |
| Cross-platform process memory | `src/e9patch/e9procmem.c` |
| Info dump | `e9_ape_dump_info()` |

Live reload watches the source directory with `stat` polling — portable across the
platforms an APE runs on, rather than depending on a Linux-specific notify API — recompiles
through `posix_spawnp` (no shell), and applies patches to the mapped image.

Process memory access picks its backend when the binary starts: `/proc/PID/mem` on Linux,
NT process handles (`OpenProcess` / `NtReadVirtualMemory` / `WriteProcessMemory`, via the
toolchain's `libc/nt` headers) on Windows; macOS and the BSDs support self-patching only.

### Status — scope of the patching primitive

Patching is **same-size, in-place replacement** at a computed file offset: new bytes must be
the same length as the bytes they replace. This is what the live-reload path is built on
(`e9livereload.c` treats Binaryen-produced patches as same-size replacements).

Trampoline-based *insertion* — upstream's `e9trampoline` machinery, which is what gives
e9patch its ELF instrumentation power — is **not wired into the APE path**. A same-size
overwrite stays coherent because the PE and ELF views of the x86-64 code name the same file
bytes, and the AArch64 image and ZipOS are separate ranges;
trampoline-grade insertion on APE would additionally have to preserve coherence between the
image views, and that is not implemented here. The ELF and APE feature sets are not
equivalent.

## Layout

First-party APE work (no counterpart upstream):

```
src/e9patch/e9ape.c          e9ape.h          APE detect / parse / address map / patch
src/e9patch/e9livereload.c   e9livereload.h   live reload + hot patching
src/e9patch/e9procmem.c      e9procmem.h      unified cross-platform process memory
test/unit/ape_test.c                          APE parser and patcher tests
doc/ape-anatomy-analysis.md                   RE analysis of APE structure
specs/e9ape.schema  e9ape.sm                  APE model + state machine
specs/e9livereload.schema                     live-reload model
specs/behavior/livereload.sm                  live-reload state machine
specs/features/ape_detection.feature
specs/features/ape_patching.feature
specs/features/e9livereload.feature
test/livereload/                              test harness
```

Everything else is upstream e9patch, retained with its history intact. Upstream's own README
is preserved as [`README.e9patch.md`](README.e9patch.md).

## Build

The tool is built with the `cosmocc` toolchain, which is what lets one output
file run on Linux, macOS, Windows and the BSDs (x86-64 and AArch64). The
version and its sha256 are pinned in [`tool/cosmocc.mk`](tool/cosmocc.mk).

```sh
make -f Makefile.e9studio toolchain   # once: fetch cosmocc 5.0.0, verify sha256
make -f Makefile.e9studio             # build/e9studio.com (APE layer + tool)
make -f Makefile.e9studio check       # unit tests, --self-test, vendor tests
make -f Makefile.e9studio COSMOCC=/path/to/cosmocc-5.0.0   # reuse an unpacked toolchain
```

`Makefile.cosmo` remains as a compatibility entry point and forwards to the
same build. Upstream's `e9patch`/`e9tool` are still built natively with `make`
(see [`README.e9patch.md`](README.e9patch.md)). Details:
[`doc/cosmopolitan-port.md`](doc/cosmopolitan-port.md).

Every named function is indexed in [`FUNCTION_MANIFEST.md`](FUNCTION_MANIFEST.md)
and a `FUNCTION_SUBMANIFEST.md` per directory; they are regenerated with each
change and checked by a drift gate. No hosted CI runs, so run it before you push:
`sh .github/ci-kit/drift-gate.sh -C . -g 'python3 .github/ci-kit/manifest-gen.py .'`.

## Related

- [`cosmo-bde`](https://github.com/ludoplex/cosmo-bde) — the spec-driven C generation
  framework these specs are dogfooded against.
- [`e9studio`](https://github.com/ludoplex/e9studio) — IDE front-end: compile and edit C
  source with the resulting binary updated dynamically, DWARF symbol mapping, auto-CFG.

## License

**GPLv3+**, inherited from upstream e9patch.

Upstream e9patch is copyright © Gregory J. Duck and licensed GPLv3. This repository is a
derivative work: upstream commit history and copyright notices are preserved, and the APE
layer added here is released under the same terms. See [`LICENSE`](LICENSE).
