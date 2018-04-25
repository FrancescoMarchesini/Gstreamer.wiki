#et the name and the supported language of the project
PROJECT(hello-world )
# Set the minimum version of cmake required to build this project
CMAKE_MINIMUM_REQUIRED(VERSION 2.6)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11 -std=c++0x -lz")

find_package(Qt4 REQUIRED)
include(${QT_USE_FILE})
add_definitions(${QT_DEFINITIONS})

# Use the package PkgConfig to detect GTK+ headers/library files
FIND_PACKAGE(PkgConfig REQUIRED)
PKG_CHECK_MODULES(GTK3 REQUIRED gtk+-3.0)
PKG_CHECK_MODULES(GST REQUIRED  gstreamer-1.0>=1.4
				gstreamer-sdp-1.0>=1.4
				gstreamer-video-1.0>=1.4
				gstreamer-app-1.0>=1.4)


# Setup CMake to use GTK+, tell the compiler where to look for headers
# and to the linker where to look for libraries
INCLUDE_DIRECTORIES(${CMAKE_INCLUDE_CURRENT_DIR})
INCLUDE_DIRECTORIES(${GTK3_INCLUDE_DIRS})
INCLUDE_DIRECTORIES(${GST_INCLUDE_DIRS}) 
message("gstreamer lib : ${GST_INCLUDE_DIRS}\n")

LINK_DIRECTORIES(${GTK3_LIBRARY_DIRS})

# Add other flags to the compiler
ADD_DEFINITIONS(${GTK3_CFLAGS_OTHER})
ADD_DEFINITIONS(${GST_CFLAGS})

# Add an executable compiled from hello.c
ADD_EXECUTABLE(hello main.cpp)

# Link the target to the GTK+ libraries
TARGET_LINK_LIBRARIES(hello ${GTK3_LIBRARIES} ${GST_LIBRARIES} gstapp-1.0 Qt4::QtGui)