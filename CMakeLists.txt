cmake_minimum_required(VERSION 3.24)
project(C64_Terminal LANGUAGES CXX)

include(cmake/Dependencies.cmake)

add_executable(C64_Terminal main.cpp)
target_link_libraries(C64_Terminal PRIVATE
    CURL::libcurl
    Curses::Curses
    imgui::imgui
    ixwebsocket::ixwebsocket
    nlohmann_json::nlohmann_json
)
