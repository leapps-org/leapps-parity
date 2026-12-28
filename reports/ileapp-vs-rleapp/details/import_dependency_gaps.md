# Import dependency gaps

- `main_entry.py` imports `scripts.ios_keychain:report_supplied_keychain` → missing `scripts/ios_keychain.py`
- `scripts/biome_stream_records.py` imports `scripts.ccl_segb.ccl_segb:read_segb_file` → missing `scripts/ccl_segb/ccl_segb.py`
- `scripts/blackboxprotobuf/__init__.py` imports `scripts.blackboxprotobuf.lib.interface:*` → missing `scripts/blackboxprotobuf/lib/interface.py`
- `scripts/blackboxprotobuf/lib/interface.py` imports `scripts.blackboxprotobuf.lib.types.length_delim` → missing `scripts/blackboxprotobuf/lib/types/length_delim.py`
- `scripts/blackboxprotobuf/lib/interface.py` imports `scripts.blackboxprotobuf.lib.types.type_maps` → missing `scripts/blackboxprotobuf/lib/types/type_maps.py`
- `scripts/blackboxprotobuf/lib/types/length_delim.py` imports `scripts.blackboxprotobuf.lib.types` → missing `scripts/blackboxprotobuf/lib/types/__init__.py`
- `scripts/blackboxprotobuf/lib/types/length_delim.py` imports `scripts.blackboxprotobuf.lib.types:varint` → missing `scripts/blackboxprotobuf/lib/types/__init__.py`
- `scripts/blackboxprotobuf/lib/types/type_maps.py` imports `scripts.blackboxprotobuf.lib.types:fixed` → missing `scripts/blackboxprotobuf/lib/types/__init__.py`
- `scripts/blackboxprotobuf/lib/types/type_maps.py` imports `scripts.blackboxprotobuf.lib.types:length_delim` → missing `scripts/blackboxprotobuf/lib/types/__init__.py`
- `scripts/blackboxprotobuf/lib/types/type_maps.py` imports `scripts.blackboxprotobuf.lib.types:varint` → missing `scripts/blackboxprotobuf/lib/types/__init__.py`
- `scripts/chromium_sync_data.py` imports `scripts.vendor.ccl:ccl_leveldb` → missing `scripts/vendor/ccl/__init__.py`
- `scripts/findmy_cache.py` imports `scripts.ios_keychain:active_keychain_path` → missing `scripts/ios_keychain.py`
- `scripts/findmy_cache.py` imports `scripts.ios_keychain:find_keychain_secrets` → missing `scripts/ios_keychain.py`
- `scripts/unifiedlogs.py` imports `scripts.log_filter:accelerate_query` → missing `scripts/log_filter.py`
- `scripts/whatsapp_template.py` imports `scripts.blackboxprotobuf.lib.types.varint:decode_varint` → missing `scripts/blackboxprotobuf/lib/types/varint.py`
