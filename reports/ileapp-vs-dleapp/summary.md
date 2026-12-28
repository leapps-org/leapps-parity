# LEAPP Parity Report

![Parity summary](parity.1798494552.svg)

## Scan metadata

- **Generated**: 2026-12-28T21:49:12.107663+00:00
- **Baseline**: `ileapp`
- **Comparison**: `dleapp`

- **ileapp**: `f2f646cb46c2` on `main` ([https://github.com/abrignoni/iLEAPP.git](https://github.com/abrignoni/iLEAPP.git))
- **dleapp**: `dd03a0907a65` on `main` ([https://github.com/abrignoni/DLEAPP.git](https://github.com/abrignoni/DLEAPP.git))

## Overall counts

| Metric | Count |
|---|---:|
| Files scanned (union) | 212 |
| Same | 63 |
| Changed (logic/file) | 13 |
| Missing from comparison | 15 |
| Extra in comparison | 92 |
| Expected repo-specific | 29 |
| Parse errors | 0 |
| Import dependency gaps | 14 |

## File-level summary

| Status | Count |
|---|---:|
| same | 63 |
| logic_changed | 13 |
| file_missing_from_comparison | 15 |
| file_extra_in_comparison | 92 |
| expected_repo_specific | 29 |

## Symbol-level summary

| Status | Count |
|---|---:|
| symbol_missing_from_comparison | 40 |
| symbol_extra_in_comparison | 34 |
| signature_changed | 2 |
| logic_changed | 35 |

## All compared files

212 file(s). See [details/file_list.md](details/file_list.md).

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
| `main_entry.py` | logic_changed | `ileapp.py` | `dleapp.py` | (15 symbol diffs)
| `scripts/unifiedlogs.py` | logic_changed | `scripts/unifiedlogs.py` | `scripts/unifiedlogs.py` | (6 symbol diffs)
| `main_gui.py` | logic_changed | `ileappGUI.py` | `dleappGUI.py` | (1 symbol diffs)
| `packaging/build.py` | logic_changed | `packaging/build.py` | `packaging/build.py` | (15 symbol diffs)
| `packaging/entrypoint.py` | logic_changed | `packaging/entrypoint.py` | `packaging/entrypoint.py` | (1 symbol diffs)
| `scripts/context.py` | logic_changed | `scripts/context.py` | `scripts/context.py` | (9 symbol diffs)
| `scripts/html_parts.py` | logic_changed | `scripts/html_parts.py` | `scripts/html_parts.py` |
| `scripts/ilapfuncs.py` | logic_changed | `scripts/ilapfuncs.py` | `scripts/ilapfuncs.py` | (36 symbol diffs)
| `scripts/lavafuncs.py` | logic_changed | `scripts/lavafuncs.py` | `scripts/lavafuncs.py` | (12 symbol diffs)
| `scripts/modules_to_exclude.py` | logic_changed | `scripts/modules_to_exclude.py` | `scripts/modules_to_exclude.py` |
| `scripts/report.py` | logic_changed | `scripts/report.py` | `scripts/report.py` | (2 symbol diffs)
| `scripts/search_files.py` | logic_changed | `scripts/search_files.py` | `scripts/search_files.py` | (13 symbol diffs)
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
- only in dleapp: `check_supplied_secret` — `def check_supplied_secret(text)`
- only in ileapp: `chosen_count` — `def chosen_count(plugins)`
- logic changed: `create_profile`
- only in dleapp: `log_supplied_secrets` — `def log_supplied_secrets()`
- logic changed: `main`
- only in dleapp: `profile_file_name` — `def profile_file_name(name)`
- only in dleapp: `read_profile` — `def read_profile(filename)`
- only in dleapp: `resolve_multi_value_secret` — `def resolve_multi_value_secret(value, label)`
- only in dleapp: `resolve_supplied_secret` — `def resolve_supplied_secret(value, label, read_limit=...)`
- only in dleapp: `set_app_secrets` — `def set_app_secrets(values)`
- logic changed: `validate_args`
- only in ileapp: `version_readers_first` — `def version_readers_first(plugins)`
- only in dleapp: `write_profile` — `def write_profile(filename, plugins)`
### `main_gui.py`
- module-level logic changed
- logic changed: `crunch`
### `packaging/build.py`
- module-level logic changed
- only in dleapp: `_require_folder_build` — `def _require_folder_build() -> ...`
- only in dleapp: `_require_tool` — `def _require_tool(name, hint) -> ...`
- only in dleapp: `_staged_files` — `def _staged_files(root) -> ...`
- only in dleapp: `build_deb` — `def build_deb() -> ...`
- logic changed: `build_exe`
- only in dleapp: `build_linux_packages` — `def build_linux_packages() -> ...`
- only in dleapp: `build_rpm` — `def build_rpm() -> ...`
- only in dleapp: `deb_arch` — `def deb_arch(machine=...) -> ...`
- only in dleapp: `debian_control` — `def debian_control(version, arch, installed_kib) -> ...`
- only in dleapp: `debian_md5sums` — `def debian_md5sums(root) -> ...`
- logic changed: `hidden_imports`
- only in dleapp: `linux_staging` — `def linux_staging(folder, root) -> ...`
- logic changed: `main`
- only in dleapp: `package_version` — `def package_version(version) -> ...`
- only in dleapp: `rpm_spec` — `def rpm_spec(version, arch) -> ...`
### `packaging/entrypoint.py`
- module-level logic changed
- logic changed: `main`
### `scripts/context.py`

</details>

## Missing files

15 file(s). See [details/missing_files.md](details/missing_files.md).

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
- `scripts/vendor/c2pareader.py` (baseline: `scripts/vendor/c2pareader.py`)
- `scripts/webkit_helpers.py` (baseline: `scripts/webkit_helpers.py`)
- `scripts/webkit_media_cache.py` (baseline: `scripts/webkit_media_cache.py`)
- `scripts/whatsapp_template.py` (baseline: `scripts/whatsapp_template.py`)

</details>

## Extra files

92 file(s). See [details/extra_files.md](details/extra_files.md).

<details>
<summary>Preview</summary>

- `leapp_functions/parsers/apple_atx.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/alternate_artifacts/appInventory.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/bits_qmgr.py` (comparison: `scripts/bits_qmgr.py`)
- `scripts/blackboxprotobuf/__init__.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/__init__.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/interface.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/types/__init__.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/types/fixed.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/types/length_delim.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/types/type_maps.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/blackboxprotobuf/lib/types/varint.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/bsm_audit.py` (comparison: `scripts/bsm_audit.py`)
- `scripts/cabinet.py` (comparison: `scripts/cabinet.py`)
- `scripts/ccl/__init__.py` (comparison: `scripts/ccl/__init__.py`)
- `scripts/ccl/ccl_bplist.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl/ccl_segb1.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl/ccl_segb2.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/ccl/indexeddb_to_json.py` (comparison: `scripts/ccl/indexeddb_to_json.py`)
- `scripts/ccl/wire_assets.py` (comparison: `scripts/ccl/wire_assets.py`)
- `scripts/ccl_segb/__init__.py` _(expected repo-specific)_ (comparison: `None`)

</details>

## Expected repo-specific files

29 file(s).

## Parse errors

0 file(s). See [details/parse_errors.md](details/parse_errors.md).

<details>
<summary>Preview</summary>

_None._

</details>

## Signature changes

2 symbol(s). See [details/signature_changes.md](details/signature_changes.md).
