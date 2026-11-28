cmake_minimum_required(VERSION 3.16)
# The wrappers take their bundle version from PROJECT_VERSION and the plug-in
# reports src/version.hpp, so read the header here and keep one source of
# truth.  A hard-coded project version left the AU/VST3 announcing the previous
# release after a bump, which is also what makes a host keep its cached copy.
file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/src/version.hpp" _suite_version_line
     REGEX "(kVersion[ \t]*=[ \t]*\"|_VERSION[ \t]+\")")
string(REGEX MATCH "([0-9]+)\\.([0-9]+)\\.([0-9]+)" _suite_version
       "${_suite_version_line}")
if(NOT _suite_version)
  message(FATAL_ERROR "could not read the version from src/version.hpp")
endif()
project(bass_suite VERSION ${CMAKE_MATCH_1}.${CMAKE_MATCH_2}.${CMAKE_MATCH_3} LANGUAGES CXX)


set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()
include(GNUInstallDirs)

enable_testing()

set(CLAP_DIR "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}/clap"
    CACHE PATH "Directory where CLAP bundles are installed")
set(LV2_DIR "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}/lv2"
    CACHE PATH "Directory where the LV2 bundle is installed")

find_package(PkgConfig REQUIRED)
find_package(Threads REQUIRED)
pkg_check_modules(LV2 REQUIRED IMPORTED_TARGET lv2)
pkg_check_modules(CAIRO REQUIRED IMPORTED_TARGET cairo)
pkg_check_modules(FREETYPE REQUIRED IMPORTED_TARGET freetype2)
option(SUITE_NO_X11 "Skip X11 editor targets (portable subset)" OFF)
if(APPLE OR SUITE_NO_X11)
  set(SUITE_X11 OFF)
else()
  pkg_check_modules(X11 REQUIRED IMPORTED_TARGET x11)
  set(SUITE_X11 ON)
endif()
pkg_check_modules(SAMPLERATE REQUIRED IMPORTED_TARGET samplerate)

file(GLOB BASS_NAM_SOURCES
  "${CMAKE_SOURCE_DIR}/third_party/nam/NAM/*.cpp"
  "${CMAKE_SOURCE_DIR}/third_party/nam/NAM/wavenet/*.cpp")
add_library(nam_core OBJECT ${BASS_NAM_SOURCES})
target_include_directories(nam_core PUBLIC
  "${CMAKE_SOURCE_DIR}/third_party/nam/NAM"
  "${CMAKE_SOURCE_DIR}/third_party/nam/Dependencies/nlohmann"
  "${CMAKE_SOURCE_DIR}/third_party/nam/Dependencies/eigen")
target_compile_features(nam_core PUBLIC cxx_std_20)
target_compile_definitions(nam_core PUBLIC NAM_SAMPLE_FLOAT)
set_target_properties(nam_core PROPERTIES POSITION_INDEPENDENT_CODE ON)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  # Two suites can be loaded into the same host.  NAM has process-global
  # registries; leaving its symbols visible lets one plug-in's copy interpose
  # on the other's, so the second dlopen sees "already registered" and aborts.
  target_compile_options(nam_core PRIVATE
    -fvisibility=hidden -fvisibility-inlines-hidden)
endif()

set(BASS_UI_SOURCES src/ui/panel.cpp)
set(BASS_DSP_SOURCES
  src/dsp/guitarix_tables.cpp
  src/dsp/power_amp.cpp
  src/dsp/ts9.cpp)
set(BASS_GUITARIX_INCLUDES
  "${CMAKE_SOURCE_DIR}/third_party/guitarix/DSP"
  "${CMAKE_SOURCE_DIR}/third_party/guitarix/DSP/tube_tables"
  "${CMAKE_SOURCE_DIR}/third_party/guitarix/plugins")

# ---------------------------------------------------------------------------
# CLAP plugin: four bass amps, one X11/Cairo editor.
# ---------------------------------------------------------------------------
set(BASS_RESOURCE_FILES
  "${CMAKE_SOURCE_DIR}/assets/fonts/Jost-ExtraBold.ttf"
  "${CMAKE_SOURCE_DIR}/assets/fonts/OFL.txt")
file(GLOB BASS_IR_FILES "${CMAKE_SOURCE_DIR}/assets/irs/*/*.wav")

