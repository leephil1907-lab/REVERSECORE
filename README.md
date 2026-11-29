# REVERSECORE

**Understand the core.** A local-first reverse-engineering workspace for inspecting binaries, tracing evidence and documenting reproducible analysis.

[Open the REVERSECORE workbench](index.html) · [Architecture](docs/ARCHITECTURE.md) · [Engine reference](docs/ENGINE.md) · [Roadmap](docs/ROADMAP.md)

## Product interface

A responsive browser workbench is included at the repository root. Open `index.html` or serve the repository locally:

```bash
python -m http.server 8000
```

Visit `http://127.0.0.1:8000`. Browser triage runs locally: file signature identification, sampled entropy, printable strings, and SHA-256 for files up to 64 MiB in a secure browser context. It exports a JSON result. Samples are not uploaded or executed.

This browser preview is not a replacement for the Python engine. Full PE, ELF, Mach-O and DEX metadata parsing, APK/archive inspection, case manifests and standalone HTML/JSON reports remain in the Python CLI.

## Python engine quick start

Requirements: Python 3.10+; no mandatory runtime dependencies.

```bash
python -m pip install -e .
reversecore inspect ./sample.bin --json
reversecore apk ./application.apk --json
reversecore parse ./native-library.so
reversecore report ./sample.bin ./reports/sample.html
reversecore tools
reversecore case-init ./sample.bin ./cases/sample-001
reversecore case-note ./cases/sample-001 'Reviewed headers; no execution performed.'
reversecore archive ./application.apk
reversecore extract ./application.apk ./work/extracted
```

Or run without installing: `python -m reversecore.cli inspect ./sample.bin --json`.

## Included upstream projects

Ten upstream projects are tracked as Git submodules pinned to reviewed commit IDs: REA, Awesome Reverse Engineering, Ghidra, radare2, Rizin, JADX, Apktool, Frida, Androguard, angr and Binwalk. Their original code, licenses, histories and maintainers remain in their respective repositories.

```bash
git clone --recurse-submodules https://github.com/leephil1907-lab/REVERSECORE.git
cd REVERSECORE
bash scripts/import-upstreams.sh
```

For REA setup, use Node.js 22.19+ / 24.11+ / 26+ and review the setup plan before approving local agent-configuration changes:

```bash
cd third_party/rea
npx rea-agents@latest setup
```

## Repository layout

```text
REVERSECORE/
├── index.html, styles.css, app.js  # responsive local-first browser workbench
├── reversecore/                    # Python analysis engine and CLI
├── tests/                          # parser, archive and case tests
├── scripts/                        # upstream and Termux setup helpers
├── docs/                           # architecture, formats, security and usage
├── .github/workflows/               # Python and frontend CI
└── third_party/                    # pinned Git submodules
```

## Platform notes

- Python core: Python 3.10+ and standard library only.
- Browser interface: modern browser; Web Crypto hashing requires a secure context and is skipped above 64 MiB to limit browser memory use.
- Termux instructions: [docs/ANDROID-TERMUX.md](docs/ANDROID-TERMUX.md).
- Optional specialist integrations: [docs/INTEGRATIONS.md](docs/INTEGRATIONS.md). Tool detection is implemented; automated orchestration adapters are not.
- Format coverage: [docs/FORMATS.md](docs/FORMATS.md). Security boundaries: [docs/SECURITY.md](docs/SECURITY.md).

## Working principles

1. Analyze only software, devices, accounts and data you own or are authorized to examine.
2. Prefer static inspection before executing an unknown artifact.
3. Use isolated test environments for runtime analysis.
4. Preserve hashes, tool versions, commands and evidence for reproducibility.
5. Treat decompiler output and AI-generated explanations as hypotheses until verified.
6. Respect each upstream project's license and security policy.

## Current status

The repository includes the Python static inspection engine, tests, repeatable upstream import process and a responsive browser-based triage workbench. A hosted multi-user application, local API/job queue, authenticated workspaces and automated specialist-tool adapters remain future work. See [docs/ROADMAP.md](docs/ROADMAP.md).
