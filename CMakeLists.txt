cmake_minimum_required(VERSION 3.22)

project(cmake_demo)

add_link_options(-specs=nano.specs -specs=nosys.specs)

add_subdirectory(libX)
add_subdirectory(libY)
add_subdirectory(libA)

add_executable(app main.cpp)


target_link_libraries(app PRIVATE libA)
