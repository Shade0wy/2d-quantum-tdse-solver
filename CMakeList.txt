cmake_minimum_required(VERSION 3.20)
project(QuantumTDSE LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(OpenMP REQUIRED)

add_executable(tdse_solver src/main.cpp src/solver.cpp)
target_include_directories(tdse_solver PRIVATE include)
target_compile_options(tdse_solver PRIVATE -O3 -march=native -Wall -Wextra)
target_link_libraries(tdse_solver PRIVATE OpenMP::OpenMP_CXX)
