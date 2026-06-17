# static_transform_publisher
add_executable(${PROJECT_NAME}_static_transform_publisher
  static_transform_broadcaster_program.cpp
)
ament_target_dependencies(${PROJECT_NAME}_static_transform_publisher
  rclcpp
  tf2_ros
  geometry_msgs
)
target_link_libraries(${PROJECT_NAME}_static_transform_publisher
  Boost::program_options
  Eigen3::Eigen
)
set_target_properties(${PROJECT_NAME}_static_transform_publisher
  PROPERTIES OUTPUT_NAME static_transform_publisher
)

set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_AUTOMOC ON)

add_subdirectory(common)
include_directories(common)

# static_transform_publisher_gui
add_executable(${PROJECT_NAME}_static_transform_publisher_gui
  static_transform_publisher_gui.cpp
)
ament_target_dependencies(${PROJECT_NAME}_static_transform_publisher_gui
  rclcpp
  tf2_ros
  geometry_msgs
)
target_link_libraries(${PROJECT_NAME}_static_transform_publisher_gui
  ${PROJECT_NAME}
  Qt5::Widgets
)
set_target_properties(${PROJECT_NAME}_static_transform_publisher_gui
  PROPERTIES OUTPUT_NAME static_transform_publisher_gui
)

# rviz plugin lib
add_subdirectory(plugin)

# Install rules
install(TARGETS
  ${PROJECT_NAME}_static_transform_publisher
  ${PROJECT_NAME}_static_transform_publisher_gui
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION lib/${PROJECT_NAME}
)
