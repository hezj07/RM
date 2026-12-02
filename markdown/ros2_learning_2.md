# node

单独的模块化功能

## 节点的交互

四种通信方式：
- 话题 topic
- 服务 services
- 动作 action
- 参数 parameters


![通信图](/home/hzj/图片/ros2通信.png)

## 节点的运行

```bash 
ros2 run package_name executable_name
# 运行什么包下什么节点
```

## 节点的查询

CLI：Command-Line Interface
GUI：Graphical User Interface

常用cli
```bash
ros2 node list

#节点信息
ros2 node info node_name

#重映射节点名称
ros2 run turtlesim turtlesim_node --ros-args --remap __node:=my_turtle
#运行节点时，设置参数

ros2 run example_parameters_rclcpp parameters_basic --ros-args -p rcl_log_level:=10

```

# 工作空间

包含若干功能包的目录，文件下包含src

# 功能包

_存放节点的地方_
## 分类
编译方式
- ament_python 
- cmake 
- ament_cmake

## 获取
### 直接安装

```bash
sudo apt install ros<verison>-package_ name
```
### 手动编译


### 相关指令
```bash
create
executable
list
prefix
xml

# 创建功能包
ros2 pkg create <package-name> --build-type {编译方式} --dependencies <依赖名字>

# 列出可执行文件
ros2 pkg executables （功能包名字）

# 列出功能包
ros2 pkg list 

#某个包路径的前缀
 ros2 pkg prefix <pakage_name>
#查看共能包信息
ros2 pkg xml turtlesim 


```
