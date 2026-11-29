# Architecture

## Design goals
- Local-first, zero mandatory Python runtime dependencies.
- Deterministic, machine-readable outputs.
- Format parsers validate bounds before reading offsets.
- External tools are optional adapters, not hidden dependencies.
- Analysis of an input file never implies executing it.
- Browser preview performs triage locally and never uploads samples.

## Layers
1. **Browser intake** — local file selection, signature identification, sampled entropy, printable strings and bounded SHA-256 hashing.
2. **Python intake** — path validation, file size, SHA-256, format identification and strings.
3. **Format parsers** — PE, ELF, Mach-O and DEX metadata parsers.
4. **Package inspection** — APK and ZIP inventory, DEX string triage, native-library listing.
5. **Case evidence** — JSON manifest, intake report and append-only JSONL notes.
6. **Tool discovery** — detects optional specialist executables on PATH.
7. **Future adapters/API** — automated specialist-tool orchestration, hosted workspaces and job queue are not implemented.

## Data flow
```text
browser-selected file                 local Python file
        |                                     |
        v                                     v
signature / hash / entropy            intake + SHA-256
        |                                     |
        v                                     +--> PE | ELF | Mach-O | DEX
JSON browser report                         +--> ZIP/APK inventory
                                              |
                                              v
                                         case folder
                                         case.json
                                         intake-report.json
                                         evidence.jsonl
```

## Compatibility
Python 3.10+ is the declared baseline. The core uses only the Python standard library. The browser workbench requires a modern browser; Web Crypto hashing is available in secure contexts and is skipped for files larger than 64 MiB. Optional specialist tools have their own platform, runtime and licensing requirements.
