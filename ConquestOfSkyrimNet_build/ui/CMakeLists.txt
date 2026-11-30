cmake_minimum_required(VERSION 3.21)
project(ConquestOfSkyrimNetUI VERSION 1.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# CommonLibSSE NG built from source (build_dll.bat fetches a copy that supports Skyrim 1.7's Address Library
# format 5 and SKSE 2.3's AddressLibraryV5 flag, as well as 1.5.97 and 1.6.x). Without CSN_COMMONLIB an
# installed CommonLibSSE package is used instead.
set(CSN_COMMONLIB "" CACHE PATH "CommonLibSSE NG source folder")
if(CSN_COMMONLIB)
    set(BUILD_TESTS OFF CACHE BOOL "" FORCE)
    set(SKSE_SUPPORT_XBYAK ON CACHE BOOL "" FORCE)
    add_subdirectory("${CSN_COMMONLIB}" commonlib EXCLUDE_FROM_ALL)
    if(NOT COMMAND add_commonlibsse_plugin)
        include("${CSN_COMMONLIB}/cmake/CommonLibSSE.cmake")
    endif()
else()
    find_package(CommonLibSSE CONFIG REQUIRED)
endif()

add_commonlibsse_plugin(${PROJECT_NAME}
    NAME "ConquestOfSkyrimNetUI"
    AUTHOR "Conquest of SkyrimNet"
    SOURCES src/main.cpp
)

# PrismaUI_API.h goes in include/ (download it from the PrismaUI docs / example plugin).
target_include_directories(${PROJECT_NAME} PRIVATE include)

# CommonLib's generated plugin-info source relies on a precompiled header.
target_precompile_headers(${PROJECT_NAME} PRIVATE include/csn_pch.h)
# PrismaUI_API.h calls GetModuleHandle with a wide string.
target_compile_definitions(${PROJECT_NAME} PRIVATE UNICODE _UNICODE)
