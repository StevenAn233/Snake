cmake_minimum_required(VERSION 4.1)
project(Snake CXX)

set(CMAKE_CXX_STANDARD 11)

add_executable(Snake)
target_sources(Snake PRIVATE
    ./src/food.cpp
    ./src/game.cpp
    ./src/main.cpp
    ./src/map.cpp
    ./src/snake.cpp
)

target_include_directories(Snake PRIVATE ./include)
target_compile_options(Snake PRIVATE /utf-8)
