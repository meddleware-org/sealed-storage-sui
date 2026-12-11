# Changelog

All notable changes to `@meddleware/sealed-storage-sui` are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.0.15] - 2026-12-10

- The testnet publication is replaced by a fresh publish linking the new testnet `access_gate` `0xde8318d6…2b93` (`Move.toml` pins the access-gate commit that records it): package `0x6fb041ed…4c67`, new `PolicyConfig`; `Published.toml` and `deployments.json` record it (FU-0244). No source change.

### Fixed

- Spelling (D117, FU-0064): The package `author` reads `Meddleware` (it read `MeddleWare`).

## [0.0.14] - 2026-12-06

### Changed

- CI and the documentation move to Sui CLI 1.85.2 (`config/toolchain.env` in the workspace is the one source), and CI also builds against the mainnet framework (`--build-env mainnet`). `Move.lock` gains the mainnet framework pins. `scripts/publish.sh` default gas budget is 3 SUI (a package publish costs about 1 SUI of computation on Sui 1.85; 0.2 SUI ran out). No source change: 41 tests, coverage 100%.

## [0.0.13] - 2026-11-27

### Changed

- Documentation: every file is annotated line by line and has a header (every declaration of the modules and their tests has a doc comment); `CONTRIBUTING.md` and `AGENTS.md` added; README Development section; CLAUDE.md Commands, Gotchas and Related.
- The README says 41 tests (it said 37), and two test comments name `sealed-storage-client` (they named the old repository, `seal-client`).
- No behaviour change: the compiled bytecode of every module, tests included, is identical.

## [0.0.12] - 2026-11-12

transfer-authority.sh re-derives the multisig address from MULTISIG_PKS, MULTISIG_WEIGHTS and MULTISIG_THRESHOLD and refuses on a mismatch; the UpgradeCap needs its own UPGRADECAP confirmation; offline tests for the transfer script and multisig-address.sh.
