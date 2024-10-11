add_executable(all_tests
    bag/test_bag.cpp
    board/test_board_impl.cpp
    brick/test_bag.cpp
    brick/test_brick.cpp
    cube/test_cube.cpp
    game/test_game_impl.cpp
    score_counter/test_score_counter_impl.cpp
    ui/render/container/test_container.cpp
    ui/render/cubes/test_cubes.cpp
    ui/render/progress_bar/test_progress_bar.cpp
    vector2/test_vector2.cpp
)

target_link_libraries(all_tests
    PRIVATE
        TETRIS_V2
        -lgtest
        -lgtest_main
        -lpthread
)

include(GoogleTest)
gtest_discover_tests(all_tests)