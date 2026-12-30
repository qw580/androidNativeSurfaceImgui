cmake_minimum_required(VERSION 3.18.1)

if(DEFINED ENV{ANDROID_NDK_HOME} AND NOT "$ENV{ANDROID_NDK_HOME}" STREQUAL "")
    set(ANDROID_NDK "$ENV{ANDROID_NDK_HOME}")
elseif(DEFINED ENV{ANDROID_NDK_ROOT} AND NOT "$ENV{ANDROID_NDK_ROOT}" STREQUAL "")
    set(ANDROID_NDK "$ENV{ANDROID_NDK_ROOT}")
elseif(DEFINED ENV{ANDROID_SDK_ROOT} AND EXISTS "$ENV{ANDROID_SDK_ROOT}/ndk")
    file(GLOB _NDK_DIRS LIST_DIRECTORIES true "$ENV{ANDROID_SDK_ROOT}/ndk/*")
    if(_NDK_DIRS)
        list(SORT _NDK_DIRS COMPARE NATURAL ORDER DESCENDING)
        list(GET _NDK_DIRS 0 ANDROID_NDK)
    endif()
endif()

if(NOT ANDROID_NDK OR NOT EXISTS "${ANDROID_NDK}/build/cmake/android.toolchain.cmake")
    message(FATAL_ERROR "Android NDK not found. Set ANDROID_NDK_HOME.")
endif()

set(CMAKE_TOOLCHAIN_FILE "${ANDROID_NDK}/build/cmake/android.toolchain.cmake" CACHE FILEPATH "Toolchain")
set(ANDROID_ABI "arm64-v8a" CACHE STRING "Target ABI")
set(ANDROID_PLATFORM "android-29" CACHE STRING "Target API Level")
set(ANDROID_STL c++_static)

project(androidNativeSurfaceImgui CXX)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(DEFINED ENV{ANDROID_SDK_ROOT} AND NOT "$ENV{ANDROID_SDK_ROOT}" STREQUAL "")
    set(ANDROID_SDK_ROOT "$ENV{ANDROID_SDK_ROOT}")
elseif(DEFINED ENV{ANDROID_HOME} AND NOT "$ENV{ANDROID_HOME}" STREQUAL "")
    set(ANDROID_SDK_ROOT "$ENV{ANDROID_HOME}")
else()
    message(FATAL_ERROR "Android SDK not found.")
endif()

find_library(ANDROID_LIB android)
find_library(VULKAN_LIB vulkan)
find_library(LOG_LIB log)
find_library(DL_LIB dl)

file(GLOB _PLATFORM_JARS LIST_DIRECTORIES false "${ANDROID_SDK_ROOT}/platforms/android-*/android.jar")
if(_PLATFORM_JARS)
    list(SORT _PLATFORM_JARS COMPARE NATURAL ORDER DESCENDING)
    list(GET _PLATFORM_JARS 0 ANDROID_JAR)
else()
    message(FATAL_ERROR "android.jar not found")
endif()

file(GLOB _D8_CANDIDATES LIST_DIRECTORIES false "${ANDROID_SDK_ROOT}/build-tools/*/d8")
if(_D8_CANDIDATES)
    list(SORT _D8_CANDIDATES COMPARE NATURAL ORDER DESCENDING)
    list(GET _D8_CANDIDATES 0 D8_EXECUTABLE)
else()
    message(FATAL_ERROR "d8 not found")
endif()

find_program(JAVAC_EXECUTABLE javac REQUIRED)
find_program(JAR_EXECUTABLE jar REQUIRED)

set(OUTPUT_DEX "${CMAKE_CURRENT_BINARY_DIR}/classes.dex")
set(DEX_CLASSES_DIR "${CMAKE_CURRENT_BINARY_DIR}/dex_classes")
set(DEX_CLASSES_JAR "${CMAKE_CURRENT_BINARY_DIR}/dex_classes.jar")

file(GLOB_RECURSE JAVA_SOURCES
    "${CMAKE_CURRENT_SOURCE_DIR}/src/window/java/*.java"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/demo/java/*.java"
)

add_custom_command(
    OUTPUT "${OUTPUT_DEX}"
    COMMAND ${CMAKE_COMMAND} -E rm -rf "${DEX_CLASSES_DIR}" "${DEX_CLASSES_JAR}"
    COMMAND ${CMAKE_COMMAND} -E make_directory "${DEX_CLASSES_DIR}"
    COMMAND "${JAVAC_EXECUTABLE}" --release 8 -cp "${ANDROID_JAR}" -d "${DEX_CLASSES_DIR}" ${JAVA_SOURCES}
    COMMAND "${JAR_EXECUTABLE}" cf "${DEX_CLASSES_JAR}" -C "${DEX_CLASSES_DIR}" .
    COMMAND "${D8_EXECUTABLE}" --lib "${ANDROID_JAR}" --output "${CMAKE_CURRENT_BINARY_DIR}" "${DEX_CLASSES_JAR}"
    DEPENDS ${JAVA_SOURCES} "${ANDROID_JAR}"
    VERBATIM
)

add_custom_target(generate_classes_dex ALL DEPENDS "${OUTPUT_DEX}")

set(IMGUI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src/demo/imgui" CACHE PATH "")

set(SRC_IMGUI_BACKEND
    src/imgui_backend/imgui_impl_android_native.cpp
    src/imgui_backend/input/evdev_input.cpp
)

set(SRC_WINDOW
    src/window/native_surface.cpp
    src/window/surface_jni.cpp
)

set(SRC_WSI
    src/wsi/vulkan_wsi.cpp
)

set(SRC_IMGUI_CORE
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/imgui_demo.cpp
    ${IMGUI_DIR}/backends/imgui_impl_vulkan.cpp
)

set(SRC_DEMO
    src/demo/run.cpp
)

add_library(androidNativeSurfaceImgui SHARED
    ${SRC_IMGUI_BACKEND}
    ${SRC_WINDOW}
    ${SRC_WSI}
    ${SRC_IMGUI_CORE}
    ${SRC_DEMO}
)

add_dependencies(androidNativeSurfaceImgui generate_classes_dex)

target_include_directories(androidNativeSurfaceImgui PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${IMGUI_DIR}
    ${IMGUI_DIR}/backends
)

target_link_libraries(androidNativeSurfaceImgui PRIVATE
    ${ANDROID_LIB}
    ${VULKAN_LIB}
    ${LOG_LIB}
    ${DL_LIB}
)

target_compile_options(androidNativeSurfaceImgui PRIVATE
    -pthread
    -Wall
    -Wextra
    -Wno-unused-parameter
)

target_link_options(androidNativeSurfaceImgui PRIVATE
    -pthread
    -Wl,-z,max-page-size=16384
    -Wl,-z,common-page-size=16384
)
