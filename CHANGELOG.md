# Changelog

All notable changes to ALICE-VCS will be documented in this file.

## [Unreleased]

### Security
- 依存: alice-sign を 0.3 に上げた 公開鍵は読む時に検査され (曲線上に無い点・正規でない符号化・位数の小さい点を拒む)、`KeyPair::from_seed` は seed を参照で取る 鍵・署名の byte 列は同じ
- 依存: alice-sign を 0.2 に上げた (ed25519-dalek 3 / curve25519-dalek 5.1.0) RUSTSEC-2026-0620 (curve25519-dalek 4.x の AVX-512 backend の scalar 乗算) の版を解決から外す 鍵・署名の byte 列は同じ (alice-sign の golden で固定)

### Changed
- security-audit: cargo-audit と cargo-deny を taiki-e/install-action (commit で固定) の prebuilt で入れ、版を cargo-deny 0.22.1 / cargo-audit 0.23.0 に固定した (版の無い cargo install は rust-toolchain 1.92.0 で cargo-deny 0.22.1 を build できなかった)
- `scripts/sibling_coverage_guard.py` と試験を共有の新しい bytes に揃えた (git の branch = main で引く alice-* も sibling として数える)
- `alice-sign` の git rev を 8a1b00d に上げた (HMAC-SHA256 の追加のみ、使っている API と byte 列は同じ)

### Security
- CI: `security-audit.yml` を追加 毎回新しい解決で `cargo audit` と `cargo deny --all-features check all` を走らせ、解決と deny の graph がこの crate を含むこと (0 件は失敗) を検査する ignore する勧告は無い 週次は木曜 04:05 UTC
- `deny.toml` を追加: alice-vcs の AGPL 側を crate 単位の exception で許可、alice-sign の git source を許可

### Added
- CI: `Test (public siblings)` job `cargo test --all-features` を走らせ、cargo の失敗、失敗した試験、通った試験が 194 件未満のどれでも失敗 `ci/**` の push でも走る `scripts/preflight.sh` は生成し直して同じ step を持つ

### Changed
- `auth` feature (既定で有効) の `signed_commit` の Ed25519 (`KeyPair` / `PublicKey` / `Signature`) を `alice-sign` (MIT OR Apache-2.0、公開、git rev 5420e71) から取るようにした 型と鍵・署名の byte 列は同じ (これまでの依存先も同じ型を `alice-sign` から再公開していた) 既定の feature で公開の source だけで build できる
- License の SPDX 識別子を非推奨の `AGPL-3.0` から `AGPL-3.0-only` に (`Cargo.toml` の `AGPL-3.0-only OR LicenseRef-Commercial`、README の表記、`deny.toml` の exception) 条文 (`LICENSE-AGPL` / `LICENSE-COMMERCIAL.md`) と利用条件は不変
- **License: `AGPL-3.0` → `AGPL-3.0 OR LicenseRef-Commercial` (dual-licensed、2026-09-27)** AGPL 側の条件は変更なし (既存 AGPL 利用者への影響ゼロ)、商用という選択肢が追加されただけ SPDX が AGPL 単独だと cargo-deny / FOSSA / SBOM に「商用オプションなし」と見えるため宣言を dual に 変更点: SPDX / `LICENSE` → `LICENSE-AGPL` / `LICENSE-COMMERCIAL.md` (商用トリガー 6 条件 = クローズド製品・商用 SaaS・エッジ / ファームウェア配布・plugin 再配布・プラットフォーム NDA・保証、社内利用は AGPL 側で無償と明記) / README の選択肢表 商用窓口は法人 `contact@extoria.co.jp`

## [0.1.1] - 2026-03-04

### Added
- `ffi` — 20 `extern "C"` FFI functions (AstTree, diff, Repository, branch)
- Unity C# bindings (`bindings/unity/AliceVcs.cs`) — 20 DllImport + AstTree/Repository classes
- UE5 C++ header (`bindings/ue5/AliceVcs.h`) — 20 extern C + RAII FAstTree/FRepository wrappers

### Fixed
- `cargo fmt` trailing whitespace in source files

## [0.1.0] - 2026-02-23

### Added
- `ast` — `AstTree`, `AstNode`, `AstNodeKind` (Root/CsgOp/Primitive/Transform/Parameter/Group/Material/Keyframe/Custom), `NodeValue`, O(1) HashMap index
- `diff` — `diff_trees` minimal edit script: Insert, Delete, Update, Relabel, Move
- `codec` — binary patch encoding/decoding (4-12 bytes per op)
- `merge` — structural 3-way `merge_patches` with `Conflict` detection
- `store` — content-addressed `SnapshotStore` (Merkle DAG, FNV-1a hashing)
- `commit` — `Commit`, `Branch`, `Repository` model
- `gc` — `collect_garbage` / `dry_run` for unreachable snapshot removal
- `no_std` + `alloc` support (`std` feature opt-in)
- 149 unit tests + 1 doc-test

### Fixed
- `or_insert_with(Vec::new)` → `or_default()` (clippy)
