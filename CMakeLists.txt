cmake_minimum_required(VERSION 3.10)
project(OpenCV_Test)

set(CMAKE_CXX_STANDARD 14)

# 1. 查找 OpenCV 包（关键）
find_package(OpenCV REQUIRED)

# 2. 包含头文件路径
include_directories(${OpenCV_INCLUDE_DIRS})

# 3. 添加可执行文件
add_executable(main main.cpp)

# 4. 链接 OpenCV 库（关键）
target_link_libraries(main ${OpenCV_LIBS})

# 可选：打印 OpenCV 信息（调试用）
message(STATUS "OpenCV version: ${OpenCV_VERSION}")
message(STATUS "OpenCV include: ${OpenCV_INCLUDE_DIRS}")