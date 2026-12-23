# FPKG-Title-Editor

Reuse the codes from phantomptr/ps5upload, separate the PS5 fpkg game title rename feature into a tiny program. All thanks to @phantomptr and AI.

Changes the game names (one per language) and the default language inside a PS5/PS4 fake package. GPL-3.0-or-later (see LICENSE), made from
PS5Upload 13.1.53. The other crates are unmodified copies, except `pkg_name.rs` and its tests
(December 2026): `plan_changes` and what it needs were added, to change the default language.

- `engine/crates/ps5upload-fpkg/src/pkg_name.rs`: the rename function, with the default language added
- `engine/crates/ps5-dump-forge-patch`: the original undo journal
- `engine/crates/fpkg-title-editor`: the window (`window.rs`), the unsaved edits (`draft.rs`) and the safe-save steps (`package.rs`)

Build on Windows with Rust 1.97 or newer (GNU toolchain) and MinGW-w64:

    cd engine
    set WINDRES=windres
    cargo build --release --target x86_64-pc-windows-gnu -p fpkg-title-editor
