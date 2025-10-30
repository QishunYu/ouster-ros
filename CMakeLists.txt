cmake_minimum_required(VERSION 3.10.0)

list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/ouster-sdk/cmake)
include(DefaultBuildType)

# ==== Project Name ====
project(ouster_ros)

# ==== Requirements ====
# plusai cmake module path
set(PLUSAI_CMAKE_MODULE_PATH "/opt/plusai/var/cmake/Modules" CACHE PATH "")
# cmake module path
list(APPEND CMAKE_MODULE_PATH ${PLUSAI_CMAKE_MODULE_PATH})
message(STATUS "CMAKE_MODULE_PATH: ${CMAKE_MODULE_PATH}")
# include plusai_util.cmake
include(${PLUSAI_CMAKE_MODULE_PATH}/plusai_util.cmake RESULT_VARIABLE PLUSAI_UTIL_CMAKE)
if ("${PLUSAI_UTIL_CMAKE}" STREQUAL "NOTFOUND")
    message(FATAL_ERROR "Unable to load plusai util cmake")
endif()

find_package(Eigen3 REQUIRED)
find_package(PCL REQUIRED COMPONENTS common)
find_package(tf2_eigen REQUIRED)
find_package(CURL REQUIRED)
find_package(Boost REQUIRED)
find_package(OpenCV REQUIRED)
find_package(JsonCpp REQUIRED)

find_package(
  catkin REQUIRED
  COMPONENTS message_generation
             std_msgs
             sensor_msgs
             geometry_msgs
             pcl_conversions
             roscpp
             tf2
             tf2_ros
             nodelet)

# need the following so that find_package can locate PlusaiCommon and other
# auto-generated cmake files
list(APPEND CMAKE_PREFIX_PATH "/opt/plusai")
# common
find_package(PlusaiCommon REQUIRED)
include_directories(${PlusaiCommon_INCLUDE_DIRS})
link_directories(${PlusaiCommon_LIBRARY_DIRS})
message(STATUS "PLUSAI_COMMON_LIBRARIES: ${PlusaiCommon_LIBRARIES}")

# GFlags
find_package(Gflags REQUIRED)
message(STATUS "GFLAGS_LIBRARIES: ${GFLAGS_LIBRARIES}")

# GLog
find_package(Glog REQUIRED)
include_directories(${GLOG_INCLUDE_DIRS})
message(STATUS "GLOG_LIBRARIES: ${GLOG_LIBRARIES}")

# Protobuf (doesn't seem to be explicitly needed, but symbols seem to be required by plusaicommon
find_package(Protobuf REQUIRED)
include_directories(${PROTOBUF_INCLUDE_DIRS})
message(STATUS "PROTOBUF_LIBRARIES: ${PROTOBUF_LIBRARIES}")

# ==== Options ====
add_compile_options(-std=c++17)
add_compile_options(-Wall -Wextra)
option(CMAKE_POSITION_INDEPENDENT_CODE "Build position independent code." ON)

# ==== Catkin ====
add_message_files(FILES PacketMsg.msg Telemetry.msg)
add_service_files(FILES GetConfig.srv SetConfig.srv GetMetadata.srv)
generate_messages(DEPENDENCIES std_msgs sensor_msgs geometry_msgs)

set(_ouster_ros_INCLUDE_DIRS
  "include;"
  "ouster-sdk/ouster_client/include;"
  "ouster-sdk/ouster_client/include/optional-lite;"
  "ouster-sdk/ouster_pcap/include")

catkin_package(
  INCLUDE_DIRS
    ${_ouster_ros_INCLUDE_DIRS}
  LIBRARIES
    ouster_ros
  CATKIN_DEPENDS
    roscpp
    message_runtime
    std_msgs
    sensor_msgs
    geometry_msgs
  DEPENDS
    EIGEN3
    OpenCV
)

