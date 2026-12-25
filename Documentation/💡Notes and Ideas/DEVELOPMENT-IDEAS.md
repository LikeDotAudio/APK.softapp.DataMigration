# Development ideas visible in the code

Roadmap items are only in the APK.audio `roadmap.htm`. This repository's history cites ROAD-3452, ROAD-3535 and ROAD-3731.

| Idea | Where | Reason |
|---|---|---|
| Parsers without a bus | importers; workers publish | A test cannot write to the live bus. |
| Consumer-driven contract test | `tests/frame_headers.rs` | The real frames are the only true header list. |
| One owner for each parser | `Cargo.toml` revs | A change has one home. |
| Jobs are not retained | worker envelope | A retained job would run again. |
| Versioned answer | `job::SCHEMA` | Readers can see a change of shape. |
