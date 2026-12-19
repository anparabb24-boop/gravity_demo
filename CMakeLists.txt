cmake_minimum_required(VERSION 3.10)
project(PhysicsSim)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

find_package(glfw3 REQUIRED)
find_package(glm REQUIRED)

set(GLAD_SRC src/glad/src/glad.c)
set(GLAD_INC src/glad/include)

add_executable(PhysicsSim src/main.cpp ${GLAD_SRC})
target_include_directories(PhysicsSim PRIVATE ${GLAD_INC})
target_link_libraries(PhysicsSim PRIVATE glfw glm::glm "-framework OpenGL")

add_executable(Demo demo.cpp ${GLAD_SRC})
target_include_directories(Demo PRIVATE ${GLAD_INC})
target_link_libraries(Demo PRIVATE glfw glm::glm "-framework OpenGL")

add_executable(GravitySim gravity.cpp ${GLAD_SRC})
target_include_directories(GravitySim PRIVATE ${GLAD_INC})
target_link_libraries(GravitySim PRIVATE glfw glm::glm "-framework OpenGL")

add_executable(PlanetSim planet.cpp ${GLAD_SRC})
target_include_directories(PlanetSim PRIVATE ${GLAD_INC})
target_link_libraries(PlanetSim PRIVATE glfw glm::glm "-framework OpenGL")
