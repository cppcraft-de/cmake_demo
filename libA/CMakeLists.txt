cmake_minimum_required(VERSION 3.23)

project(cmake_demo)

add_library(libA STATIC srcA.cpp)

# Modern approach: Use File Sets for automatic header installation
target_sources(libA
    PUBLIC FILE_SET HEADERS
    BASE_DIRS ${CMAKE_CURRENT_SOURCE_DIR}
    FILES srcA.hpp
)

target_include_directories(libA PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include>
)

target_link_libraries(libA PUBLIC libX)
target_link_libraries(libA PRIVATE libY)

install(TARGETS libA
    EXPORT libATargets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
    FILE_SET HEADERS DESTINATION include  # Automatic header installation!
    INCLUDES DESTINATION include
)

install(EXPORT libATargets
    FILE libATargets.cmake
    NAMESPACE demo::
    DESTINATION lib/cmake/libA
)