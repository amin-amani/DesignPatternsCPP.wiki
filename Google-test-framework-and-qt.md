# Google test framework and qt 
your project structure shuld be like below:
```
$ tree -L 2 ExampleProject/
ExampleProject/
|-- build/
|-- CMakeLists.txt
|-- lib/
|   `-- googletest 
|-- src/
|   |-- CMakeLists.txt
|   |-- Formula.cpp
|   |-- Formula.h
|   `-- main.cpp
`-- tst/
    |-- CMakeLists.txt
    |-- Formula-test.cpp
    `-- main.cpp
```
### Install cmake & googletest

I assume you already have your compiler installed and working. Installing cmake can be done with the package manager on Ubuntu:

```
apt-get install cmake
```
On Windows, you can use MinGW or cygwin to install your development tools including CMake. Clion offers a nice GUI for that.

Googletest is available as a git repository which you can clone and then copy into your project. You could go all fancy with CMake 

scripts to download it if it's not already in your project, but since you can clone once and copy later on I choose not to automate 

it. Clone the repository into lib folder:

```
git clone https://github.com/google/googletest/
```
gtest comes with a CMakeLists.txt so integrating it in your project is easy.

ref:
[https://raymii.org/s/tutorials/Cpp_project_setup_with_cmake_and_unit_tests.html](https://raymii.org/s/tutorials/Cpp_project_setup_with_cmake_and_unit_tests.html)