# This file is part of the TrinityCore Project. See AUTHORS file for Copyright information
#
# This file is free software; as a special exception the author gives
# unlimited permission to copy and/or distribute it, with or without
# modifications, as long as this notice is preserved.

# Dungeon Ascension and its extensions, each with its own switch
add_subdirectory(DungeonAscension)
add_subdirectory(DungeonAscensionLoot)
add_subdirectory(DungeonAscensionLevel60)
add_subdirectory(DungeonAscensionMounts)

if(NOT BUILD_DUNGEON_ASCENSION)
  return()
endif()

# Unit tests of the rules: target dungeon-ascension-tests
if(BUILD_TESTING)
  add_executable(dungeon-ascension-tests tests/DungeonAscensionLevel60Rules.cpp
    tests/DungeonAscensionLootRules.cpp
    tests/DungeonAscensionMountRules.cpp
    tests/DungeonAscensionRules.cpp)
  target_include_directories(dungeon-ascension-tests PRIVATE ${CMAKE_CURRENT_SOURCE_DIR} ${CMAKE_SOURCE_DIR}/tests)
  target_link_libraries(dungeon-ascension-tests PRIVATE trinity-core-interface game-interface Catch2::Catch2WithMain)
  set_target_properties(dungeon-ascension-tests PROPERTIES FOLDER "tests")
endif()
