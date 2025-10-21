cmake_minimum_required(VERSION 3.9)
project(ChargeGuru)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_MODULE_PATH ${CMAKE_SOURCE_DIR}/cmake_modules/)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)

# ---- Qt ----
find_package(Qt5 REQUIRED COMPONENTS Core Gui Widgets Charts)

set(SOURCES
    main.cpp
    mainwindow.cpp
)

add_executable(ChargeGuru ${SOURCES})

# ---- libusb ----
find_package(PkgConfig REQUIRED)
pkg_check_modules(LIBUSB REQUIRED libusb-1.0)

target_include_directories(ChargeGuru PRIVATE ${LIBUSB_INCLUDE_DIRS})

# ---- b6 library ----
find_package(libusb-1.0 REQUIRED)
target_link_libraries(ChargeGuru PRIVATE Qt5::Core Qt5::Gui Qt5::Widgets Qt5::Charts b6 ${LIBUSB_LIBRARIES})

install(TARGETS ChargeGuru DESTINATION bin)
