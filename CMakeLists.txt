cmake_minimum_required(VERSION 3.17)
project(testPCI)
set(CMAKE_CXX_STANDARD 20)

file(GLOB_RECURSE SOURCES src/*.cpp)
file(GLOB_RECURSE HEADERS include/*.hpp)

set(PCIUTILS_ROOT "${CMAKE_SOURCE_DIR}/extern/pciutils")

set(PCIUTILS_INCLUDE_DIR "${PCIUTILS_ROOT}/lib")
include_directories(${PCIUTILS_INCLUDE_DIR})

set(PCIUTILS_LIBRARY "${PCIUTILS_ROOT}/lib/libpci.a")
if(NOT EXISTS ${PCIUTILS_LIBRARY})
    message(FATAL_ERROR "pciutils library not found. Build it first via 'make' in ${PCIUTILS_ROOT}'")
endif()

find_package(ZLIB REQUIRED)
find_library(LIBUDEV udev REQUIRED)

# Executable
add_executable(${PROJECT_NAME} ${SOURCES} ${HEADERS})

target_include_directories(${PROJECT_NAME} PRIVATE ${INCLUDE_DIRS})

target_link_libraries(${PROJECT_NAME} PRIVATE
    ${PCIUTILS_LIBRARY}
    ZLIB::ZLIB
    ${LIBUDEV}
)
