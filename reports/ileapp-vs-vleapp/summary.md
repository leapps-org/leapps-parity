# LEAPP Parity Report

![Parity summary](parity.1798494498.svg)

## Scan metadata

- **Generated**: 2026-12-28T21:48:18.453622+00:00
- **Baseline**: `ileapp`
- **Comparison**: `vleapp`

- **ileapp**: `f2f646cb46c2` on `main` ([https://github.com/abrignoni/iLEAPP.git](https://github.com/abrignoni/iLEAPP.git))
- **vleapp**: `9464aefd5546` on `main` ([https://github.com/abrignoni/VLEAPP.git](https://github.com/abrignoni/VLEAPP.git))

## Overall counts

| Metric | Count |
|---|---:|
| Files scanned (union) | 123 |
| Same | 60 |
| Changed (logic/file) | 13 |
| Missing from comparison | 16 |
| Extra in comparison | 6 |
| Expected repo-specific | 28 |
| Parse errors | 0 |
| Import dependency gaps | 14 |

## File-level summary

| Status | Count |
|---|---:|
| same | 60 |
| logic_changed | 13 |
| file_missing_from_comparison | 16 |
| file_extra_in_comparison | 6 |
| expected_repo_specific | 28 |

## Symbol-level summary

| Status | Count |
|---|---:|
| symbol_missing_from_comparison | 37 |
| symbol_extra_in_comparison | 24 |
| signature_changed | 4 |
| logic_changed | 33 |

## All compared files

123 file(s). See [details/file_list.md](details/file_list.md).

## Import dependency gaps

Baseline files that import modules missing from the comparison repo (for example `ilapfuncs.py` → `context.py`).

14 gap(s). See [details/import_dependency_gaps.md](details/import_dependency_gaps.md).

| Baseline file | Import | Missing in comparison |
|---|---|---|
| `main_entry.py` | `scripts.ios_keychain:report_supplied_keychain` | `scripts/ios_keychain.py` |
| `scripts/biome_stream_records.py` | `scripts.ccl_segb.ccl_segb:read_segb_file` | `scripts/ccl_segb/ccl_segb.py` |
| `scripts/blackboxprotobuf/__init__.py` | `scripts.blackboxprotobuf.lib.interface:*` | `scripts/blackboxprotobuf/lib/interface.py` |
| `scripts/blackboxprotobuf/lib/interface.py` | `scripts.blackboxprotobuf.lib.types.length_delim` | `scripts/blackboxprotobuf/lib/types/length_delim.py` |
| `scripts/blackboxprotobuf/lib/interface.py` | `scripts.blackboxprotobuf.lib.types.type_maps` | `scripts/blackboxprotobuf/lib/types/type_maps.py` |
| `scripts/blackboxprotobuf/lib/types/length_delim.py` | `scripts.blackboxprotobuf.lib.types` | `scripts/blackboxprotobuf/lib/types/__init__.py` |
| `scripts/blackboxprotobuf/lib/types/length_delim.py` | `scripts.blackboxprotobuf.lib.types:varint` | `scripts/blackboxprotobuf/lib/types/__init__.py` |
| `scripts/blackboxprotobuf/lib/types/type_maps.py` | `scripts.blackboxprotobuf.lib.types:fixed` | `scripts/blackboxprotobuf/lib/types/__init__.py` |
| `scripts/blackboxprotobuf/lib/types/type_maps.py` | `scripts.blackboxprotobuf.lib.types:length_delim` | `scripts/blackboxprotobuf/lib/types/__init__.py` |
| `scripts/blackboxprotobuf/lib/types/type_maps.py` | `scripts.blackboxprotobuf.lib.types:varint` | `scripts/blackboxprotobuf/lib/types/__init__.py` |
| `scripts/findmy_cache.py` | `scripts.ios_keychain:active_keychain_path` | `scripts/ios_keychain.py` |
| `scripts/findmy_cache.py` | `scripts.ios_keychain:find_keychain_secrets` | `scripts/ios_keychain.py` |
| `scripts/unifiedlogs.py` | `scripts.log_filter:accelerate_query` | `scripts/log_filter.py` |
| `scripts/whatsapp_template.py` | `scripts.blackboxprotobuf.lib.types.varint:decode_varint` | `scripts/blackboxprotobuf/lib/types/varint.py` |

## Top mismatches

| Logical path | Status | Baseline file | Comparison file |
|---|---|---|---|
| `main_entry.py` | logic_changed | `ileapp.py` | `vleapp.py` | (6 symbol diffs)
| `main_gui.py` | logic_changed | `ileappGUI.py` | `vleappGUI.py` | (1 symbol diffs)
| `packaging/build.py` | logic_changed | `packaging/build.py` | `packaging/build.py` | (20 symbol diffs)
| `packaging/entrypoint.py` | logic_changed | `packaging/entrypoint.py` | `packaging/entrypoint.py` | (1 symbol diffs)
| `scripts/artifact_report.py` | logic_changed | `scripts/artifact_report.py` | `scripts/artifact_report.py` | (2 symbol diffs)
| `scripts/context.py` | logic_changed | `scripts/context.py` | `scripts/context.py` | (7 symbol diffs)
| `scripts/html_parts.py` | logic_changed | `scripts/html_parts.py` | `scripts/html_parts.py` |
| `scripts/ilapfuncs.py` | logic_changed | `scripts/ilapfuncs.py` | `scripts/ilapfuncs.py` | (27 symbol diffs)
| `scripts/lavafuncs.py` | logic_changed | `scripts/lavafuncs.py` | `scripts/lavafuncs.py` | (12 symbol diffs)
| `scripts/modules_to_exclude.py` | logic_changed | `scripts/modules_to_exclude.py` | `scripts/modules_to_exclude.py` |
| `scripts/report.py` | logic_changed | `scripts/report.py` | `scripts/report.py` | (3 symbol diffs)
| `scripts/search_files.py` | logic_changed | `scripts/search_files.py` | `scripts/search_files.py` | (18 symbol diffs)
| `scripts/version_info.py` | logic_changed | `scripts/version_info.py` | `scripts/version_info.py` | (1 symbol diffs)
| `scripts/biome_stream_records.py` | file_missing_from_comparison | `scripts/biome_stream_records.py` | `—` |
| `scripts/findmy_cache.py` | file_missing_from_comparison | `scripts/findmy_cache.py` | `—` |
| `scripts/whatsapp_template.py` | file_missing_from_comparison | `scripts/whatsapp_template.py` | `—` |
| `scripts/bluetooth_le_wal.py` | file_missing_from_comparison | `scripts/bluetooth_le_wal.py` | `—` |
| `scripts/chromium_sync_data.py` | file_missing_from_comparison | `scripts/chromium_sync_data.py` | `—` |
| `scripts/hive_parser.py` | file_missing_from_comparison | `scripts/hive_parser.py` | `—` |
| `scripts/life360_common.py` | file_missing_from_comparison | `scripts/life360_common.py` | `—` |

## Changed logic files

13 file(s). See [details/changed_logic.md](details/changed_logic.md).

<details>
<summary>Preview</summary>

### `main_entry.py`
- module-level logic changed
- only in ileapp: `add_crash_report_version` — `def add_crash_report_version(plugins, fallback)`
- only in ileapp: `chosen_count` — `def chosen_count(plugins)`
- logic changed: `main`
- logic changed: `validate_args`
- only in ileapp: `version_readers_first` — `def version_readers_first(plugins)`
### `main_gui.py`
- module-level logic changed
- logic changed: `crunch`
### `packaging/build.py`
- module-level logic changed
- only in vleapp: `_require_folder_build` — `def _require_folder_build() -> ...`
- only in vleapp: `_require_tool` — `def _require_tool(name, hint) -> ...`
- only in vleapp: `_staged_files` — `def _staged_files(root) -> ...`
- only in ileapp: `_unifiedlog_binary` — `def _unifiedlog_binary() -> ...`
- only in vleapp: `build_deb` — `def build_deb() -> ...`
- logic changed: `build_exe`
- only in vleapp: `build_linux_packages` — `def build_linux_packages() -> ...`
- only in vleapp: `build_rpm` — `def build_rpm() -> ...`
- only in ileapp: `bundle_binaries` — `def bundle_binaries() -> ...`
- logic changed: `bundle_datas`
- only in ileapp: `bundled_bin_dir` — `def bundled_bin_dir() -> ...`
- only in vleapp: `deb_arch` — `def deb_arch(machine=...) -> ...`
- only in vleapp: `debian_control` — `def debian_control(version, arch, installed_kib) -> ...`
- only in vleapp: `debian_md5sums` — `def debian_md5sums(root) -> ...`
- logic changed: `hidden_imports`
- only in vleapp: `linux_staging` — `def linux_staging(folder, root) -> ...`
- logic changed: `main`
- only in vleapp: `package_version` — `def package_version(version) -> ...`
- only in vleapp: `rpm_spec` — `def rpm_spec(version, arch) -> ...`
- logic changed: `smoke`
### `packaging/entrypoint.py`
- module-level logic changed
- logic changed: `main`
### `scripts/artifact_report.py`
- module-level logic changed
- only in ileapp: `cell_html` — `def cell_html(value, header, html_no_escape, html_multiline)`
### `scripts/context.py`
- module-level logic changed

</details>

## Missing files

16 file(s). See [details/missing_files.md](details/missing_files.md).

<details>
<summary>Preview</summary>

- `scripts/biome_stream_records.py` (baseline: `scripts/biome_stream_records.py`)
- `scripts/bluetooth_le_wal.py` (baseline: `scripts/bluetooth_le_wal.py`)
- `scripts/chromium_sync_data.py` (baseline: `scripts/chromium_sync_data.py`)
- `scripts/findmy_cache.py` (baseline: `scripts/findmy_cache.py`)
- `scripts/hive_parser.py` (baseline: `scripts/hive_parser.py`)
- `scripts/life360_common.py` (baseline: `scripts/life360_common.py`)
- `scripts/life360_recovery.py` (baseline: `scripts/life360_recovery.py`)
- `scripts/log_filter.py` (baseline: `scripts/log_filter.py`)
- `scripts/mmkv_parser.py` (baseline: `scripts/mmkv_parser.py`)
- `scripts/photos_library.py` (baseline: `scripts/photos_library.py`)
- `scripts/sms_deep.py` (baseline: `scripts/sms_deep.py`)
- `scripts/snss_parser.py` (baseline: `scripts/snss_parser.py`)
- `scripts/vendor/c2pareader.py` (baseline: `scripts/vendor/c2pareader.py`)
- `scripts/webkit_helpers.py` (baseline: `scripts/webkit_helpers.py`)
- `scripts/webkit_media_cache.py` (baseline: `scripts/webkit_media_cache.py`)
- `scripts/whatsapp_template.py` (baseline: `scripts/whatsapp_template.py`)

</details>

## Extra files

6 file(s). See [details/extra_files.md](details/extra_files.md).

<details>
<summary>Preview</summary>

- `leapp_functions/parsers/apple_atx.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/alternate_artifacts/appInventory.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/__init__.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/__init__.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/interface.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/types/__init__.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/types/fixed.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/types/length_delim.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/types/type_maps.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/types/varint.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl/ccl_bplist.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl/ccl_segb1.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl/ccl_segb2.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl_segb/__init__.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl_segb/ccl_segb.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl_segb/ccl_segb1.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl_segb/ccl_segb2.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl_segb/ccl_segb_common.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/chat_rendering.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ios_keychain.py` _(expected repo-specific)_ (comparison: `None`)

</details>

## Expected repo-specific files

28 file(s).

## Parse errors

0 file(s). See [details/parse_errors.md](details/parse_errors.md).

<details>
<summary>Preview</summary>

_None._

</details>

## Signature changes

4 symbol(s). See [details/signature_changes.md](details/signature_changes.md).
