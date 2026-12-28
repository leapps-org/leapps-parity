# Signature changes

### `main_entry.py` — `crunch_artifacts`

| | Signature |
|:---|:---|
| Baseline | `@@def crunch_artifacts(plugins, extracttype, input_path, out_params, wrap_text, loader, casedata, time_offset, profile_filename, itunes_backup_password=..., decryption_keys=..., image_password=..., found_members=..., hash_files=...)` |
| Comparison | `@@def crunch_artifacts(plugins, extracttype, input_path, out_params, wrap_text, loader, casedata, profile_filename, image_password=..., found_members=..., hash_files=...)` |

### `scripts/ilapfuncs.py` — `kmlgen`

| | Signature |
|:---|:---|
| Baseline | `def kmlgen(report_folder, kmlactivity, data_list, data_headers, kml_columns=...)` |
| Comparison | `def kmlgen(report_folder, kmlactivity, data_list, data_headers)` |
