# LEAPP Parity Report

![Parity summary](parity.1798494390.svg)

## Scan metadata

- **Generated**: 2026-12-28T21:46:30.251130+00:00
- **Baseline**: `ileapp`
- **Comparison**: `aleapp`

- **ileapp**: `f2f646cb46c2` on `main` ([https://github.com/abrignoni/iLEAPP.git](https://github.com/abrignoni/iLEAPP.git))
- **aleapp**: `006a7d2405cb` on `main` ([https://github.com/abrignoni/aLEAPP.git](https://github.com/abrignoni/aLEAPP.git))

## Overall counts

| Metric | Count |
|---|---:|
| Files scanned (union) | 173 |
| Same | 73 |
| Changed (logic/file) | 16 |
| Missing from comparison | 11 |
| Extra in comparison | 56 |
| Expected repo-specific | 17 |
| Parse errors | 0 |
| Import dependency gaps | 5 |

## File-level summary

| Status | Count |
|---|---:|
| same | 73 |
| logic_changed | 16 |
| file_missing_from_comparison | 11 |
| file_extra_in_comparison | 56 |
| expected_repo_specific | 17 |

## Symbol-level summary

| Status | Count |
|---|---:|
| symbol_missing_from_comparison | 64 |
| symbol_extra_in_comparison | 42 |
| signature_changed | 5 |
| logic_changed | 26 |

## All compared files

173 file(s). See [details/file_list.md](details/file_list.md).

## Import dependency gaps

Baseline files that import modules missing from the comparison repo (for example `ilapfuncs.py` → `context.py`).

5 gap(s). See [details/import_dependency_gaps.md](details/import_dependency_gaps.md).

| Baseline file | Import | Missing in comparison |
|---|---|---|
| `main_entry.py` | `scripts.ios_keychain:report_supplied_keychain` | `scripts/ios_keychain.py` |
| `scripts/biome_stream_records.py` | `scripts.ccl_segb.ccl_segb:read_segb_file` | `scripts/ccl_segb/ccl_segb.py` |
| `scripts/findmy_cache.py` | `scripts.ios_keychain:active_keychain_path` | `scripts/ios_keychain.py` |
| `scripts/findmy_cache.py` | `scripts.ios_keychain:find_keychain_secrets` | `scripts/ios_keychain.py` |
| `scripts/unifiedlogs.py` | `scripts.log_filter:accelerate_query` | `scripts/log_filter.py` |

## Top mismatches

| Logical path | Status | Baseline file | Comparison file |
|---|---|---|---|
| `main_entry.py` | logic_changed | `ileapp.py` | `aleapp.py` | (6 symbol diffs)
| `main_gui.py` | logic_changed | `ileappGUI.py` | `aleappGUI.py` | (1 symbol diffs)
| `packaging/build.py` | logic_changed | `packaging/build.py` | `packaging/build.py` | (22 symbol diffs)
| `packaging/entrypoint.py` | logic_changed | `packaging/entrypoint.py` | `packaging/entrypoint.py` | (1 symbol diffs)
| `scripts/alternate_artifacts/appInventory.py` | logic_changed | `scripts/alternate_artifacts/appInventory.py` | `scripts/alternate_artifacts/appInventory.py` | (17 symbol diffs)
| `scripts/artifact_report.py` | logic_changed | `scripts/artifact_report.py` | `scripts/artifact_report.py` | (12 symbol diffs)
| `scripts/chromium_sync_data.py` | logic_changed | `scripts/chromium_sync_data.py` | `scripts/chromium_sync_data.py` |
| `scripts/context.py` | logic_changed | `scripts/context.py` | `scripts/context.py` | (7 symbol diffs)
| `scripts/html_parts.py` | logic_changed | `scripts/html_parts.py` | `scripts/html_parts.py` |
| `scripts/ilapfuncs.py` | logic_changed | `scripts/ilapfuncs.py` | `scripts/ilapfuncs.py` | (48 symbol diffs)
| `scripts/modules_to_exclude.py` | logic_changed | `scripts/modules_to_exclude.py` | `scripts/modules_to_exclude.py` |
| `scripts/raw_image.py` | logic_changed | `scripts/raw_image.py` | `scripts/raw_image.py` | (2 symbol diffs)
| `scripts/report.py` | logic_changed | `scripts/report.py` | `scripts/report.py` | (3 symbol diffs)
| `scripts/search_files.py` | logic_changed | `scripts/search_files.py` | `scripts/search_files.py` | (16 symbol diffs)
| `scripts/snss_parser.py` | logic_changed | `scripts/snss_parser.py` | `scripts/snss_parser.py` | (2 symbol diffs)
| `scripts/version_info.py` | logic_changed | `scripts/version_info.py` | `scripts/version_info.py` |
| `scripts/biome_stream_records.py` | file_missing_from_comparison | `scripts/biome_stream_records.py` | `—` |
| `scripts/findmy_cache.py` | file_missing_from_comparison | `scripts/findmy_cache.py` | `—` |
| `scripts/bluetooth_le_wal.py` | file_missing_from_comparison | `scripts/bluetooth_le_wal.py` | `—` |
| `scripts/life360_common.py` | file_missing_from_comparison | `scripts/life360_common.py` | `—` |

## Changed logic files

16 file(s). See [details/changed_logic.md](details/changed_logic.md).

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
- only in aleapp: `_installed_msl_plugins` — `def _installed_msl_plugins() -> ...`
- only in aleapp: `_require_folder_build` — `def _require_folder_build() -> ...`
- only in aleapp: `_require_tool` — `def _require_tool(name, hint) -> ...`
- only in aleapp: `_staged_files` — `def _staged_files(root) -> ...`
- only in ileapp: `_unifiedlog_binary` — `def _unifiedlog_binary() -> ...`
- only in aleapp: `build_deb` — `def build_deb() -> ...`
- logic changed: `build_exe`
- only in aleapp: `build_linux_packages` — `def build_linux_packages() -> ...`
- only in aleapp: `build_rpm` — `def build_rpm() -> ...`
- only in ileapp: `bundle_binaries` — `def bundle_binaries() -> ...`
- logic changed: `bundle_datas`
- only in ileapp: `bundled_bin_dir` — `def bundled_bin_dir() -> ...`
- only in aleapp: `bundled_root` — `def bundled_root() -> ...`
- only in aleapp: `deb_arch` — `def deb_arch(machine=...) -> ...`
- only in aleapp: `debian_control` — `def debian_control(version, arch, installed_kib) -> ...`
- only in aleapp: `debian_md5sums` — `def debian_md5sums(root) -> ...`
- only in aleapp: `install_commands` — `def install_commands(python) -> ...`
- only in aleapp: `linux_staging` — `def linux_staging(folder, root) -> ...`
- logic changed: `main`
- only in aleapp: `package_version` — `def package_version(version) -> ...`
- only in aleapp: `rpm_spec` — `def rpm_spec(version, arch) -> ...`
- logic changed: `smoke`
### `packaging/entrypoint.py`
- module-level logic changed
- logic changed: `main`
### `scripts/alternate_artifacts/appInventory.py`
- module-level logic changed
- only in ileapp: `_build_guid_map` — `def _build_guid_map(seeker)`

</details>

## Missing files

11 file(s). See [details/missing_files.md](details/missing_files.md).

<details>
<summary>Preview</summary>

- `scripts/biome_stream_records.py` (baseline: `scripts/biome_stream_records.py`)
- `scripts/bluetooth_le_wal.py` (baseline: `scripts/bluetooth_le_wal.py`)
- `scripts/findmy_cache.py` (baseline: `scripts/findmy_cache.py`)
- `scripts/life360_common.py` (baseline: `scripts/life360_common.py`)
- `scripts/life360_recovery.py` (baseline: `scripts/life360_recovery.py`)
- `scripts/log_filter.py` (baseline: `scripts/log_filter.py`)
- `scripts/photos_library.py` (baseline: `scripts/photos_library.py`)
- `scripts/sms_deep.py` (baseline: `scripts/sms_deep.py`)
- `scripts/webkit_helpers.py` (baseline: `scripts/webkit_helpers.py`)
- `scripts/webkit_media_cache.py` (baseline: `scripts/webkit_media_cache.py`)
- `scripts/whatsapp_template.py` (baseline: `scripts/whatsapp_template.py`)

</details>

## Extra files

56 file(s). See [details/extra_files.md](details/extra_files.md).

<details>
<summary>Preview</summary>

- `leapp_functions/parsers/apple_atx.py` _(expected repo-specific)_ (comparison: `None`)
- `scripts/android_boot_reason.py` (comparison: `scripts/android_boot_reason.py`)
- `scripts/android_memory/__init__.py` (comparison: `scripts/android_memory/__init__.py`)
- `scripts/android_memory/app_search_index.py` (comparison: `scripts/android_memory/app_search_index.py`)
- `scripts/android_memory/artifact_parsers.py` (comparison: `scripts/android_memory/artifact_parsers.py`)
- `scripts/android_memory/boot_records.py` (comparison: `scripts/android_memory/boot_records.py`)
- `scripts/android_memory/browser_memory.py` (comparison: `scripts/android_memory/browser_memory.py`)
- `scripts/android_memory/clipboard.py` (comparison: `scripts/android_memory/clipboard.py`)
- `scripts/android_memory/dentry_names.py` (comparison: `scripts/android_memory/dentry_names.py`)
- `scripts/android_memory/fcm_messages.py` (comparison: `scripts/android_memory/fcm_messages.py`)
- `scripts/android_memory/inode_cache.py` (comparison: `scripts/android_memory/inode_cache.py`)
- `scripts/android_memory/instagram_pending.py` (comparison: `scripts/android_memory/instagram_pending.py`)
- `scripts/android_memory/installed_apps.py` (comparison: `scripts/android_memory/installed_apps.py`)
- `scripts/android_memory/java_serial.py` (comparison: `scripts/android_memory/java_serial.py`)
- `scripts/android_memory/kernel_log.py` (comparison: `scripts/android_memory/kernel_log.py`)
- `scripts/android_memory/kernel_mm.py` (comparison: `scripts/android_memory/kernel_mm.py`)
- `scripts/android_memory/kernel_procs.py` (comparison: `scripts/android_memory/kernel_procs.py`)
- `scripts/android_memory/leveldb.py` (comparison: `scripts/android_memory/leveldb.py`)
- `scripts/android_memory/logd_records.py` (comparison: `scripts/android_memory/logd_records.py`)
- `scripts/android_memory/media_carve.py` (comparison: `scripts/android_memory/media_carve.py`)

</details>

## Expected repo-specific files

17 file(s).

## Parse errors

0 file(s). See [details/parse_errors.md](details/parse_errors.md).

<details>
<summary>Preview</summary>

_None._

</details>

## Signature changes

5 symbol(s). See [details/signature_changes.md](details/signature_changes.md).
