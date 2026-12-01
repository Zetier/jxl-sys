cmake_minimum_required(VERSION 3.16)
project(jxl_sys LANGUAGES C CXX)

add_subdirectory(../libjxl libjxl)

# The Highway utility reports SIMD targets at build time.
if(TARGET hwy_list_targets)
  set_property(TARGET hwy_list_targets PROPERTY EXCLUDE_FROM_ALL TRUE)
endif()
