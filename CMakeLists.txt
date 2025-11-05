cmake_minimum_required(VERSION 3.22)

project(cmake_demo)

add_link_options(-specs=nano.specs -specs=nosys.specs)

# Add this function to your main CMakeLists.txt or a separate .cmake file
function(get_all_dependencies target output_var)
    set(all_deps "")
    set(targets_to_process ${target})
    set(processed_targets "")
    
    while(targets_to_process)
        list(POP_FRONT targets_to_process current_target)
        
        # Skip if already processed
        if(current_target IN_LIST processed_targets)
            continue()
        endif()
        
        list(APPEND processed_targets ${current_target})
        
        # Check if it's a valid target
        if(NOT TARGET ${current_target})
            continue()
        endif()
        
        # Get target type
        get_target_property(target_type ${current_target} TYPE)
        
        # Only process STATIC_LIBRARY or OBJECT_LIBRARY
        if(target_type STREQUAL "STATIC_LIBRARY" OR target_type STREQUAL "OBJECT_LIBRARY")
            list(APPEND all_deps ${current_target})
            
            # Get dependencies
            get_target_property(link_libs ${current_target} LINK_LIBRARIES)
            if(link_libs)
                foreach(dep ${link_libs})
                    if(TARGET ${dep})
                        list(APPEND targets_to_process ${dep})
                    endif()
                endforeach()
            endif()
            
            # Also check INTERFACE_LINK_LIBRARIES
            get_target_property(interface_libs ${current_target} INTERFACE_LINK_LIBRARIES)
            if(interface_libs)
                foreach(dep ${interface_libs})
                    if(TARGET ${dep})
                        list(APPEND targets_to_process ${dep})
                    endif()
                endforeach()
            endif()
        endif()
    endwhile()
    
    # Remove duplicates and return
    if(all_deps)
        list(REMOVE_DUPLICATES all_deps)
    endif()
    set(${output_var} ${all_deps} PARENT_SCOPE)
endfunction()

function(createMergedLib target)
    get_all_dependencies(${target} all_deps)

    # Collect all object files
    set(all_objects "")
    foreach(dep ${all_deps})
        list(APPEND all_objects $<TARGET_OBJECTS:${dep}>)
    endforeach()


    # Create merged library
    add_library(libMerged STATIC ${all_objects})

    # Collect include directories from all dependencies
    foreach(dep ${all_deps})
        get_target_property(inc_dirs ${dep} INTERFACE_INCLUDE_DIRECTORIES)
        if(inc_dirs)
            target_include_directories(libMerged PUBLIC ${inc_dirs})
        endif()
    endforeach()
endfunction()


add_subdirectory(libX)
add_subdirectory(libY)
add_subdirectory(libA)

add_executable(app main.cpp)

target_link_libraries(app PRIVATE libMerged)