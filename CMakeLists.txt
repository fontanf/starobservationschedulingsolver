cmake_minimum_required(VERSION 3.15.0)

project(StarObservationSchedulingSolver LANGUAGES CXX)

# Linear programming solvers used by the column generation algorithms.
option(STAROBSERVATIONSCHEDULINGSOLVER_USE_CLP "Use CLP" ON)
option(STAROBSERVATIONSCHEDULINGSOLVER_USE_HIGHS "Use HiGHS" ON)
option(STAROBSERVATIONSCHEDULINGSOLVER_USE_KNITRO "Use Knitro" OFF)

# Avoid FetchContent warning.
cmake_policy(SET CMP0135 NEW)

# Require C++14.
set(CMAKE_CXX_STANDARD 14)

# Enable output of compile commands during generation.
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Set MSVC_RUNTIME_LIBRARY.
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

# Add sub-directories.
add_subdirectory(extern)
add_subdirectory(src)
add_subdirectory(test)
