cmake_minimum_required(VERSION 3.15)
project(Tunnel)

include("${CMAKE_CURRENT_SOURCE_DIR}/../FenixEngine/cmake/FenixGame.cmake")

set(FE_EXCLUDE_JOLT ON CACHE BOOL "Disable JOLT" FORCE)
# Do NOT set FE_EXCLUDE_KISSFFT here: the Engine (and the audio visualiser)
# are shared across the meta build, and a cached FORCE value poisons every
# sibling project on the next reconfigure.

fenix_find_engine()
fenix_collect_imgui_sources(IMGUI_SOURCE_FILES SDL3 SDLGPU3 SDLRENDERER3 OPENGL3
  IMGUI_DIR "${FENIX_ENGINE_DIR}/external/imgui")

fenix_add_game_target(Tunnel
  WIN32_EXE
  SOURCES main.cpp
  IMGUI_SOURCES ${IMGUI_SOURCE_FILES}
)

fenix_configure_game_target(Tunnel
  PCH
  PIPEWIRE_X11
)

if(EMSCRIPTEN)
  set(CMAKE_EXECUTABLE_SUFFIX ".html")
  target_compile_options(Tunnel PRIVATE -g -fdebug-compilation-dir="${CMAKE_SOURCE_DIR}")
  target_link_options(Tunnel PRIVATE -g -gsource-map)
  set_target_properties(Tunnel PROPERTIES
    SUFFIX ".html"
    LINK_FLAGS "-s USE_WEBGL2=1 -s FULL_ES3=1 -sGL_ENABLE_GET_PROC_ADDRESS=1 -s ALLOW_MEMORY_GROWTH=1 -s INITIAL_MEMORY=64MB -s NO_EXIT_RUNTIME=1 -s EXIT_RUNTIME=0 -s MAX_WEBGL_VERSION=2 -s MIN_WEBGL_VERSION=2 -sFORCE_FILESYSTEM=1 -sEXPORTED_RUNTIME_METHODS=FS,ccall,cwrap -sEXPORTED_FUNCTIONS=_main,_emscripten_file_dialog_callback,_malloc,_free --preload-file ${CMAKE_CURRENT_SOURCE_DIR}/resources@resources"
  )
endif()
