cmake_minimum_required(VERSION 3.15)
project(grabber)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# vcpkg 툴체인 강제 로드 (이 부분이 핵심이야)
if(DEFINED ENV{VCPKG_ROOT} AND NOT DEFINED CMAKE_TOOLCHAIN_FILE)
  set(CMAKE_TOOLCHAIN_FILE "$ENV{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake" CACHE STRING "")
endif()

# nlohmann_json 패키지 찾기
find_package(nlohmann_json CONFIG REQUIRED)

add_executable(grabber main.cpp)

# 링크 라이브러리 추가 (Windows 소켓, 암호화 등)
target_link_libraries(grabber PRIVATE 
    nlohmann_json::nlohmann_json
    winhttp
    iphlpapi
    ws2_32
    crypt32
    shell32
    ole32
)
