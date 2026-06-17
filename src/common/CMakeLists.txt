set(CMAKE_AUTOUIC ON)

add_library(${PROJECT_NAME} STATIC
  EulerWidget.cpp
  TransformWidget.cpp
  FramesWidget.cpp
  TransformBroadcaster.cpp
)
ament_target_dependencies(${PROJECT_NAME}
  rclcpp
  tf2_ros
  geometry_msgs
  angles
)
target_link_libraries(${PROJECT_NAME}
  Qt5::Widgets
  Eigen3::Eigen
)

set_target_properties(${PROJECT_NAME} PROPERTIES
  POSITION_INDEPENDENT_CODE ON
)
