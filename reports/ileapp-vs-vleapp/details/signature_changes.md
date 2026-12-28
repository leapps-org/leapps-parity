# Signature changes

### `main_entry.py` — `crunch_artifacts`

| | Signature |
|:---|:---|
| Baseline | `@@def crunch_artifacts(plugins, extracttype, input_path, out_params, wrap_text, loader, casedata, time_offset, profile_filename, itunes_backup_password=..., decryption_keys=..., image_password=..., found_members=..., hash_files=...)` |
| Comparison | `@@def crunch_artifacts(plugins, extracttype, input_path, out_params, wrap_text, loader, casedata, profile_filename, image_password=..., found_members=..., hash_files=...)` |

### `scripts/artifact_report.py` — `ArtifactHtmlReport.write_artifact_data_table`

| | Signature |
|:---|:---|
| Baseline | `def write_artifact_data_table(self, data_headers, data_list, source_path, write_total=..., write_location=..., html_escape=..., cols_repeated_at_bottom=..., table_responsive=..., table_style=..., table_id=..., html_no_escape=..., row_count=..., row_limit=..., full_data_locations=..., html_multiline=...)` |
| Comparison | `def write_artifact_data_table(self, data_headers, data_list, source_path, write_total=..., write_location=..., html_escape=..., cols_repeated_at_bottom=..., table_responsive=..., table_style=..., table_id=..., html_no_escape=..., row_count=..., row_limit=..., full_data_locations=...)` |

### `scripts/ilapfuncs.py` — `kmlgen`

| | Signature |
|:---|:---|
| Baseline | `def kmlgen(report_folder, kmlactivity, data_list, data_headers, kml_columns=...)` |
| Comparison | `def kmlgen(report_folder, kmlactivity, data_list, data_headers)` |

### `scripts/report.py` — `generate_key_val_table_without_headings`

| | Signature |
|:---|:---|
| Baseline | `def generate_key_val_table_without_headings(title, data_list, agency_logo_mimetype, agency_logo_b64)` |
| Comparison | `def generate_key_val_table_without_headings(title, data_list, html_escape=..., width=...)` |
