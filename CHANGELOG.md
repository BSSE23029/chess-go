# Changelog

All notable changes to chess-go are documented here.

## [v0.1.1] - 2026-12-24

### Added

- `CITATION.cff` with citation metadata.
- Documentation for a reproducible self-play smoke check.

### Changed

- Fewer allocations in move making, opening search, and randomized search.
- The terminal UI respects the terminal foreground palette, with improved
  opt-in sprite silhouettes.

## [v0.1.0] - 2026-09-07

The first release candidate of the dependency-light Go chess toolkit.

### Added

- Legal chess rules, FEN/SAN/PGN helpers, perft, and undo/redo game state.
- Classical alpha-beta search with iterative deepening, transposition tables,
  move ordering, null-move and late-move reductions, quiescence search, and
  selectable strength/personality profiles.
- Material, positional, endgame, pawn-structure, passed-pawn, rook-activity,
  and king-safety evaluation terms.
- UCI-compatible engine mode, local and network match transports, TLS/mTLS,
  tournament orchestration, and storage examples.
- Responsive terminal UI with launcher settings, live resize handling,
  Unicode/text/emoji piece styles, compact fallbacks, and documented terminal
  compatibility checks.
- Reproducible multi-platform release archives with SHA-256 manifests.

### Verification

- `make verify` runs unit, race, vet, formatting, perft, file-size, package
  coverage, integration coverage, and PTY resize gates.
- Release archives target Darwin amd64/arm64, Linux amd64/arm64, and Windows
  amd64. Verify `SHA256SUMS` before installing an archive.
