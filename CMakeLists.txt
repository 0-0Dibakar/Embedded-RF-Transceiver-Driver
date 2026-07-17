cmake_minimum_required(VERSION 3.16)
project(EmbeddedRFDriver VERSION 1.0 LANGUAGES C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})

add_library(rf_driver_lib STATIC
    src/spi.c
    src/registers.c
    src/interrupt.c
    src/calibration.c
    src/rf_driver.c
    src/logger.c
    src/utils.c
)

target_include_directories(rf_driver_lib PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_compile_options(rf_driver_lib PRIVATE -Wall -Wextra -Wpedantic)

add_executable(EmbeddedRFDriver src/main.c)
target_link_libraries(EmbeddedRFDriver PRIVATE rf_driver_lib)
target_compile_options(EmbeddedRFDriver PRIVATE -Wall -Wextra -Wpedantic)

enable_testing()

add_executable(test_spi tests/test_spi.c)
target_link_libraries(test_spi PRIVATE rf_driver_lib)
add_test(NAME test_spi COMMAND test_spi)

add_executable(test_driver tests/test_driver.c)
target_link_libraries(test_driver PRIVATE rf_driver_lib)
add_test(NAME test_driver COMMAND test_driver)

add_executable(test_registers tests/test_registers.c)
target_link_libraries(test_registers PRIVATE rf_driver_lib)
add_test(NAME test_registers COMMAND test_registers)

add_executable(test_calibration tests/test_calibration.c)
target_link_libraries(test_calibration PRIVATE rf_driver_lib)
add_test(NAME test_calibration COMMAND test_calibration)

add_executable(test_interrupt tests/test_interrupt.c)
target_link_libraries(test_interrupt PRIVATE rf_driver_lib)
add_test(NAME test_interrupt COMMAND test_interrupt)
