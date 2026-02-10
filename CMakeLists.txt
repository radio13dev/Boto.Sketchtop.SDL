cmake_minimum_required(VERSION 3.12) # Specify the minimum required CMake version
project(Sketchtop VERSION 1.0 LANGUAGES CXX) # Name your project and specify the language

set(CMAKE_CXX_STANDARD 17) # Set the C++ standard to C++17
set(CMAKE_CXX_STANDARD_REQUIRED True) # Enforce the use of C++17

# statically link
set(BUILD_SHARED_LIBS OFF CACHE BOOL "")

set(SDLSHADERCROSS_DXC OFF CACHE BOOL "")
set(SDLSHADERCROSS_CLI OFF CACHE BOOL "")
set(SDLSHADERCROSS_VENDORED ON CACHE BOOL "")
set(SDLSHADERCROSS_SPIRVCROSS_SHARED OFF CACHE BOOL "")

set(SDL_TEST_LIBRARY OFF CACHE BOOL "")
set(SPIRV_SKIP_TESTS ON CACHE BOOL "")

# dependencies
add_subdirectory(external/SDL)
add_subdirectory(external/SDL_shadercross)

add_executable(Sketchtop main.cpp) # Define the executable target name and its source files
target_link_libraries(Sketchtop PUBLIC
    SDL3::SDL3-static 
    SDL3_shadercross::SDL3_shadercross-static
)

# Copy the assets folder into the target runtime directory after building
add_custom_command(TARGET Sketchtop POST_BUILD
    COMMAND cmake -E copy_directory
        "${CMAKE_SOURCE_DIR}/assets"
        "$<TARGET_FILE_DIR:Sketchtop>/assets"
    COMMAND_EXPAND_LISTS
)