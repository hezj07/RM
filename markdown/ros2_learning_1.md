前言

重学ros2,这次势必要拿回属于我的一切

# cmake编译

**cmake通过调用CMakeLists.txt直接生成Makefile**

我去，这个嘎嘎省事，我第一次学了个什么，竟然没看懂

## 原理与优势

**cmake通过调用CMakeLists.txt直接生成Makefile**

方便，不用make一样，重复写文件
只需要提前写好配置文件

## 自动找库

这也是小河在学习过程中遇到的问题，我的版本是jazzy，而小鱼是humble，所以很多文件需要自己去找，结合ai我写了一种自动寻路

```c++
cmake_minimum_required(VERSION 3.22)

project(first_node)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)

# add_executable - 生成first_node可执行文件
add_executable(first_node ../first_node.cpp)

ament_target_dependencies(first_node rclcpp)

```

这样就好了hhhh，但是以后因为版本问题，可能会很崩溃hhh


# python 编译

```bash
python3 py文件
#包括编译和运行

```
