cmake_minimum_required(VERSION 3.22.1)

project(NOVA_CLIENT)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(NOVA_CLIENT SHARED
    src/main.cpp
)

target_compile_options(NOVA_CLIENT PRIVATE
    -Wall
    -Wextra
)
