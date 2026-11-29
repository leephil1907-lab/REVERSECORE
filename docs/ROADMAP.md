# REVERSECORE Roadmap

## Phase 1 — Core workspace
- [x] Repository scaffold and upstream catalogue
- [x] Repeatable upstream import script
- [x] Static file identification and SHA-256
- [x] Printable strings and sampled entropy
- [x] Bounds-checked PE, ELF, Mach-O and DEX metadata parsers
- [x] Reproducible case manifests and evidence notes
- [x] Optional external tool detection
- [x] ZIP/APK/JAR inventory and safe extraction
- [x] Unit tests and Python CI workflow
- [x] Termux setup helper

## Phase 2 — Format adapters
- [x] PE header and section metadata parser
- [ ] Mach-O load-command parser
- [ ] Binary Android manifest decoding and component report
- [ ] ELF section, symbol and dependency report
- [ ] Firmware filesystem inventory

## Phase 3 — Analysis orchestration
- [x] Optional tool capability detection and version capture
- [x] Structured case manifest and append-only evidence notes
- [ ] Optional adapters for Ghidra, radare2, Rizin, JADX, Frida and Binwalk
- [x] Reproducible HTML/JSON reports
- [ ] PDF reports

## Phase 4 — Product interface
- [x] Responsive product website and browser workbench
- [x] Local browser triage: signature, sampled entropy, strings and JSON export
- [ ] Python local API and durable job queue
- [ ] Full browser-to-engine analysis orchestration
- [ ] User-separated workspaces and artifact access controls
- [ ] Hosted deployment, authentication and investigation bundles

The browser workbench is a local triage preview, not a hosted multi-user product and not a substitute for the Python format parsers. The roadmap is a plan, not a claim that unfinished features are implemented.
