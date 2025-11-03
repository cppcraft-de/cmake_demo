cmake_minimum_required(VERSION 3.22)

project(cmake_demo)

add_library(libA STATIC srcA.cpp)
target_include_directories(libA PUBLIC .)

target_link_libraries(libA PRIVATE libX)
target_link_libraries(libA PRIVATE libY)