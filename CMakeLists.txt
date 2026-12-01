cmake_minimum_required(VERSION 3.16)
project(glad C)

add_library(glad src/gl.c src/gles2.c)
target_include_directories(glad PUBLIC include)
