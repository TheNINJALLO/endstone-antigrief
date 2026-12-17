# Install AntiGrief 1.5.27

The supported native release set is BlockData API 0.6.12 on Linux x86-64, Endstone 0.11.18, BDS 1.26.71.1 (Minecraft 1.26.71), and CPython 3.14. Keep the qualified default `enable-script=true` setting.

The additional history index remains disabled by default (`build_legacy_history_index: false`). Existing databases and indexes are retained. An actually full server quota or temporary filesystem still needs free space for normal audit writes.

1. Stop Endstone and back up the AntiGrief data folder.
2. Replace the previous AntiGrief wheel with `endstone_antigrief-1.5.27-py3-none-any.whl`.
3. Install `endstone_blockdata_inspector-0.6.12-cp314-cp314-linux_x86_64.whl` from the deployment ZIP in [BlockData 0.6.12](https://github.com/TheNINJALLO/endstone-blockdata-api/releases/tag/v0.6.12) in `plugins/`. This wheel includes and registers its matching native provider automatically.
4. Remove older BlockData provider libraries and inspector wheels from `plugins/` while stopped. Keep data folders. Do not mix bridge and native versions or copy the optional standalone `.so` alongside the bundle wheel.
5. Restart and confirm AntiGrief reports its BlockData connection before testing container logging and rollback.

The portable `endstone_blockdata` SDK alone is insufficient. A Windows native bundle is not provided for this release; the Python AntiGrief wheel does not make an incompatible native provider work on Windows.

If connection fails, inspect the preceding BlockData native loader message. AntiGrief prefers the current inspector bridge, checks matching versions before native calls, clears stale connections, and retries when the service becomes available. `/aghelp` and the WebUI remain the entry points for normal use; retain your existing database and configuration.
