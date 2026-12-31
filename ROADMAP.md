# Subtitle Studio roadmap

Milestones are proposed, not released. Prioritize a verified vertical slice and measurable correctness before expanding scope.

## Milestone 1 — Reliable renamed baseline

- [ ] Verify clean uv sync and API/UI startup.
- [ ] Migrate package metadata and lockfile together.
- [ ] Audit tracked job DB and subtitle sample rights.
- [ ] Document model discovery and offline behavior.

## Milestone 2 — Translation quality

- [ ] Expand independent Persian gold fixtures.
- [ ] Test context windows, glossary precedence, ASR noise, dialogue continuity and ZWNJ/RTL.
- [ ] Measure quality versus naive line-by-line translation.

## Milestone 3 — Localization workspace

- [ ] Add subtitle side-by-side review, cue-level regeneration, speaker profiles, line wrapping and reading-speed warnings.
- [ ] Preserve format invariants and resume correctness.

## Milestone 4 — Broader deployment

- [ ] Validate additional language pairs.
- [ ] Add batch folder processing and model/hardware guidance.
- [ ] Optional authorized speech-to-text.
- [ ] Tested portable setup and releases.

## Release gate

Document the exact environment and commands, run regression and negative-path checks, publish actual measurements, review dependency/data rights, and keep known limitations explicit. See [evaluation](docs/EVALUATION.md).
