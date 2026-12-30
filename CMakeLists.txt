cmake_minimum_required(VERSION 3.18.1)

# ---------------------------------------------------------------------------
# 工具链：从环境变量读取 NDK / SDK 路径，不再硬编码本机路径
# 优先级：ANDROID_NDK_HOME > ANDROID_NDK_ROOT > $ANDROID_SDK_ROOT/ndk/<最新版本>
# ---------------------------------------------------------------------------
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
    message(FATAL_ERROR
        "Android NDK not found. Set ANDROID_NDK_HOME (or ANDROID_NDK_ROOT) to an NDK r27 directory.")
endif()
message(STATUS "Android NDK: ${ANDROID_NDK}")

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

# ---------------------------------------------------------------------------
# Android SDK 路径：ANDROID_SDK_ROOT > ANDROID_HOME
# ---------------------------------------------------------------------------
if(DEFINED ENV{ANDROID_SDK_ROOT} AND NOT "$ENV{ANDROID_SDK_ROOT}" STREQUAL "")
    set(ANDROID_SDK_ROOT "$ENV{ANDROID_SDK_ROOT}")
elseif(DEFINED ENV{ANDROID_HOME} AND NOT "$ENV{ANDROID_HOME}" STREQUAL "")
    set(ANDROID_SDK_ROOT "$ENV{ANDROID_HOME}")
else()
    message(FATAL_ERROR "Android SDK not found. Set ANDROID_SDK_ROOT or ANDROID_HOME.")
endif()
message(STATUS "Android SDK: ${ANDROID_SDK_ROOT}")

find_library(ANDROID_LIB android)
find_library(VULKAN_LIB vulkan)
find_library(LOG_LIB log)
find_library(DL_LIB dl)

# ---------------------------------------------------------------------------
# android.jar：从 platforms/android-* 中取版本号最高的一个
# ---------------------------------------------------------------------------
file(GLOB _PLATFORM_JARS LIST_DIRECTORIES false "${ANDROID_SDK_ROOT}/platforms/android-*/android.jar")
if(_PLATFORM_JARS)
    list(SORT _PLATFORM_JARS COMPARE NATURAL ORDER DESCENDING)
    list(GET _PLATFORM_JARS 0 ANDROID_JAR)
    message(STATUS "android.jar: ${ANDROID_JAR}")
else()
    message(FATAL_ERROR "android.jar not found under ${ANDROID_SDK_ROOT}/platforms")
endif()

# ---------------------------------------------------------------------------
# d8：按平台查找（Windows 下优先 .bat/.cmd，Linux/macOS 只用无后缀的 d8）
# ---------------------------------------------------------------------------
if(CMAKE_HOST_WIN32)
    file(GLOB _D8_CANDIDATES LIST_DIRECTORIES false
        "${ANDROID_SDK_ROOT}/build-tools/*/d8.bat"
        "${ANDROID_SDK_ROOT}/build-tools/*/d8.cmd"
        "${ANDROID_SDK_ROOT}/build-tools/*/d8"
    )
else()
    file(GLOB _D8_CANDIDATES LIST_DIRECTORIES false
        "${ANDROID_SDK_ROOT}/build-tools/*/d8"
    )
endif()

if(_D8_CANDIDATES)
    list(SORT _D8_CANDIDATES COMPARE NATURAL ORDER DESCENDING)
    list(GET _D8_CANDIDATES 0 D8_EXECUTABLE)
    message(STATUS "d8: ${D8_EXECUTABLE}")
else()
    message(FATAL_ERROR "d8 not found under ${ANDROID_SDK_ROOT}/build-tools")
endif()

find_program(JAVAC_EXECUTABLE javac REQUIRED)
find_program(JAR_EXECUTABLE jar REQUIRED)#jdk

set(JAVA_RELEASE "8" CACHE STRING "javac --release level for dex classes")

set(OUTPUT_DEX "${CMAKE_CURRENT_BINARY_DIR}/classes.dex")
set(DEX_CLASSES_DIR "${CMAKE_CURRENT_BINARY_DIR}/dex_classes")
set(DEX_CLASSES_JAR "${CMAKE_CURRENT_BINARY_DIR}/dex_classes.jar")

file(GLOB_RECURSE JAVA_SOURCES
    "${CMAKE_CURRENT_SOURCE_DIR}/src/window/java/*.java"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/demo/java/*.java"
)#源码

if(CMAKE_HOST_WIN32 AND (D8_EXECUTABLE MATCHES "\\.bat$" OR D8_EXECUTABLE MATCHES "\\.cmd$"))
    set(D8_COMMAND cmd.exe /c "${D8_EXECUTABLE}")
else()
    set(D8_COMMAND "${D8_EXECUTABLE}")
endif()

add_custom_command(
    OUTPUT "${OUTPUT_DEX}"
    COMMAND ${CMAKE_COMMAND} -E rm -rf "${DEX_CLASSES_DIR}" "${DEX_CLASSES_JAR}"
    COMMAND ${CMAKE_COMMAND} -E make_directory "${DEX_CLASSES_DIR}"
    COMMAND "${JAVAC_EXECUTABLE}" --release "${JAVA_RELEASE}" -cp "${ANDROID_JAR}" -d "${DEX_CLASSES_DIR}" ${JAVA_SOURCES}
    COMMAND "${JAR_EXECUTABLE}" cf "${DEX_CLASSES_JAR}" -C "${DEX_CLASSES_DIR}" .
    COMMAND ${D8_COMMAND} --lib "${ANDROID_JAR}" --output "${CMAKE_CURRENT_BINARY_DIR}" "${DEX_CLASSES_JAR}"
    DEPENDS ${JAVA_SOURCES
