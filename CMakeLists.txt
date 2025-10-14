cmake_minimum_required(VERSION 3.20)
project(hello_san LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type" FORCE)
endif()

add_executable(hello src/main.cpp)

# --- Sanitizers (ASan + UBSan) ---
if(CMAKE_CXX_COMPILER_ID MATCHES "Clang|AppleClang|GNU")
  option(ENABLE_SANITIZERS "Enable sanitizers" ON)
  if(ENABLE_SANITIZERS AND NOT CMAKE_BUILD_TYPE STREQUAL "Release")
    target_compile_options(hello PRIVATE -fsanitize=address,undefined -fno-omit-frame-pointer -fno-optimize-sibling-calls)
    target_link_options(hello PRIVATE -fsanitize=address,undefined)
  endif()
endif()

include(CTest)
enable_testing()
add_test(NAME hello_runs COMMAND hello)
