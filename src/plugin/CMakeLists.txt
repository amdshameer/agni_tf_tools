add_library(${PROJECT_NAME}_plugins MODULE
  TransformPublisherDisplay.cpp
  euler_property.cpp
  rotation_property.cpp
  plugin_init.cpp
)

ament_target_dependencies(${PROJECT_NAME}_plugins
  rclcpp
  tf2_ros
  tf2_geometry_msgs
  geometry_msgs
  visualization_msgs
  interactive_markers
  rviz_common
  rviz_default_plugins
  angles
)
target_link_libraries(${PROJECT_NAME}_plugins
  ${PROJECT_NAME}
  Qt5::Widgets
  Eigen3::Eigen
)

set_target_properties(${PROJECT_NAME}_plugins
  PROPERTIES OUTPUT_NAME ${PROJECT_NAME}
)

# Install rules
install(TARGETS
  ${PROJECT_NAME}_plugins
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION lib/${PROJECT_NAME}
)
install(FILES euler_property.h rotation_property.h
  DESTINATION include/${PROJECT_NAME}
)
