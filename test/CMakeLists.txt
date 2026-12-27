add_executable(run_tests
        run_tests.cc
        container_convert_tests.cc
)

target_link_libraries(run_tests
        gtest
        gtest_main
)
include(GoogleTest)
gtest_discover_tests(run_tests)