# Vulkan PCH system header wrangling
#
# Built with XCB instead of Win32 because I wrote this
# on a Linux system, but that define also includes some
# XCB headers so the same principles apply

cmake_minimum_required(VERSION 3.28)
project(vk-playground VERSION 0.1.0)

find_package(Vulkan REQUIRED)

# Lib is a target that does not use XCB headers
add_library(lib STATIC lib.cpp)

# Win32 is a target that DOES use XCB headers.
#
# Note: have to add VK_USE_PLATFORM_XCB_KHR here and not in
# source so that PCH gets built with correct defines
add_library(win32lib STATIC win32.cpp)
target_compile_definitions(win32lib PRIVATE VK_USE_PLATFORM_XCB_KHR)

add_executable(main main.cpp)
target_link_libraries(main PRIVATE lib win32lib)

if(1)
    target_precompile_headers(lib PRIVATE "global.hpp")
    # Re-use PCH from lib
    target_precompile_headers(main REUSE_FROM lib)
    # Do NOT re-use PCH for win32lib. We have to build with different
    # definitions.
    target_precompile_headers(win32lib PRIVATE "global.hpp")
endif()
