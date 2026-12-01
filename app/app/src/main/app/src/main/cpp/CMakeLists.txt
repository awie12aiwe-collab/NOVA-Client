cmake_minimum_required(VERSION 3.22.1)

project(NOVA)

add_library(NOVA_CLIENT SHARED
    ../../../../src/main.cpp
)

find_library(log-lib log)

target_link_libraries(NOVA_CLIENT
    ${log-lib}
)
