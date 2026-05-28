cmake_minimum_required(VERSION 3.10)

project(print)

set(PRINT_VERSION_MAJOR 0)
set(PRINT_VERSION_MINOR 2)
set(PRINT_VERSION_PATCH 0)
set(PRINT_VERSION_TWEAK 0)
set(PRINT_VERSION
  ${PRINT_VERSION_MAJOR}.${PRINT_VERSION_MINOR}.${PRINT_VERSION_PATCH}.${PRINT_VERSION_TWEAK})
set(PRINT_VERSION_STRING "v${PRINT_VERSION}")

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include_directories(${CMAKE_CURRENT_SOURCE_DIR}/include)

# Базовая библиотека из основной части лабы
add_library(print STATIC ${CMAKE_CURRENT_SOURCE_DIR}/sources/print.cpp)

# Домашка: библиотеки solver / formatter / formatter_ex
add_library(formatter STATIC ${CMAKE_CURRENT_SOURCE_DIR}/sources/formatter.cpp)
add_library(formatter_ex STATIC ${CMAKE_CURRENT_SOURCE_DIR}/sources/formatter_ex.cpp)
target_link_libraries(formatter_ex formatter)
add_library(solver_lib STATIC ${CMAKE_CURRENT_SOURCE_DIR}/sources/solver.cpp)

# Примеры (как было)
add_executable(example1 ${CMAKE_CURRENT_SOURCE_DIR}/examples/example1.cpp)
add_executable(example2 ${CMAKE_CURRENT_SOURCE_DIR}/examples/example2.cpp)
target_link_libraries(example1 print)
target_link_libraries(example2 print)

# Домашка: приложение solver
add_executable(solver ${CMAKE_CURRENT_SOURCE_DIR}/apps/solver.cpp)
target_link_libraries(solver formatter_ex solver_lib)

install(TARGETS print formatter formatter_ex solver_lib
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
)

install(TARGETS example1 example2 solver
    RUNTIME DESTINATION bin
)

install(FILES
    include/print.hpp
    include/formatter.h
    include/formatter_ex.h
    include/solver.h
    DESTINATION include
)

include(CPackConfig.cmake)
