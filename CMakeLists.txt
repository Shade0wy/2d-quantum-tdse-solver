cmake_minimum_required(VERSION 3.20)
project(2d_quantum_tdse_solver LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

find_package(OpenMP REQUIRED)

add_executable(tdse_solver
    src/main.cpp
    src/solver.cpp
)

target_include_directories(tdse_solver PRIVATE include)

target_compile_options(tdse_solver PRIVATE
    $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-O3 -march=native -Wall -Wextra>
    $<$<CXX_COMPILER_ID:MSVC>:/O2 /arch:AVX2 /W4>
)

target_link_libraries(tdse_solver PRIVATE OpenMP::OpenMP_CXX)
