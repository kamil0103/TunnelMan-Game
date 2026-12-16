cmake_minimum_required(VERSION 3.10)
project(TunnelMan CXX)

# Linux build. On Windows, open TunnelMan.vcxproj in Visual Studio instead.
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

set(OpenGL_GL_PREFERENCE GLVND)
find_package(OpenGL REQUIRED)
find_package(GLUT REQUIRED)

add_executable(TunnelMan
  Actor.cpp GameController.cpp GameWorld.cpp StudentWorld.cpp main.cpp)
target_link_libraries(TunnelMan PRIVATE GLUT::GLUT OpenGL::GLU OpenGL::GL)

# The game looks for Assets/ in the directory it is started from.
add_custom_command(TARGET TunnelMan POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E copy_directory
          ${CMAKE_SOURCE_DIR}/Assets $<TARGET_FILE_DIR:TunnelMan>/Assets)
