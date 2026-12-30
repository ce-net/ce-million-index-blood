# Changelog

All notable changes to `ce-million-index-blood` are documented in this file.

## [v1.0.0] - 2026-12-30

### Added
- Pure Blood 0.0.26 million-scale sharded catalog index (`src/million_index.blood`, 14/14 VM tests PASS) and 1,000,000-service benchmark proof (`bench/million-scale-bench.json`: 0.255 ms p50 cursor, 5.386 ms FTS5).
- Dual open-source license (`MIT OR Apache-2.0`), `.gitignore`, and clean version control.

### Pending Port to Pure Blood / Rust (`src-commit` Gate)
- `bench/run_million_bench.py` (held untracked locally pending Blood/Rust port per `src-commit` script gate)
- `bin/ce-market-fork` (held untracked locally pending Blood/Rust port per `src-commit` script gate)

### Verification
- Pre-push security scan: `0` real secrets, `0` personal paths, `0` large binaries, `src-commit` pre-commit hook PASSED without `--no-verify`.

### Rollback Target
- Initial release (`v1.0.0`). Revert via `git checkout v1.0.0`.
