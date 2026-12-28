# Changed logic files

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
- only in ileapp: `Context.get_apple_os_version` — `@@def get_apple_os_version(build, device_family=...)`
- only in ileapp: `Context.get_installed_os_version` — `@@def get_installed_os_version()`
- only in ileapp: `Context.get_keychain_path` — `@@def get_keychain_path()`
- only in ileapp: `Context.get_metadata` — `@@def get_metadata(collection)`
- only in ileapp: `Context.lookup_metadata` — `@@def lookup_metadata(collection, key, group=...)`
- only in ileapp: `Context.set_installed_os_version` — `@@def set_installed_os_version(os_version)`
- only in ileapp: `Context.set_keychain_path` — `@@def set_keychain_path(keychain_path)`

### `scripts/html_parts.py`

- module-level logic changed

### `scripts/ilapfuncs.py`

- module-level logic changed
- only in vleapp: `_count_generator` — `def _count_generator(reader)`
- only in ileapp: `_deserialize_nska` — `def _deserialize_nska(data)`
- only in vleapp: `_get_line_count` — `def _get_line_count(file)`
- only in ileapp: `_is_appledouble` — `def _is_appledouble(path)`
- only in ileapp: `_is_unrepresentable_cocoa_year_one` — `def _is_unrepresentable_cocoa_year_one(seconds, helper)`
- only in ileapp: `_read_binary_plist_tolerantly` — `def _read_binary_plist_tolerantly(file_path)`
- logic changed: `artifact_processor`
- logic changed: `device_info`
- only in vleapp: `gather_hashes_in_file` — `def gather_hashes_in_file(file_found, regex)`
- logic changed: `generate_hexdump`
- logic changed: `generate_thumbnail`
- logic changed: `get_birthdate`
- logic changed: `get_plist_content`
- logic changed: `get_plist_file_content`
- logic changed: `get_resolution_for_model_id`
- only in ileapp: `get_sysdiagnose_files` — `def get_sysdiagnose_files(files_found, target, text_mode=..., encoding=...)`
- only in vleapp: `html2csv` — `def html2csv(reportfolderbase)`
- only in ileapp: `iOS` — `class iOS`
- only in ileapp: `iOS.get_version` — `@@def get_version()`
- only in ileapp: `iOS.set_version` — `@@def set_version(os_version)`
- only in vleapp: `ipgen` — `def ipgen(report_folder, data_list_ipaddress)`
- only in ileapp: `is_sysdiagnose_archive` — `def is_sysdiagnose_archive(path)`
- only in vleapp: `logdevinfo` — `def logdevinfo(message=...)`
- logic changed: `tsv`
- only in vleapp: `usergen` — `def usergen(report_folder, data_list_usernames)`
- logic changed: `webkit_timestampsconv`

### `scripts/lavafuncs.py`

- module-level logic changed
- logic changed: `lava_add_module`
- logic changed: `lava_create_sqlite_table`
- logic changed: `lava_finalize_output`
- logic changed: `lava_get_full_media_info`
- logic changed: `lava_get_media_item`
- logic changed: `lava_get_media_references`
- logic changed: `lava_insert_sqlite_artifact_link_pattern_to_file`
- logic changed: `lava_insert_sqlite_artifact_search_pattern`
- logic changed: `lava_insert_sqlite_file_path`
- logic changed: `lava_insert_sqlite_media_item`
- logic changed: `lava_insert_sqlite_media_references`
- logic changed: `lava_process_artifact`

### `scripts/modules_to_exclude.py`

- module-level logic changed

### `scripts/report.py`

- module-level logic changed
- logic changed: `create_index_html`
- logic changed: `generate_report`

### `scripts/search_files.py`

- module-level logic changed
- only in ileapp: `FileSeekerItunes` — `class FileSeekerItunes`
- only in ileapp: `FileSeekerItunes.__init__` — `def __init__(self, directory, data_folder, backup_type, decryption_keys)`
- only in ileapp: `FileSeekerItunes._matching_keys` — `def _matching_keys(self, filepattern)`
- only in ileapp: `FileSeekerItunes.build_files_list_from_manifest_db` — `def build_files_list_from_manifest_db(self, manifest_path)`
- only in ileapp: `FileSeekerItunes.build_files_list_from_manifest_mbdb` — `def build_files_list_from_manifest_mbdb(self, manifest_path)`
- only in ileapp: `FileSeekerItunes.get_root_path_from_domain` — `def get_root_path_from_domain(self, domain)`
- only in ileapp: `FileSeekerItunes.search` — `def search(self, filepattern, return_on_first_hit=..., force=...)`
- only in vleapp: `FileSeekerIva` — `class FileSeekerIva`
- only in vleapp: `FileSeekerIva.__init__` — `def __init__(self, iva_path, data_folder)`
- only in vleapp: `FileSeekerIva.cleanup` — `def cleanup(self)`
- only in vleapp: `FileSeekerIva.losses` — `@@def losses(self)`
- only in vleapp: `FileSeekerIva.search` — `def search(self, filepattern, return_on_first_hit=..., force=...)`
- only in ileapp: `_backup_file_plaintext` — `def _backup_file_plaintext(decrypted_contents, manifest_size, relative_path)`
- only in ileapp: `_manifest_times` — `def _manifest_times(metadata)`
- only in ileapp: `_without_cbc_padding` — `def _without_cbc_padding(decrypted_contents)`
- only in ileapp: `check_itunes_backup_status` — `def check_itunes_backup_status(directory, backup_type)`
- only in ileapp: `get_itunes_backup_encryption` — `def get_itunes_backup_encryption(directory)`
- only in ileapp: `get_itunes_backup_type` — `def get_itunes_backup_type(directory)`

### `scripts/version_info.py`

- module-level logic changed
- only in ileapp: `check_runtime_dependencies` — `def check_runtime_dependencies()`
