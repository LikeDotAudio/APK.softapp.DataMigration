# Manual: Data Migration

This manual uses Simplified Technical English.

## Purpose

Data Migration reads wireless coordination reports from other tools. It makes channel records that the APK OS can show. This repository is a Rust library. It has no screen of its own.

## Before you start

- Use an APK OS bench with the `wireless_ias`, `wireless_soundbase`, `wireless_wwb` and `wireless_csv` workers.
- Get a report file: IAS HTML, Soundbase CSV or PDF, Wireless Workbench project, or CSV.

## Import a report

1. Open the Data Migration tab.
2. Select the importer for your report.
3. Choose the file.
4. Wait for the table.
5. Compare the channel count with your report.

The browser sends the file as one job. The worker sends one answer.

## Build and test (for developers)

1. Open a terminal in this folder.
2. Run `cargo build`.
3. Run `cargo test --locked`.

The test of the frame headers needs a full APK.audio checkout.

## Screen

The repository has no screen. The picture shows the table headers that the frame files declare. A script read these files.

![Frame table headers](../%F0%9F%93%B8Shots/frame-headers.png)

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The table stays empty | The worker does not run. | Start the worker for this importer. |
| A column is blank | The worker record has no field with that header name. | Run `cargo test`. Correct the header or the record. |
| The answer has `ok: false` | The file is not the format of the importer, or it is too large. | Read `error`. Select the correct importer. |
| A test cannot find a frame or a fixture | The checkout is not complete. | Run the tests in the monorepo. |

## Limits

- A job does not stay on the bus. A new page does not get an old answer.
- The data editor works on a JSON array only. No screen calls it.
- The marker CSV converter does not read quoted fields.

## Related tools

- [Download folder cleanup](../../Download%20folder%20cleanup/README.md)
- [Documentation Management](../../Documentation%20Management/README.md)
