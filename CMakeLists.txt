# SPDX-License-Identifier: MIT
target_sources_ifdef(CONFIG_DT_HAS_ZMK_INPUT_PROCESSOR_TOUCH_SWIPE_ENABLED
  app PRIVATE ${CMAKE_CURRENT_LIST_DIR}/src/input_processor_touch_swipe.c)
target_sources_ifdef(CONFIG_DT_HAS_ZMK_INPUT_PROCESSOR_TOUCH_INERTIA_ENABLED
  app PRIVATE ${CMAKE_CURRENT_LIST_DIR}/src/input_processor_touch_inertia.c)
