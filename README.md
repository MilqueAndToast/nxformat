<p align="center">
  <img src="docs/nxformat.png" alt="NXFormat" width="900">
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/github/license/fab918/nxformat" height="20" align="top"></a>
  <a href="https://github.com/fab918/nxformat/actions/workflows/ci.yml"><img alt="Upstream CI" src="https://github.com/fab918/nxformat/actions/workflows/ci.yml/badge.svg?branch=main" height="20" align="top"></a>
  <a href="https://github.com/MilqueAndToast/nxformat/releases/tag/v1.0.3e"><img alt="Local Decryption 1.0.3e" src="https://img.shields.io/badge/release-1.0.3e-blue" height="20" align="top"></a>
</p>

NX is an archive format for decrypted Nintendo Switch and Switch 2 games.
One `.nx` file holds a base game, its updates and its DLC. NXConvert creates
and edits these files; a header-only C++17 reader lets emulators load them.

- Files are split into independent RAW or Zstd blocks, so a random read only
  decodes the block it needs.
- Identical blocks are stored once, across files, updates and DLC.
- Updates and DLC can be added or removed later without rewriting the base.
- Every read is checked with CRC-32C; `verify` checks every file SHA-256.
- A small recipe (about 2 KB for a gamecard) can rebuild the original
  DNSP/DXCI byte for byte. `--no-recipe` turns it off.
- Input: supported encrypted NSP/XCI, decrypted DNSP/DXCI, extracted folders and NUP archives.

