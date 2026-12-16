# Copyright (c) 2026 Alexander Shprenger <alexander@shprenger.com>
# SPDX-License-Identifier: MIT

cmake_minimum_required(VERSION 3.21)
project(ashprenger-streams VERSION 0.1.0 LANGUAGES CXX)

if (POLICY CMP0167)
    cmake_policy(SET CMP0167 NEW)
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

find_package(Boost REQUIRED)
find_package(OpenSSL REQUIRED)

add_library(ashprenger_streams INTERFACE
        include/ashprenger/streams.hpp
        include/ashprenger/streams/proxy.hpp
        include/ashprenger/streams/tcp_stream.hpp
        include/ashprenger/streams/tls.hpp
        include/ashprenger/version.hpp)
set_target_properties(ashprenger_streams PROPERTIES EXPORT_NAME streams)
target_include_directories(ashprenger_streams INTERFACE
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)
target_compile_features(ashprenger_streams INTERFACE cxx_std_20)
target_link_libraries(ashprenger_streams INTERFACE Boost::headers OpenSSL::SSL OpenSSL::Crypto)
if (APPLE)
    target_link_libraries(ashprenger_streams INTERFACE "-framework Security" "-framework CoreFoundation")
elseif (WIN32)
    target_link_libraries(ashprenger_streams INTERFACE crypt32)
endif ()
add_library(ashprenger::streams ALIAS ashprenger_streams)

install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
        PATTERN ".DS_Store" EXCLUDE
        PATTERN "Thumbs.db" EXCLUDE
        PATTERN "*.swp" EXCLUDE)
install(TARGETS ashprenger_streams EXPORT ashprenger-streamsTargets)
install(FILES LICENSE DESTINATION ${CMAKE_INSTALL_DOCDIR})
install(DIRECTORY docs/ DESTINATION ${CMAKE_INSTALL_DOCDIR} FILES_MATCHING PATTERN "*.md")

install(EXPORT ashprenger-streamsTargets
        NAMESPACE ashprenger::
        FILE ashprenger-streamsTargets.cmake
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/ashprenger-streams)

configure_package_config_file(cmake/ashprenger-streamsConfig.cmake.in
        "${CMAKE_CURRENT_BINARY_DIR}/ashprenger-streamsConfig.cmake"
        INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/ashprenger-streams)

write_basic_package_version_file("${CMAKE_CURRENT_BINARY_DIR}/ashprenger-streamsConfigVersion.cmake"
        VERSION ${PROJECT_VERSION}
        COMPATIBILITY SameMinorVersion
        ARCH_INDEPENDENT)

install(FILES
        "${CMAKE_CURRENT_BINARY_DIR}/ashprenger-streamsConfig.cmake"
        "${CMAKE_CURRENT_BINARY_DIR}/ashprenger-streamsConfigVersion.cmake"
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/ashprenger-streams)

option(ASHPRENGER_BUILD_TESTS "Build the tests of the library" ${PROJECT_IS_TOP_LEVEL})
if (ASHPRENGER_BUILD_TESTS)
    enable_testing()
    find_package(Threads REQUIRED)
    add_executable(tcp_stream_test tests/tcp_stream_test.cpp)
    target_link_libraries(tcp_stream_test PRIVATE ashprenger::streams Threads::Threads)
    add_test(NAME streams_local COMMAND tcp_stream_test)
endif ()

option(ASHPRENGER_BUILD_EXAMPLES "Build the examples" ${PROJECT_IS_TOP_LEVEL})
if (ASHPRENGER_BUILD_EXAMPLES)
    add_executable(example_streams examples/streams.cpp)
    target_link_libraries(example_streams PRIVATE ashprenger::streams)
endif ()
