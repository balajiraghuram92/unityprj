cmake_minimum_required(VERSION 3.10)
project(OpenGLTutorial)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Set OpenGL preference to GLVND
set(OpenGL_GL_PREFERENCE GLVND)

# Find required packages
find_package(OpenGL REQUIRED)
find_package(glfw3 REQUIRED)
find_package(GLEW REQUIRED)

# Create executable
add_executable(opengl_app src/main.cpp)

# Include directories
target_include_directories(opengl_app PRIVATE ${OPENGL_INCLUDE_DIR})

# Link libraries
target_link_libraries(opengl_app PRIVATE OpenGL::OpenGL glfw GLEW::GLEW)
