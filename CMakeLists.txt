cmake_minimum_required(VERSION 3.21)
project(ddnet_map_loader
  VERSION 0.1.0
  LANGUAGES C)

include(GNUInstallDirs)

option(FETCH_ZLIB "Download zlib if no system zlib is found" ON)
option(SHARED_LIB "Build ddnet_map_loader as a shared library" OFF)

find_package(ZLIB QUIET)

if(NOT ZLIB_FOUND)
    if(NOT FETCH_ZLIB)
        message(FATAL_ERROR "Zlib was not found and automatic fetching is disabled. Install zlib or enable FETCH_ZLIB.")
    endif()

    include(FetchContent)
    message(STATUS "Zlib not found; fetching v1.3.1 from upstream.")
    FetchContent_Declare(zlib
        GIT_REPOSITORY https://github.com/madler/zlib.git
        GIT_TAG v1.3.1
    )
    FetchContent_MakeAvailable(zlib)

    if(NOT TARGET ZLIB::ZLIB)
        if(TARGET zlibstatic)
            add_library(ZLIB::ZLIB ALIAS zlibstatic)
        elseif(TARGET zlib)
            add_library(ZLIB::ZLIB ALIAS zlib)
        else()
            message(FATAL_ERROR "Bundled zlib did not create an expected library target.")
        endif()
    endif()
endif()

if(SHARED_LIB)
    set(DDNET_MAP_LOADER_LIB_TYPE SHARED)
else()
    set(DDNET_MAP_LOADER_LIB_TYPE STATIC)
endif()

add_library(ddnet_map_loader ${DDNET_MAP_LOADER_LIB_TYPE}
    ddnet_map_loader.c
)
target_include_directories(ddnet_map_loader PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include>
)
target_link_libraries(ddnet_map_loader PRIVATE ZLIB::ZLIB)
set_target_properties(ddnet_map_loader PROPERTIES
    C_STANDARD 99
    C_STANDARD_REQUIRED ON
)

###################################################
# install
###################################################

install(TARGETS ddnet_map_loader
  EXPORT   ddnet_map_loaderTargets
  LIBRARY  DESTINATION ${CMAKE_INSTALL_LIBDIR}
  ARCHIVE  DESTINATION ${CMAKE_INSTALL_LIBDIR}
  INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(FILES ddnet_map_loader.h
  DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})

###################################################
# export / package config
###################################################

set(DDNET_MAP_LOADER_CMAKE_DIR ${CMAKE_INSTALL_LIBDIR}/cmake/ddnet_map_loader)

install(EXPORT ddnet_map_loaderTargets
  FILE        ddnet_map_loaderTargets.cmake
  NAMESPACE   ddnet_map_loader::
  DESTINATION ${DDNET_MAP_LOADER_CMAKE_DIR}
)

include(CMakePackageConfigHelpers)

configure_package_config_file(
  ${CMAKE_CURRENT_SOURCE_DIR}/cmake/ddnet_map_loaderConfig.cmake.in
  ${CMAKE_CURRENT_BINARY_DIR}/ddnet_map_loaderConfig.cmake
  INSTALL_DESTINATION ${DDNET_MAP_LOADER_CMAKE_DIR}
)

write_basic_package_version_file(
  ${CMAKE_CURRENT_BINARY_DIR}/ddnet_map_loaderConfigVersion.cmake
  VERSION       ${PROJECT_VERSION}
  COMPATIBILITY SameMajorVersion
)

install(FILES
  ${CMAKE_CURRENT_BINARY_DIR}/ddnet_map_loaderConfig.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/ddnet_map_loaderConfigVersion.cmake
  DESTINATION ${DDNET_MAP_LOADER_CMAKE_DIR}
)

###################################################
# uninstall
###################################################

if(PROJECT_IS_TOP_LEVEL)
    configure_file(cmake/cmake_uninstall.cmake.in cmake_uninstall.cmake IMMEDIATE @ONLY)

    add_custom_target(uninstall
      COMMAND ${CMAKE_COMMAND} -P "${CMAKE_CURRENT_BINARY_DIR}/cmake_uninstall.cmake")
endif()
