# DebugLog

Version **1.1.0**. Serial macros, compiled out when the level or `DEBUG_LOG_ENABLED` is off.

Defaults: `DEBUG_LOG_ENABLED 1`, `DEBUG_LOG_LEVEL LOG_LEVEL_DEBUG`, `DEBUG_LOG_COLORS 1`.

`LOGE` / `LOGW` / `LOGI` / `LOGD` / `LOGV` print one line. `LOGE_F` … `LOGV_F` format into a 256-byte stack buffer. Tags are `[E]` `[W]` `[I]` `[D]` `[V]`.
