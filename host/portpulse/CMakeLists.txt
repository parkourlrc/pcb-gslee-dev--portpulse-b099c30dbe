add_executable(portpulse portpulse.c)
target_compile_features(portpulse PRIVATE c_std_11)

if (MSVC)
    target_compile_options(portpulse PRIVATE /W4)
else()
    target_compile_options(portpulse PRIVATE -Wall -Wextra -Wpedantic)
endif()

if (WIN32)
    target_link_libraries(portpulse PRIVATE setupapi)
else()
    target_link_libraries(portpulse PRIVATE m)
endif()
