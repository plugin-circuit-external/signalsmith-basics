# Signalsmith Basics as a WCLAP (seven effects, HTML editor), see circuit-forge/cmake/circuit-forge.cmake.
cmake_minimum_required(VERSION 3.25)
project(signalsmith-basics-wclap VERSION 1.1.0 LANGUAGES C CXX ASM)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CIRCUIT_FORGE "${CMAKE_CURRENT_LIST_DIR}/../../circuit-forge" CACHE PATH "circuit-forge checkout")
set(CIRCUIT_FORGE_CLAP "" CACHE PATH "CLAP 1.2.10 include directory")
set(CIRCUIT_FORGE_EXCEPTIONS OFF CACHE BOOL "The effects neither throw nor catch")
include("${CIRCUIT_FORGE}/cmake/circuit-forge.cmake")

add_subdirectory("${CMAKE_CURRENT_LIST_DIR}/.." basics)

set(BUNDLE "${CMAKE_BINARY_DIR}/signalsmith-basics.wclap")
add_executable(basics_module basics.cpp)
target_include_directories(basics_module PRIVATE "${CIRCUIT_FORGE_CLAP}")
target_link_libraries(basics_module PRIVATE signalsmith-basics)
circuit_forge_module(basics_module BUNDLE "${BUNDLE}")
add_custom_command(TARGET basics_module POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory "${CMAKE_CURRENT_LIST_DIR}/page" "${BUNDLE}"
    COMMAND ${CMAKE_COMMAND} -E copy "${CMAKE_CURRENT_LIST_DIR}/LICENSE" "${BUNDLE}" VERBATIM)
