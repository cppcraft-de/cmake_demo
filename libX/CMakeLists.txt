cmake_minimum_required(VERSION 3.23)

project(cmake_demo)

add_library(libX STATIC srcX.cpp)

target_sources(libX
    PUBLIC FILE_SET HEADERS
    BASE_DIRS ${CMAKE_CURRENT_SOURCE_DIR}
    FILES srcX.hpp
)

target_include_directories(libX PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include>
)

install(TARGETS libX
    EXPORT libATargets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
    FILE_SET HEADERS DESTINATION include
    INCLUDES DESTINATION include
)
