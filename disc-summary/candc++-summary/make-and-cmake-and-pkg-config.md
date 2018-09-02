# Make

# CMake

# pkg-config

设置 find\_package 的路径，在SHELL环境中设置似乎不起作用。

```
set(CMAKE_PREFIX_PATH "/usr/local/opencv3/shape/OpenCV")
# 查找指定的opencv版本,如果只查找到OpenCV2，则会报错
find_package(OpenCV 3 REQUIRED)
```



