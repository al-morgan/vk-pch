cmake_minimum_required(VERSION 3.28)
project(vk-playground VERSION 0.1.0)

find_package(Vulkan REQUIRED)

add_library(lib STATIC lib.cpp)

add_library(win32lib STATIC win32.cpp)
target_compile_definitions(win32lib PRIVATE VK_USE_PLATFORM_XCB_KHR)

add_executable(main main.cpp)
target_link_libraries(main PRIVATE lib win32lib)

if(1)
    target_precompile_headers(lib PRIVATE "global.hpp")
    target_precompile_headers(win32lib PRIVATE "global.hpp")
    target_precompile_headers(main REUSE_FROM lib)
endif()