# ==== Libraries ====
# Build static libraries and bundle them into ouster_ros using the `--whole-archive` flag. This is
# necessary because catkin doesn't interoperate easily with target-based cmake builds. Object
# libraries are the recommended way to do this, but require >=3.13 to propagate usage requirements.
set(_SAVE_BUILD_SHARED_LIBS ${BUILD_SHARED_LIBS})
set(BUILD_SHARED_LIBS OFF)

option(BUILD_VIZ "Enabled for Python build" OFF)
option(BUILD_PCAP "Enabled for Python build" OFF)
option(BUILD_OSF "Build OSF library." OFF)
find_package(OusterSDK REQUIRED)

set(BUILD_SHARED_LIBS ${_SAVE_BUILD_SHARED_LIBS})

# catkin adds all include dirs to a single variable, don't try to use targets
include_directories(
  ${_ouster_ros_INCLUDE_DIRS}
  ${catkin_INCLUDE_DIRS}
  ${OpenCV_INCLUDE_DIRS})

# use only MPL-licensed parts of eigen
add_definitions(-DEIGEN_MPL2_ONLY)


set(OUSTER_TARGET_LINKS ouster_client)

if (BUILD_PCAP)
  list(APPEND OUSTER_TARGET_LINKS ouster_pcap)
  list(APPEND NODELET_SRC src/os_pcap_nodelet.cpp)
endif()

add_library(ouster_ros src/os_ros.cpp)
target_link_libraries(ouster_ros
  PUBLIC ${PlusaiCommon_LIBRARIES} ${JsonCpp_LIBRARIES} ${catkin_LIBRARIES} ouster_build pcl_common
  PRIVATE ${OUSTER_TARGET_LINKS}
)

add_dependencies(ouster_ros ${PROJECT_NAME}_gencpp)

# ==== Executables ====
add_library(${PROJECT_NAME}_nodelets ${NODELET_SRC})
target_link_libraries(
  ${PROJECT_NAME}_nodelets
  ouster_ros
  ${OUSTER_TARGET_LINKS}  # Add this to ensure ouster_client is linked
  ${catkin_LIBRARIES}
  ${OpenCV_LIBRARIES}
)
add_dependencies(${PROJECT_NAME}_nodelets ${PROJECT_NAME}_gencpp)

# ==== Test ====
if(CATKIN_ENABLE_TESTING)
  catkin_add_gtest(${PROJECT_NAME}_test
    src/os_ros.cpp
    tests/test_main.cpp
    tests/lock_free_ring_buffer_test.cpp
    tests/point_accessor_test.cpp
    tests/point_transform_test.cpp
    tests/point_cloud_compose_test.cpp
  )
  target_link_libraries(${PROJECT_NAME}_test ${catkin_LIBRARIES}
    ouster_build pcl_common ${OUSTER_TARGET_LINKS})
endif()

# ==== Install ====
install(
  TARGETS
    ${PROJECT_NAME}
    ${PROJECT_NAME}_nodelets
  ARCHIVE DESTINATION ${CATKIN_PACKAGE_LIB_DESTINATION}
  LIBRARY DESTINATION ${CATKIN_PACKAGE_LIB_DESTINATION}
  RUNTIME DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
)

install(
  DIRECTORY include/ouster_ros/
  DESTINATION ${CATKIN_PACKAGE_INCLUDE_DESTINATION}
)

install(
  DIRECTORY ouster-sdk/ouster_client/include/ouster/
  DESTINATION ${CATKIN_PACKAGE_INCLUDE_DESTINATION}/../ouster
)

install(
  DIRECTORY ouster-sdk/ouster_client/include/optional-lite/nonstd/
  DESTINATION ${CATKIN_PACKAGE_INCLUDE_DESTINATION}/../ouster/nonstd/
)
install(
  FILES
    LICENSE
    ${PROJECT_NAME}_nodelets.xml
  DESTINATION ${CATKIN_PACKAGE_SHARE_DESTINATION}
)

install(
  DIRECTORY
    launch
    config
  DESTINATION ${CATKIN_PACKAGE_SHARE_DESTINATION}
)
