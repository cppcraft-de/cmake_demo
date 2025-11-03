cmake_minimum_required(VERSION 3.22)

project(cmake_demo)

add_library(libX OBJECT srcX.cpp)
target_include_directories(libX PUBLIC .)
