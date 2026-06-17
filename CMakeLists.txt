cmake_minimum_required(VERSION 3.8)
project(agni_tf_tools)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(pluginlib REQUIRED)
find_package(rclcpp REQUIRED)
find_package(tf2_ros REQUIRED)
find_package(tf2_geometry_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(visualization_msgs REQUIRED)
find_package(interactive_markers REQUIRED)
find_package(rviz_common REQUIRED)
find_package(rviz_default_plugins REQUIRED)
find_package(angles REQUIRED)

find_package(Qt5 REQUIRED COMPONENTS Core Widgets)
find_package(Eigen3 REQUIRED)
find_package(Boost REQUIRED COMPONENTS program_options)

set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_AUTOMOC ON)

add_subdirectory(src)

pluginlib_export_plugin_description_file(rviz_common plugin_description.xml)

ament_package()
