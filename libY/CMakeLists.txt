cmake_minimum_required(VERSION 3.23)

project(cmake_demo)

add_library(libY STATIC srcY.cpp)

target_sources(libY
    PUBLIC FILE_SET HEADERS
    BASE_DIRS ${CMAKE_CURRENT_SOURCE_DIR}
    FILES srcY.hpp
)

target_include_directories(libY PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include>
)

install(TARGETS libY
    EXPORT libATargets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
    FILE_SET HEADERS DESTINATION include
    INCLUDES DESTINATION include
)
