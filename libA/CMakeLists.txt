cmake_minimum_required(VERSION 3.22)

project(cmake_demo)

add_library(libA OBJECT srcA.cpp)
target_include_directories(libA PUBLIC .)
