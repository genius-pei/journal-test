cmake_minimum_required(VERSION 3.15)
project(journal VERSION 1.0.1 LANGUAGES CXX
        DESCRIPTION "header-only C++11 sync/async logging library")

# GNUInstallDirs must come first: CMAKE_INSTALL_INCLUDEDIR is expanded below, and an
# undefined value would leave the exported target without any include directory.
include(GNUInstallDirs)

# Header-only library: the interface is the logs/ directory.
add_library(journal INTERFACE)
add_library(journal::journal ALIAS journal)

target_compile_features(journal INTERFACE cxx_std_11)

# In-tree consumers include "logs/yimingcode.h"; installed consumers include
# <journal/yimingcode.h>.
target_include_directories(journal INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

find_package(Threads REQUIRED)
target_link_libraries(journal INTERFACE Threads::Threads)

option(JOURNAL_BUILD_EXAMPLES "Build the usage example against the interface target" OFF)

if(JOURNAL_BUILD_EXAMPLES)
    add_executable(journal_example example/test.cc)
    target_link_libraries(journal_example PRIVATE journal::journal)
endif()

include(CMakePackageConfigHelpers)

install(DIRECTORY logs/
        DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/journal
        FILES_MATCHING PATTERN "*.h" PATTERN "*.hpp")

install(TARGETS journal EXPORT journalTargets)
install(EXPORT journalTargets
        NAMESPACE journal::
        FILE journalTargets.cmake
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/journal)

configure_package_config_file(
    cmake/journalConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/journalConfig.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/journal)
write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/journalConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion)

install(FILES
        ${CMAKE_CURRENT_BINARY_DIR}/journalConfig.cmake
        ${CMAKE_CURRENT_BINARY_DIR}/journalConfigVersion.cmake
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/journal)
