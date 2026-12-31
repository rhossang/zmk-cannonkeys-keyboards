# SPDX-License-Identifier: MIT
#
# Limit how many BLE connection events the Bakeneko60 Go skips when idle.
#
# macOS always gives BLE keyboards a peripheral latency of 22 and rejects
# requests to lower it (CONFIG_BT_PERIPHERAL_PREF_LATENCY has no effect).
# Latency is only an upper bound, so the keyboard may listen more often on its
# own, but Zephyr has no option for that. Compile a copy of ull_conn.c with the
# limit added, in place of the original. The Zephyr checkout is not modified.

if(CONFIG_BOARD_BAKENEKO60_GO AND CONFIG_BT_LL_SW_SPLIT)
  set(max_skipped_events 4)

  set(controller subsys__bluetooth__controller)
  set(ll_sw_dir ${ZEPHYR_BASE}/subsys/bluetooth/controller/ll_sw)
  set(original ${ll_sw_dir}/ull_conn.c)
  set(patched ${CMAKE_CURRENT_BINARY_DIR}/ull_conn_max_skip.c)

  set(old_line "lll->latency_event = lll->latency;")
  set(new_line "lll->latency_event = MIN(lll->latency, ${max_skipped_events}U);")

  # Fail the build, rather than silently skip the patch, if Zephyr changes.
  file(READ ${original} source)
  string(FIND "${source}" "${old_line}" first)
  string(FIND "${source}" "${old_line}" last REVERSE)
  if(first EQUAL -1 OR NOT first EQUAL last)
    message(FATAL_ERROR "BLE latency patch: expected exactly one '${old_line}' in ${original}")
  endif()
  string(REPLACE "${old_line}" "${new_line}" source "${source}")
  file(WRITE ${patched} "${source}")

  if(NOT TARGET ${controller})
    message(FATAL_ERROR "BLE latency patch: target ${controller} not found")
  endif()
  get_target_property(sources ${controller} SOURCES)
  set(kept_sources ${sources})
  list(FILTER kept_sources EXCLUDE REGEX "(^|/)ll_sw/ull_conn\\.c$")
  list(LENGTH sources count_before)
  list(LENGTH kept_sources count_after)
  math(EXPR removed "${count_before} - ${count_after}")
  if(NOT removed EQUAL 1)
    message(FATAL_ERROR "BLE latency patch: ull_conn.c not found in ${controller}")
  endif()
  set_target_properties(${controller} PROPERTIES SOURCES "${kept_sources};${patched}")
  target_include_directories(${controller} PRIVATE ${ll_sw_dir})

  # Shown as an annotation on the GitHub Actions run.
  message("::notice title=BLE latency patch::Applied, at most ${max_skipped_events} skipped connection events")
endif()