Fork of [fab918/nxformat](https://github.com/fab918/nxformat). Credit to its author and contributors for NXFormat, NXConvert, and the original documentation.

## Standalone app

The latest published fork build is [Local Decryption 1.0.3e for Windows x64](https://github.com/MilqueAndToast/nxformat/releases/download/v1.0.3e/NXConvert-Local-Decryption-1.0.3e-Windows-x64.zip). The fork's [releases page](https://github.com/MilqueAndToast/nxformat/releases) also provides source packages.

This source tree incorporates upstream NXConvert 1.0.4. The next fork release
version is `1.0.4a`. Build from source with Rust 1.95 or newer:

```sh
cargo build --release --locked --manifest-path app/Cargo.toml
```

## Added in this fork

- **Local decryption:** load `prod.keys` and optional `title.keys` in the GUI or CLI to convert supported encrypted NSP/XCI files directly, with matching updates and DLC.
- **DLC DataPatch updates:** convert complete materialized NUP views and complete native Data NCAs, preserving target IDs and version requirements. Base-dependent raw patches remain unsupported. [Scope](docs/DATAPATCH.md).
- **Sparse NCA3:** stream mapped content and generate missing regions as zeros, without a full decrypted temporary package. Missing game data still requires its matching update.
- **Multi-program NUP:** generate or load a TOC-bound mapping in the GUI or CLI to retain native primary/auxiliary programs, matching updates and separate DLC. Generation requires consistent embedded metadata. [Usage and limits](docs/NUP-COMPATIBILITY.md).
- **NUP launch and version handling:** use validated native launch metadata for supported nonzero-index programs. Missing native application versions and DLC minimums stay explicitly unresolved, with a separate warning and opt-in; known conflicts still reject.
- **Queue tools:** generate required NUP mappings in a batch with per-file review and automatic session cleanup. Mark existing output files and remove their games from the queue with **Skip Already Existing**; existence does not verify their contents.

Originals remain intact. With decryption enabled, recipes default off; enabled recipes rebuild decrypted bytes. [Usage and key requirements](LOCAL-DECRYPTION.md).

## Prior fork validation

| Feature | Status |
|---|---|
| NCA3 NSP/XCI, CTR and CTR-EX decryption | Tested with real game dumps |
| Sparse NCA3 and skip-hash modes | Synthetic tests only; sparse base/update conversion, strict NX verification and recipe replay pass. Real sparse games remain untested |
| Explicit multi-program NUP mapping | Synthetic cases and real multi-program conversions, strict verification and source-file comparison passed; gameplay untested |
| Complete DataPatch DLC updates | Real materialized NUP conversion, strict verification and full source comparison pass; native conversion/decryption remains synthetic-tested. Gameplay untested |
| Batch mappings, session cleanup and output checks | Automated GUI workflow/layout tests with synthetic sources; see [test details](TESTING.md) for native visual evidence and limits |
| Encrypted Switch 2, NCA0/NCA2, XTS content sections, NCZ/NSZ/XCZ | Unsupported |
| Emulator gameplay; this fork on Linux/macOS | Untested |

Sparse limits: 1,000,000 mappings and 64 MiB of table data per section. Already-decrypted Switch 2 inputs retain upstream support. [Test details](TESTING.md).

## Command line

Run `nxconvert` with no arguments to open the window, or use the command line. See the [CLI reference](docs/CLI.md) for local decryption and mapping options.

```bash
nxconvert pack game.dnsp game.nx            # create an archive
nxconvert add game.nx update.dnsp           # add an update or DLC
nxconvert contents game.nx                  # list what is stored
nxconvert remove game.nx SNAPSHOT_IDENTITY  # remove a version or DLC
nxconvert verify game.nx                    # full integrity check
nxconvert compact game.nx                   # reclaim unused space
nxconvert pack-nup game.nup game.nx --platform switch2
nxconvert extract game.nx folder/           # export the game files
```

`nxconvert --help` lists every command and option.

By default, `extract` creates a `.nxrestore.zst` recipe in the output folder.
Keep it beside the exported files. With a valid recipe and an unchanged export,
`nxconvert pack-tree folder/ restored.nx` restores the exact original archive.

## Performance against NUP V1

**Don't expect higher average FPS from switching to NX**. Its main benefits are lower memory usage and faster access to uncached data, which may reduce loading delays and I/O-related stutters, especially on memory-constrained devices.

The upstream benchmarks below compare NX and NUP ([Eglantine's reader](https://github.com/fab918/Eglantine/blob/6da821f83f402cb288f6d078b9e3c21955e0b54f/src/core/file_sys/nup_container.cpp)) under identical conditions.

![Read time: NUP v1 and NX](docs/benchmarks/native-read-performance.png)

| Read time (ms, lower is better) | Cache | NUP v1 | NX |
|---|---:|---:|---:|
| 8 first accesses, 4 KiB | 128 MiB | 86.129 | **0.758** |
| 512 scattered reads, all cached | 128 MiB | **0.081** | 0.161 |
| Sequential 32 MiB, first pass | 32 MiB | 26.989 | **9.418** |
| Sequential 32 MiB, second pass | 32 MiB | 2.663 | **1.788** |

![Memory: NUP v1 and NX](docs/benchmarks/native-read-memory.png)

| Peak resident / private memory (MiB) | NUP v1 | NX |
|---|---:|---:|
| 8 first accesses | 222.3 / 134.5 | 33.9 / 17.6 |
| 512 scattered reads, all cached | 222.3 / 134.6 | 54.8 / 26.5 |
| Sequential 32 MiB, first pass | 128.8 / 83.3 | 98.1 / 50.3 |
| Sequential 32 MiB, second pass | 113.2 / 67.6 | 97.9 / 50.0 |

These are synthetic access patterns on real content, not gameplay.

## Repository

| Folder | Content |
| --- | --- |
| [packer/](packer/) | Rust library and the `nxconvert` commands |
| [app/](app/) | NXConvert desktop app (egui) |
| [ffi/](ffi/) | C API |
| [reader/](reader/) | C++17 reader sources; [dist/](dist/) is the copy to vendor |
| [packages/](packages/) | xmake package recipe |
| [tests/](tests/) | Fixtures, conformance tests, fuzz target |
| [docs/](docs/) | [Format specification](docs/SPEC.md) |

## Tests

Needs Rust, Python 3.14+, a C++17 compiler and libzstd.

```bash
cargo test --locked --manifest-path packer/Cargo.toml
cargo test --locked --manifest-path ffi/Cargo.toml
python tests/conformance/validate_fixtures.py
python tests/conformance/test_reader.py
python tests/conformance/test_rust_writer.py
```

CI runs the full set on Windows, Linux and macOS. No real game files are used.

## License

[MIT](LICENSE). Not affiliated with Nintendo.

Fork releases follow [upstream-based versioning](docs/FORK-RELEASES.md).