if(APPLE)
enable_language(OBJCXX)
add_library(bass_suite MODULE
  src/clap/bass_suite_clap.cpp
  ${BASS_DSP_SOURCES}
  ${BASS_UI_SOURCES}
  src/ui/cocoa_view.mm)
target_include_directories(bass_suite PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  "${CMAKE_SOURCE_DIR}/third_party/clap/include"
  ${BASS_GUITARIX_INCLUDES}
  ${CAIRO_INCLUDE_DIRS})
target_compile_definitions(bass_suite PRIVATE SUITE_MACOS_COCOA=1)
target_compile_options(bass_suite PRIVATE -fobjc-arc)
target_link_libraries(bass_suite PRIVATE
  PkgConfig::CAIRO PkgConfig::FREETYPE PkgConfig::SAMPLERATE nam_core
  "-framework Cocoa" "-framework CoreGraphics" "-framework QuartzCore"
  Threads::Threads ${CMAKE_DL_LIBS})
target_compile_features(bass_suite PRIVATE cxx_std_20)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(bass_suite PRIVATE -Wall -Wextra -fvisibility=hidden)
endif()
set_target_properties(bass_suite PROPERTIES
  PREFIX ""
  OUTPUT_NAME "BassSuite"
  SUFFIX ".dylib"
  LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/macos")

set(BASS_CLAP_BUNDLE "${CMAKE_BINARY_DIR}/clap/BassSuite.clap")
find_program(DYLIBBUNDLER dylibbundler)
add_custom_target(bass_suite_bundle ALL
  COMMAND ${CMAKE_COMMAND} -E remove_directory "${BASS_CLAP_BUNDLE}"
  COMMAND ${CMAKE_COMMAND} -E make_directory
          "${BASS_CLAP_BUNDLE}/Contents/MacOS"
  COMMAND ${CMAKE_COMMAND} -E copy
          "$<TARGET_FILE:bass_suite>"
          "${BASS_CLAP_BUNDLE}/Contents/MacOS/BassSuite"
  COMMAND ${CMAKE_COMMAND} -E copy
          "${CMAKE_SOURCE_DIR}/packaging/macos/Info.plist"
          "${BASS_CLAP_BUNDLE}/Contents/Info.plist"
  COMMAND ${CMAKE_COMMAND} -E make_directory
          "${BASS_CLAP_BUNDLE}/Contents/Resources/BassSuite.resources"
  COMMAND ${CMAKE_COMMAND} -E copy_if_different ${BASS_RESOURCE_FILES}
          "${BASS_CLAP_BUNDLE}/Contents/Resources/BassSuite.resources/"
  COMMAND ${CMAKE_COMMAND} -E copy_directory
          "${CMAKE_SOURCE_DIR}/assets/irs"
          "${BASS_CLAP_BUNDLE}/Contents/Resources/BassSuite.resources/irs"
  DEPENDS bass_suite ${BASS_RESOURCE_FILES} ${BASS_IR_FILES})
if(DYLIBBUNDLER)
  add_custom_command(TARGET bass_suite_bundle POST_BUILD
    COMMAND "${DYLIBBUNDLER}" -od -b
            -x "${BASS_CLAP_BUNDLE}/Contents/MacOS/BassSuite"
            -d "${BASS_CLAP_BUNDLE}/Contents/Frameworks"
            -p "@loader_path/../Frameworks")
endif()
# ---------------------------------------------------------------------------
# VST3 and AUv2 projections of the same CLAP (clap-wrapper)
#
# Both wrappers load the .clap we just built from their own Contents/PlugIns,
# so the bundles stay self-contained: no copy of the plug-in has to be
# installed for the wrapper to work.
# ---------------------------------------------------------------------------
set(CLAP_WRAPPER_DOWNLOAD_DEPENDENCIES ON)
add_subdirectory(third_party/clap-wrapper EXCLUDE_FROM_ALL)

set(BASS_VST3_BUNDLE "${CMAKE_BINARY_DIR}/vst3/BassSuite.vst3")
set(BASS_AUV2_BUNDLE "${CMAKE_BINARY_DIR}/au/BassSuite.component")

add_library(bass_suite_vst3 MODULE)
add_dependencies(bass_suite_vst3 bass_suite_bundle)
target_add_vst3_wrapper(TARGET bass_suite_vst3
  OUTPUT_NAME "BassSuite"
  BUNDLE_IDENTIFIER "com.tylorismusic.basssuite"
  BUNDLE_VERSION "${PROJECT_VERSION}"
  ASSET_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/vst3"
  MACOS_EMBEDDED_CLAP_LOCATION "${BASS_CLAP_BUNDLE}")

add_library(bass_suite_auv2 MODULE)
add_dependencies(bass_suite_auv2 bass_suite_bundle)
target_add_auv2_wrapper(TARGET bass_suite_auv2
  OUTPUT_NAME "BassSuite"
  BUNDLE_IDENTIFIER "com.tylorismusic.basssuite"
  BUNDLE_VERSION "${PROJECT_VERSION}"
  MANUFACTURER_NAME "tylorismusic"
  MANUFACTURER_CODE "Tylr"
  SUBTYPE_CODE "BsSu"
  INSTRUMENT_TYPE "aufx"
  MACOS_EMBEDDED_CLAP_LOCATION "${BASS_CLAP_BUNDLE}")
# The AUv2 build helper loads the CLAP bundle to read its metadata, and
# clap-wrapper only orders it after the CLAP library -- not after our bundle
# target, whose POST_BUILD runs dylibbundler over the same bundle.  Without
# this the helper can dlopen a bundle that is being rewritten (SIGSEGV).
add_dependencies(bass_suite_auv2-build-helper bass_suite_bundle)
set_target_properties(bass_suite_auv2 PROPERTIES
  LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/au")

# The wrapper generates Contents/Info.plist with its AudioComponents entry at
# build time and copies it PRE_BUILD, but CMake writes its own default bundle
# plist when the wrapper links -- and only then.  A build where the CLAP
# changed but the wrapper did not relink kept whatever plist happened to be
# there, which is how a component ends up registered nowhere.  An always-run
# target installs the generated plist after every build; the signing targets
# depend on it, so the signature covers it.
add_custom_target(bass_suite_auv2_plist ALL
  COMMAND ${CMAKE_COMMAND} -E copy
          "${CMAKE_BINARY_DIR}/bass_suite_auv2-build-helper-output/auv2_Info.plist"
          "$<TARGET_BUNDLE_DIR:bass_suite_auv2>/Contents/Info.plist"
  COMMENT "Installing the generated AUv2 Info.plist"
  DEPENDS bass_suite_auv2)

# Embedding the CLAP happens PRE_BUILD, which invalidates any signature the
# wrapper had, so re-sign the finished bundles.
find_program(CODESIGN codesign)
if(CODESIGN)
  add_custom_target(bass_suite_vst3_sign ALL
    COMMAND "${CODESIGN}" --force --deep --sign - "${BASS_VST3_BUNDLE}"
    COMMENT "Ad-hoc signing ${BASS_VST3_BUNDLE}"
    DEPENDS bass_suite_vst3
    VERBATIM)
  add_custom_target(bass_suite_auv2_sign ALL
    COMMAND "${CODESIGN}" --force --deep --sign - "${BASS_AUV2_BUNDLE}"
    COMMENT "Ad-hoc signing ${BASS_AUV2_BUNDLE}"
    DEPENDS bass_suite_auv2
    VERBATIM)
  add_dependencies(bass_suite_auv2_sign bass_suite_auv2_plist)

# clap-wrapper embeds the CLAP and reads its metadata in PRE_BUILD steps, and
# add_dependencies only *orders* the build -- it does not re-link the wrapper
# when the CLAP changes.  A build that changed only the CLAP therefore kept the
# previously embedded copy: the .clap was new but the AU/VST3 still loaded the
# old plug-in (and reported the old version).  Touching a source that both
# wrappers compile forces a re-link, which re-runs the embed and the metadata
# helper.  The cost is one small compile and link per build.
file(WRITE "${CMAKE_BINARY_DIR}/wrapper_stamp.cpp" "// wrapper build stamp\n")
add_custom_target(bass_suite_wrapper_stamp ALL
  COMMAND ${CMAKE_COMMAND} -E touch "${CMAKE_BINARY_DIR}/wrapper_stamp.cpp"
  COMMENT "Stamping the wrapper rebuild")
foreach(_wrapper bass_suite_vst3 bass_suite_auv2)
  target_sources(${_wrapper} PRIVATE "${CMAKE_BINARY_DIR}/wrapper_stamp.cpp")
  add_dependencies(${_wrapper} bass_suite_wrapper_stamp)
endforeach()
endif()

install(DIRECTORY "${BASS_CLAP_BUNDLE}" DESTINATION "${CLAP_DIR}")
elseif(SUITE_X11)
add_library(bass_suite MODULE
  src/clap/bass_suite_clap.cpp
  ${BASS_DSP_SOURCES}
  ${BASS_UI_SOURCES})
target_include_directories(bass_suite PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  "${CMAKE_SOURCE_DIR}/third_party/clap/include"
  ${BASS_GUITARIX_INCLUDES})
target_link_libraries(bass_suite PRIVATE
  PkgConfig::CAIRO PkgConfig::FREETYPE PkgConfig::X11
  PkgConfig::SAMPLERATE nam_core
  Threads::Threads ${CMAKE_DL_LIBS})
target_compile_features(bass_suite PRIVATE cxx_std_20)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(bass_suite PRIVATE -Wall -Wextra -fvisibility=hidden)
endif()
set_target_properties(bass_suite PROPERTIES
  PREFIX ""
  OUTPUT_NAME "BassSuite"
  SUFFIX ".clap"
  LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/clap")

add_custom_target(bass_suite_bundle ALL
  COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_BINARY_DIR}/clap/BassSuite.resources"
  COMMAND ${CMAKE_COMMAND} -E copy_if_different ${BASS_RESOURCE_FILES}
          "${CMAKE_BINARY_DIR}/clap/BassSuite.resources/"
  COMMAND ${CMAKE_COMMAND} -E copy_directory
          "${CMAKE_SOURCE_DIR}/assets/irs"
          "${CMAKE_BINARY_DIR}/clap/BassSuite.resources/irs"
  DEPENDS bass_suite ${BASS_RESOURCE_FILES} ${BASS_IR_FILES})

install(TARGETS bass_suite LIBRARY DESTINATION "${CLAP_DIR}")
install(FILES ${BASS_RESOURCE_FILES}
        DESTINATION "${CLAP_DIR}/BassSuite.resources")
install(DIRECTORY "${CMAKE_SOURCE_DIR}/assets/irs"
        DESTINATION "${CLAP_DIR}/BassSuite.resources")
endif()  # APPLE / SUITE_X11

# ---------------------------------------------------------------------------
# LV2 plugin and X11 UI
# ---------------------------------------------------------------------------
add_library(bass_suite_lv2 MODULE
  src/bass_suite_lv2.cpp
  ${BASS_DSP_SOURCES})
target_include_directories(bass_suite_lv2 PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  ${BASS_GUITARIX_INCLUDES})
target_link_libraries(bass_suite_lv2 PRIVATE PkgConfig::LV2 PkgConfig::SAMPLERATE nam_core Threads::Threads)
target_compile_features(bass_suite_lv2 PRIVATE cxx_std_20)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(bass_suite_lv2 PRIVATE -Wall -Wextra -fvisibility=hidden)
endif()
set_target_properties(bass_suite_lv2 PROPERTIES
  PREFIX ""
  OUTPUT_NAME "bass_suite"
  SUFFIX ".so"
  LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lv2/bass-suite.lv2")

if(SUITE_X11)
add_library(bass_suite_ui MODULE
  src/ui/lv2_ui.cpp
  ${BASS_UI_SOURCES})
target_include_directories(bass_suite_ui PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  "${CMAKE_SOURCE_DIR}/third_party/clap/include")
target_link_libraries(bass_suite_ui PRIVATE
  PkgConfig::LV2 PkgConfig::CAIRO PkgConfig::FREETYPE PkgConfig::X11
  Threads::Threads ${CMAKE_DL_LIBS})
target_compile_features(bass_suite_ui PRIVATE cxx_std_20)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(bass_suite_ui PRIVATE -Wall -Wextra -fvisibility=hidden)
endif()
set_target_properties(bass_suite_ui PROPERTIES
  PREFIX ""
  OUTPUT_NAME "bass_suite_ui"
  SUFFIX ".so"
  LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lv2/bass-suite.lv2")
endif()  # SUITE_X11

# Metadata is generated from params.hpp/presets.hpp.
add_executable(bass_ttl_gen tools/gen_ttl.cpp)
target_include_directories(bass_ttl_gen PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_compile_features(bass_ttl_gen PRIVATE cxx_std_20)

add_custom_target(bass_lv2_ttl ALL
  COMMAND $<TARGET_FILE:bass_ttl_gen> --root "${CMAKE_SOURCE_DIR}"
  DEPENDS bass_ttl_gen)
set(BASS_LV2_BUNDLE_DEPS bass_suite_lv2 bass_lv2_ttl ${BASS_IR_FILES})
if(SUITE_X11)
  list(APPEND BASS_LV2_BUNDLE_DEPS bass_suite_ui)
endif()

add_custom_target(bass_lv2_bundle ALL
  COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_BINARY_DIR}/lv2/bass-suite.lv2"
  COMMAND ${CMAKE_COMMAND} -E copy_if_different
          "${CMAKE_SOURCE_DIR}/lv2/bass_suite.ttl"
          "${CMAKE_SOURCE_DIR}/lv2/manifest.ttl"
          "${CMAKE_SOURCE_DIR}/lv2/presets.ttl"
          "${CMAKE_BINARY_DIR}/lv2/bass-suite.lv2/"
  COMMAND ${CMAKE_COMMAND} -E copy_directory
          "${CMAKE_SOURCE_DIR}/assets/irs"
          "${CMAKE_BINARY_DIR}/lv2/bass-suite.lv2/irs"
  DEPENDS ${BASS_LV2_BUNDLE_DEPS})

install(TARGETS bass_suite_lv2
        LIBRARY DESTINATION "${LV2_DIR}/bass-suite.lv2")
if(SUITE_X11)
  install(TARGETS bass_suite_ui
          LIBRARY DESTINATION "${LV2_DIR}/bass-suite.lv2")
endif()
install(FILES
          "${CMAKE_SOURCE_DIR}/lv2/bass_suite.ttl"
          "${CMAKE_SOURCE_DIR}/lv2/manifest.ttl"
          "${CMAKE_SOURCE_DIR}/lv2/presets.ttl"
        DESTINATION "${LV2_DIR}/bass-suite.lv2")
install(DIRECTORY "${CMAKE_SOURCE_DIR}/assets/irs"
        DESTINATION "${LV2_DIR}/bass-suite.lv2")

# ---------------------------------------------------------------------------
# Tests and tools
# ---------------------------------------------------------------------------
add_executable(bass_dsp_test test/test_dsp.cpp ${BASS_DSP_SOURCES})
target_include_directories(bass_dsp_test PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  ${BASS_GUITARIX_INCLUDES})
target_link_libraries(bass_dsp_test PRIVATE PkgConfig::SAMPLERATE nam_core Threads::Threads)
target_compile_definitions(bass_dsp_test PRIVATE
  BASS_TEST_ASSETS="${CMAKE_SOURCE_DIR}/assets/irs")
target_compile_features(bass_dsp_test PRIVATE cxx_std_20)
add_test(NAME bass_dsp COMMAND bass_dsp_test)

add_executable(bass_user_ir_test test/test_user_ir.cpp ${BASS_DSP_SOURCES})
target_include_directories(bass_user_ir_test PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  ${BASS_GUITARIX_INCLUDES})
target_link_libraries(bass_user_ir_test PRIVATE PkgConfig::SAMPLERATE nam_core Threads::Threads)
target_compile_features(bass_user_ir_test PRIVATE cxx_std_20)
add_test(NAME bass_user_ir COMMAND bass_user_ir_test)

add_executable(bass_nam_test test/test_nam.cpp ${BASS_DSP_SOURCES})
target_include_directories(bass_nam_test PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  ${BASS_GUITARIX_INCLUDES})
target_link_libraries(bass_nam_test PRIVATE PkgConfig::SAMPLERATE nam_core Threads::Threads)
target_compile_definitions(bass_nam_test PRIVATE
  NAM_TEST_MODEL="${CMAKE_SOURCE_DIR}/test/fixtures/wavenet.nam")
target_compile_features(bass_nam_test PRIVATE cxx_std_20)
add_test(NAME bass_nam COMMAND bass_nam_test)

add_executable(bass_panel_test test/test_panel.cpp ${BASS_UI_SOURCES})
target_include_directories(bass_panel_test PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(bass_panel_test PRIVATE PkgConfig::CAIRO PkgConfig::FREETYPE)
target_compile_features(bass_panel_test PRIVATE cxx_std_20)
add_test(NAME bass_panel COMMAND bass_panel_test)

add_executable(bass_layout_test test/test_layout.cpp ${BASS_UI_SOURCES})
target_include_directories(bass_layout_test PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(bass_layout_test PRIVATE PkgConfig::CAIRO PkgConfig::FREETYPE)
target_compile_features(bass_layout_test PRIVATE cxx_std_20)
add_test(NAME bass_layout COMMAND bass_layout_test)

add_executable(bass_geometry_test test/test_geometry.cpp)
target_include_directories(bass_geometry_test PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(bass_geometry_test PRIVATE PkgConfig::CAIRO)
target_compile_features(bass_geometry_test PRIVATE cxx_std_20)
add_test(NAME bass_geometry COMMAND bass_geometry_test)

add_executable(bass_ui_preview test/ui_preview.cpp ${BASS_UI_SOURCES})
target_include_directories(bass_ui_preview PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(bass_ui_preview PRIVATE PkgConfig::CAIRO PkgConfig::FREETYPE)
target_compile_features(bass_ui_preview PRIVATE cxx_std_20)

add_test(NAME bass_ttl
  COMMAND bass_ttl_gen --check --root "${CMAKE_SOURCE_DIR}")

pkg_check_modules(LILV IMPORTED_TARGET lilv-0)
if(LILV_FOUND)
  add_executable(bass_lv2_host_test test/lv2_host_test.cpp)
  target_include_directories(bass_lv2_host_test PRIVATE "${CMAKE_SOURCE_DIR}/src")
  target_link_libraries(bass_lv2_host_test PRIVATE PkgConfig::LILV PkgConfig::LV2)
  target_compile_features(bass_lv2_host_test PRIVATE cxx_std_20)
  add_dependencies(bass_lv2_host_test bass_lv2_bundle)
  add_test(NAME bass_lv2_host
    COMMAND bass_lv2_host_test "${CMAKE_BINARY_DIR}/lv2/bass-suite.lv2")
endif()

if(SUITE_X11)
add_executable(bass_clap_host_test test/clap_host_test.cpp)
target_include_directories(bass_clap_host_test PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  "${CMAKE_SOURCE_DIR}/third_party/clap/include")
target_link_libraries(bass_clap_host_test PRIVATE ${CMAKE_DL_LIBS})
target_compile_features(bass_clap_host_test PRIVATE cxx_std_20)
add_dependencies(bass_clap_host_test bass_suite_bundle)
add_test(NAME bass_clap_host
  COMMAND bass_clap_host_test "${CMAKE_BINARY_DIR}/clap/BassSuite.clap")

add_executable(bass_clap_user_ir_test test/clap_user_ir_test.cpp)
target_include_directories(bass_clap_user_ir_test PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  "${CMAKE_SOURCE_DIR}/third_party/clap/include")
target_link_libraries(bass_clap_user_ir_test PRIVATE ${CMAKE_DL_LIBS})
target_compile_features(bass_clap_user_ir_test PRIVATE cxx_std_20)
add_test(NAME bass_clap_user_ir
  COMMAND bass_clap_user_ir_test "$<TARGET_FILE:bass_suite>")

add_executable(bass_clap_nam_test test/clap_nam_test.cpp)
target_include_directories(bass_clap_nam_test PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  "${CMAKE_SOURCE_DIR}/third_party/clap/include")
target_link_libraries(bass_clap_nam_test PRIVATE ${CMAKE_DL_LIBS})
target_compile_definitions(bass_clap_nam_test PRIVATE
  NAM_TEST_MODEL="${CMAKE_SOURCE_DIR}/test/fixtures/wavenet.nam")
target_compile_features(bass_clap_nam_test PRIVATE cxx_std_20)
add_test(NAME bass_clap_nam
  COMMAND bass_clap_nam_test "$<TARGET_FILE:bass_suite>")
endif()  # SUITE_X11

add_executable(bass_tone_probe tools/bass_tone_probe.cpp)
target_include_directories(bass_tone_probe PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(bass_tone_probe PRIVATE PkgConfig::SAMPLERATE nam_core Threads::Threads)
target_compile_features(bass_tone_probe PRIVATE cxx_std_20)

add_executable(bass_probe tools/bass_probe.cpp ${BASS_DSP_SOURCES})
target_include_directories(bass_probe PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  ${BASS_GUITARIX_INCLUDES})
target_link_libraries(bass_probe PRIVATE PkgConfig::SAMPLERATE nam_core Threads::Threads)
target_compile_features(bass_probe PRIVATE cxx_std_20)
