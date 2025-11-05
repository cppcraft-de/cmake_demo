cmake_minimum_required(VERSION 3.23)

project(cmake_demo)

add_link_options(-specs=nano.specs -specs=nosys.specs)

add_subdirectory(libX)
add_subdirectory(libY)
add_subdirectory(libA)

add_executable(app main.cpp)

target_link_libraries(app PRIVATE libA)

include(CMakePackageConfigHelpers)

configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/libAConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/libAConfig.cmake"
    INSTALL_DESTINATION lib/cmake/libA
)

install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/libAConfig.cmake"
    DESTINATION lib/cmake/libA
)
