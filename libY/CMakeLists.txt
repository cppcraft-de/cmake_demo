cmake_minimum_required(VERSION 3.22)

project(cmake_demo)

add_library(libY OBJECT srcY.cpp)
target_include_directories(libY PUBLIC .)
