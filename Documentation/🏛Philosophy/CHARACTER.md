# Character

A strict translator. Many formats go in, one shape comes out, and a blank column counts as a lie.

## Voice

- `mod.rs`: "A header with no field on the record renders as a blank column: no error, no log line, and it reads as a broken parser."
- `mod.rs`: "Must not: compile another repository's file."
- `data_editor.rs`: "is an `Err`, never a \"success\" that wrote nothing."
- `Cargo.toml`: "DEPENDS ON NOTHING OF NODE.BareMetal".

## Odd choices and scars

- The crate root is `mod.rs`, with no `src/` folder.
- The importers were once `#[path]` includes of files from other repositories. The 2026-10-30 audit made each one a crate with one owner.
- A check script that compared headers was removed. `tests/frame_headers.rs` now does that work.
- A folder name has a space: `EDITOR.Data editor`.
