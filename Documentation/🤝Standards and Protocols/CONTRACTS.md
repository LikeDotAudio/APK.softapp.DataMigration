# Contracts

## Crate

| Item | Detail | Kept by |
|---|---|---|
| Crate / library | `apkaudio-data-migration` 2.0.0 / `apkaudio_data_migration`, root `mod.rs` | `Cargo.toml` |
| Re-exports | `ias_importer`, `soundbase_importer`, `wwb_importer`, `csv_importer` | `mod.rs` |
| Own module | `data_editor` | `mod.rs`, `EDITOR.Data editor/data_editor.rs` |
| Dependencies | four importer crates by git rev; PDF importer as dev-dependency only | `Cargo.toml` |

## Data editor

`process_data_editor_command(DataEditCommand{target_file, operation: "append"|"modify"|"delete", row_id, payload}) -> Result<DataEditResult{status, target_file, records_modified}, String>`. The file is a JSON array; records are matched by `"id"` (string or number); rewrite by `<name>.edit.tmp` and rename.

`convert_marker_csv_to_mqtt_json(csv) -> Result<String, String>`: skips the header line; output `[{marker_id, value}]`.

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

Each table `headers` entry in `WEB.Frontend-Assets/SRC/FrontEnd/Gui_Frames/3_Data_Migration/*.json` must be a field of the record of its `topic` and of each `also_topics`. Kept by `tests/frame_headers.rs`.

## Launcher card

`display.json`: `name` "Data Migration", `category` "DataMigration", `entry` `mod.rs`, `tech` `rust`.
