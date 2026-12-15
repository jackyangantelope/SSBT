# SSBT modification: fix the project name and target for the PS1 board.
cmake_minimum_required(VERSION 3.5)

if(DEFINED IDF_TARGET AND NOT IDF_TARGET STREQUAL "esp32")
    message(FATAL_ERROR "This board requires IDF_TARGET=esp32")
endif()
set(IDF_TARGET "esp32")
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(BlueRetro_hw1_playstation)
