# Import dependency gaps

- `main_entry.py` imports `scripts.ios_keychain:report_supplied_keychain` → missing `scripts/ios_keychain.py`
- `scripts/biome_stream_records.py` imports `scripts.ccl_segb.ccl_segb:read_segb_file` → missing `scripts/ccl_segb/ccl_segb.py`
- `scripts/findmy_cache.py` imports `scripts.ios_keychain:active_keychain_path` → missing `scripts/ios_keychain.py`
- `scripts/findmy_cache.py` imports `scripts.ios_keychain:find_keychain_secrets` → missing `scripts/ios_keychain.py`
- `scripts/unifiedlogs.py` imports `scripts.log_filter:accelerate_query` → missing `scripts/log_filter.py`
