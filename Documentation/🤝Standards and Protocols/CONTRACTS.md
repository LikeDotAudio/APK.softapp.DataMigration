# Contracts

## Crate

| Item | Detail | Kept by |
|---|---|---|
| Crate / library | `apkaudio-data-migration` 2.0.0 / `apkaudio_data_migration`, edition 2021, root `mod.rs`; no binary, no feature, no `[workspace]` key | `Cargo.toml:32-39` |
| Re-exports | `ias_importer`, `soundbase_importer`, `wwb_importer`, `csv_importer` | `mod.rs:26-29` |
| Own module | `data_editor` | `mod.rs:31-32` |
| Dependencies | four importer crates by git rev (IAS `efbc74f`, Soundbase `4a7125d`, WWB `cabdf32`, CSV `235ab6d`); PDF importer `dfecac3` as dev-dependency only; `serde`, `serde_json` | `Cargo.toml:41-54` |

## Data editor

`process_data_editor_command(DataEditCommand{target_file, operation: "append"|"modify"|"delete", row_id, payload}) -> Result<DataEditResult{status, target_file, records_modified}, String>`. The file is a JSON array; records are matched by `"id"` (string or number); rewrite through `<file stem>.edit.tmp` (`set.json` gives `set.edit.tmp`) and rename, as pretty JSON with a final newline (`data_editor.rs:9-22, 36-96`).

- `append`: `payload` must be an object; `row_id` becomes `id` when the payload has none; an existing id is an error.
- `modify`: `payload` must be an object; its keys replace the keys of the row.
- `delete`: `payload` is not used.
- Success gives `status:"success"`, `records_modified:1`. A missing file, a file that is not an array, an unknown operation or a missing row gives `Err`.

`convert_marker_csv_to_mqtt_json(csv) -> Result<String, String>`: skips the header line; splits at each comma (no quote rules); drops a line with fewer than two parts; output `[{marker_id, value}]`, both trimmed strings (`data_editor.rs:108-124`).

## Records the frames draw

| Source | Record fields (crate) | Result fields |
|---|---|---|
| IAS | `IasChannel{zone, group, device, name, freq_mhz, band_info}` | `status, source_format, file_path, total_channels, skipped_rows, channels` |
| Soundbase | `SoundbaseChannel{group, model, band, name, preset, spacing, frequency_mhz}` | same shape |
| Wireless Workbench | `WwbChannel{device_uid?, device_name, manufacturer?, model?, band, channel_number?, channel_name, frequency_mhz, zone}` | same shape |
| CSV | `StandardRfRecord{zone, group, device, channel_name, frequency_mhz, band}` | `status, source_file, pattern, pattern_name, total_records, skipped_rows, records` |

Each struct is in `DATATYPE/DATATYPE.wireless.*/SRC/importer/src/lib.rs`.

## Bus (kept by the workers, not by this crate)

| Topic | Payload | Retained |
|---|---|---|
| `APK.audio/System/Protocols/wireless_<ias\|soundbase\|wwb\|csv>/outgoing/job` | `{job_id, filename, text \| content_b64}` | no |
| `.../incoming/result` | `{schema: 1, job_id, ok, result, error}` | no |

## Frame headers

Each table `headers` entry in `WEB.Frontend-Assets/SRC/FrontEnd/Gui_Frames/3_Data_Migration/*.json` must be a field of the record of its `topic` and of each `also_topics`. The test reads `headers`, `topic` and `also_topics` from each table object. The workers it knows are `wireless_ias`, `wireless_soundbase`, `wireless_pdf` (through the `also_topics` of the Soundbase table), `wireless_wwb` and `wireless_csv`. Fixtures: `../../DATATYPE/DATATYPE.wireless.*/test_data/` (PDF: `SRC/importer/fixtures/`). Run with `cargo test --locked`. Kept by `tests/frame_headers.rs:19-30, 52-68, 108-156, 161-227`.

## Launcher card

`display.json:2-7`: `name` "Data Migration", `category` "DataMigration", `icon`, `description`, `entry` `mod.rs`, `tech` `rust`.

## Nested repositories

`.gitmodules:1-6`: `Documentation Management/` and `Download folder cleanup/`. Each has its own contracts page.

## Audit coverage

Read line by line: `mod.rs`, `EDITOR.Data editor/data_editor.rs`, `tests/frame_headers.rs`, `Cargo.toml`, `.gitmodules`, `display.json`, `README.md`, this page. Not read: `Cargo.lock` (lock file), the other generated pages under `Documentation/`, the screenshots. The importer crates and the frames belong to other repositories. The record field lists in "Records the frames draw" were not checked against those crates. The tests were not run.
