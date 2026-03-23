cmake_minimum_required(VERSION 3.15 FATAL_ERROR)

project(DLib VERSION 0.1.0 LANGUAGES CXX)

include(GNUInstallDirs)

set(BUILD_AS_MAIN_PROJECT ON)
if(NOT CMAKE_SOURCE_DIR STREQUAL PROJECT_SOURCE_DIR)
  set(BUILD_AS_MAIN_PROJECT OFF)
endif()

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE "RelWithDebInfo" CACHE STRING "Build type" FORCE)
endif()

find_package(OpenCV 4.2 REQUIRED)
find_package(Boost QUIET)

set(HDRS
    include/DUtils/BinaryFile.h
    include/DUtils/ConfigFile.h
    include/DUtils/DebugFunctions.h
    include/DUtils/DException.h
    include/DUtils/DUtils.h
    include/DUtils/FileFunctions.h
    include/DUtils/FileModes.h
    include/DUtils/LUT.h
    include/DUtils/LineFile.h
    include/DUtils/Math.hpp
    include/DUtils/Profiler.h
    include/DUtils/Random.h
    include/DUtils/STL.h
    include/DUtils/StringFunctions.h
    include/DUtils/TimeManager.h
    include/DUtils/Timestamp.h
    include/DUtils/dirent_win.h
    include/DUtilsCV/Drawing.h
    include/DUtilsCV/DUtilsCV.h
    include/DUtilsCV/GUI.h
    include/DUtilsCV/Geometry.h
    include/DUtilsCV/IO.h
    include/DUtilsCV/Mat.h
    include/DUtilsCV/Transformations.h
    include/DUtilsCV/Types.h
    include/DVision/BRIEF256.h
    include/DVision/BundleCamera.h
    include/DVision/DVision.h
    include/DVision/FSolver.h
    include/DVision/HSolver.h
    include/DVision/ImageFunctions.h
    include/DVision/Matches.h
    include/DVision/PMVSCamera.h
    include/DVision/PatchFile.h
    include/DVision/PLYFile.h
    include/DVision/PixelPointFile.h)

set(SRCS
    src/DUtils/BinaryFile.cpp
    src/DUtils/ConfigFile.cpp
    src/DUtils/DebugFunctions.cpp
    src/DUtils/FileFunctions.cpp
    src/DUtils/LUT.cpp
    src/DUtils/LineFile.cpp
    src/DUtils/Profiler.cpp
    src/DUtils/Random.cpp
    src/DUtils/StringFunctions.cpp
    src/DUtils/TimeManager.cpp
    src/DUtils/Timestamp.cpp
    src/DUtilsCV/Drawing.cpp
    src/DUtilsCV/GUI.cpp
    src/DUtilsCV/Geometry.cpp
    src/DUtilsCV/IO.cpp
    src/DUtilsCV/Mat.cpp
    src/DUtilsCV/Transformations.cpp
    src/DUtilsCV/Types.cpp
    src/DVision/BundleCamera.cpp
    src/DVision/FSolver.cpp
    src/DVision/HSolver.cpp
    src/DVision/ImageFunctions.cpp
    src/DVision/Matches.cpp
    src/DVision/PMVSCamera.cpp
    src/DVision/PatchFile.cpp
    src/DVision/PixelPointFile.cpp
    src/DVision/PLYFile.cpp)

if(Boost_FOUND)
  list(APPEND HDRS include/DVision/BRIEF.h)
  list(APPEND SRCS src/DVision/BRIEF.cpp)
endif()

if(BUILD_SHARED_LIBS)
  set(DLIB_LIBRARY_KIND SHARED)
else()
  set(DLIB_LIBRARY_KIND STATIC)
endif()

add_library(${PROJECT_NAME} ${DLIB_LIBRARY_KIND} ${SRCS} ${HDRS})
set_target_properties(${PROJECT_NAME} PROPERTIES
                      CXX_STANDARD 17
                      CXX_STANDARD_REQUIRED ON
                      CXX_EXTENSIONS OFF
                      POSITION_INDEPENDENT_CODE ON)
if(NOT TARGET ${PROJECT_NAME}::${PROJECT_NAME})
  add_library(${PROJECT_NAME}::${PROJECT_NAME} ALIAS ${PROJECT_NAME})
endif()
target_include_directories(${PROJECT_NAME} PUBLIC
                           $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
                           $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/${PROJECT_NAME}>)
target_include_directories(${PROJECT_NAME} PUBLIC ${OpenCV_INCLUDE_DIRS})
target_link_libraries(${PROJECT_NAME} PUBLIC ${OpenCV_LIBS})

if(Boost_FOUND)
  target_include_directories(${PROJECT_NAME} PUBLIC ${Boost_INCLUDE_DIRS})
  target_link_libraries(${PROJECT_NAME} PUBLIC ${Boost_LIBRARIES})
endif()

include(CMakePackageConfigHelpers)

set(EXPORT_TARGET_DEPS OpenCV)
if(Boost_FOUND)
  list(APPEND EXPORT_TARGET_DEPS Boost)
endif()

install(TARGETS ${PROJECT_NAME}
        EXPORT ${PROJECT_NAME}
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(DIRECTORY include/DUtils DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/${PROJECT_NAME})
install(DIRECTORY include/DUtilsCV DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/${PROJECT_NAME})
install(DIRECTORY include/DVision DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/${PROJECT_NAME})

install(EXPORT ${PROJECT_NAME}
        FILE ${PROJECT_NAME}Target.cmake
        NAMESPACE ${PROJECT_NAME}::
        DESTINATION lib/cmake/${PROJECT_NAME})

write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY AnyNewerVersion)

configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/src/${PROJECT_NAME}Config.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake"
    INSTALL_DESTINATION lib/cmake/${PROJECT_NAME})

install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake"
    DESTINATION lib/cmake/${PROJECT_NAME})

export(EXPORT ${PROJECT_NAME}
       FILE "${CMAKE_CURRENT_BINARY_DIR}/cmake/${PROJECT_NAME}Target.cmake")
