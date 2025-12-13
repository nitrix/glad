cmake_minimum_required(VERSION 3.16)
project(glad)

add_library(glad src/gl.c src/gles2.c)
target_include_directories(glad PUBLIC include)

target_compile_definitions(glad PRIVATE GLAD_API_CALL_EXPORT)
target_compile_definitions(glad INTERFACE GLAD_API_CALL_EXPORT GLAD_API_CALL_EXPORT_BUILD)