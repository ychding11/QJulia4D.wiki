Welcome to the QJulia4D wiki!
## Use CMake to Build
It depends on D3D11. I hard coded a cmake module "FindDirectX.cmake" to find installed D3D11 lib. If found, variables `DirectX_D3D11_INCLUDE_DIR AND DirectX_D3D11_LIBRARY AND DirectX_D3D11_COMPILER` are available and can be used in CMakeLists.txt.
- [cmake modules](https://cmake.org/cmake/help/v3.0/manual/cmake-modules.7.html)
- [Write your own **cmake module**](https://gitlab.kitware.com/cmake/community/wikis/doc/tutorials/How-To-Find-Libraries)
  - See [FindDirectX.cmake]()  in source code for details about creating custom module.
  - Set **Custom Module Path** `set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}/")`