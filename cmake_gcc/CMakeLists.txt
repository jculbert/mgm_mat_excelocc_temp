# Define minimal required version of CMake.
cmake_minimum_required(VERSION "3.25")

# Project definition
project(
	mgm_mat_excelocc_temp
	VERSION 1.0
	LANGUAGES C CXX ASM
)

set(CLUSTER_LIB_PATH "${CMAKE_CURRENT_LIST_DIR}/../cluster_lib")

# Include the definition of the slc_mgm_mat_excelocc_temp target,
# which contains the content of the SLC project
include(mgm_mat_excelocc_temp.cmake)

target_include_directories(slc PUBLIC
    ${CLUSTER_LIB_PATH}/include
)

target_sources(slc PRIVATE
    ${CLUSTER_LIB_PATH}/src/ClusterExcelitasOccupancy.cpp
    ${CLUSTER_LIB_PATH}/src/ClusterBattery.cpp
    ${CLUSTER_LIB_PATH}/src/ClusterWorker.cpp
)

add_executable(mgm_mat_excelocc_temp
    # Add additional sources here
)

target_include_directories(mgm_mat_excelocc_temp PUBLIC
    # Add additional include paths here
)

target_compile_definitions(mgm_mat_excelocc_temp PUBLIC
    # Add additional macros here
)

target_compile_options(mgm_mat_excelocc_temp PUBLIC
    # Set additional compiler flags here
)

target_link_options(mgm_mat_excelocc_temp PUBLIC
    # Set additional linker flags here
)

# Link with the content defined in the SLC project
target_link_libraries(mgm_mat_excelocc_temp PRIVATE
    slc
)

# Include managed project content if available
include(mgm_mat_excelocc_temp_project.cmake OPTIONAL RESULT_VARIABLE managed_project)
if(managed_project)
    message(STATUS "Using managed project content from ${managed_project}")
endif()

# Force the gcc linker command
set_target_properties(mgm_mat_excelocc_temp PROPERTIES LINKER_LANGUAGE C)

# Create .bin, .hex and .s37 artifacts after building the project
add_custom_command(TARGET mgm_mat_excelocc_temp
    POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} ${OBJCOPY_SREC_CMD} "$<TARGET_FILE:mgm_mat_excelocc_temp>" "$<TARGET_FILE_DIR:mgm_mat_excelocc_temp>/$<TARGET_FILE_BASE_NAME:mgm_mat_excelocc_temp>.s37"
    COMMAND ${CMAKE_OBJCOPY} ${OBJCOPY_IHEX_CMD} "$<TARGET_FILE:mgm_mat_excelocc_temp>" "$<TARGET_FILE_DIR:mgm_mat_excelocc_temp>/$<TARGET_FILE_BASE_NAME:mgm_mat_excelocc_temp>.hex"
    COMMAND ${CMAKE_OBJCOPY} ${OBJCOPY_BIN_CMD}  "$<TARGET_FILE:mgm_mat_excelocc_temp>" "$<TARGET_FILE_DIR:mgm_mat_excelocc_temp>/$<TARGET_FILE_BASE_NAME:mgm_mat_excelocc_temp>.bin" 
)

# Run post-build pipeline to perform additional post-processing
if(post_build_command)
add_custom_command(TARGET mgm_mat_excelocc_temp
    POST_BUILD
    WORKING_DIRECTORY ${CMAKE_CURRENT_LIST_DIR}/..
    COMMAND ${post_build_command}
)
endif()