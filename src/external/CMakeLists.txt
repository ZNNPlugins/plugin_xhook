cmake_minimum_required(VERSION 3.22.1)
set(BUILD_SHARED_LIBS OFF)

if (ANDROID_ABI STREQUAL "armeabi" OR (NOT ZNN_LEGACY AND NOT ANDROID_ABI STREQUAL "riscv64"))
    set(XHOOK_SRC ${CMAKE_CURRENT_SOURCE_DIR}/xhook/libxhook/jni)
    file(GLOB XHOOK_SOURCES ${XHOOK_SRC}/*.c)
    add_library(xhook STATIC ${XHOOK_SOURCES})
    target_compile_definitions(xhook PRIVATE
        "PAGE_SIZE=sysconf(_SC_PAGESIZE)"
        "PAGE_MASK=(~(sysconf(_SC_PAGESIZE)-1))"
    )
    target_compile_options(xhook PRIVATE -w)
endif ()

