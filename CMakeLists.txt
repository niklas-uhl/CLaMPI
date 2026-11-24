# katric branch: CLaMPI as a static library target for LCC (katric's competitor adapter), instead of autotools.
cmake_minimum_required(VERSION 3.15)
project(clampi LANGUAGES C)

option(CLAMPI_ADAPTIVE "Adaptive scheme (configure --enable-adaptive, as the README prescribes on x86)" ON)

find_package(MPI REQUIRED COMPONENTS C)

add_library(clampi STATIC
  src/clampi.c src/clampi_adaptive.c src/clampi_get.c src/clampi_invalidate.c src/clampi_win.c
  src/clampi_win_flush.c src/clampi_win_free.c src/utils.c src/AVL/AvlTree.c)
add_library(clampi::clampi ALIAS clampi)
target_include_directories(clampi PUBLIC ${CMAKE_CURRENT_LIST_DIR}/src)
target_link_libraries(clampi PUBLIC MPI::MPI_C PRIVATE m)
target_compile_definitions(clampi PRIVATE CLAMPI_NO_CONFIG_H)
if(CLAMPI_ADAPTIVE)
  # configure.ac: --enable-adaptive defines both
  target_compile_definitions(clampi PRIVATE CL_ADAPTIVE=1 CL_STATS=1)
endif()
set_target_properties(clampi PROPERTIES POSITION_INDEPENDENT_CODE ON C_STANDARD 99)
