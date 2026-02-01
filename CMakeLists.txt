cmake_minimum_required(VERSION 3.10)

set(CMAKE_C_STANDARD 11)

if(MSVC)
  add_compile_options(/W4)
else()
  add_compile_options(-Wall -Wextra)
endif()

add_executable(Fue-Fu src/main.c)