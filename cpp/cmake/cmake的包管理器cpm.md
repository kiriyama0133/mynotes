---
date: 2026-11-26
tags:
  - cpp
  - cmake
  - cpm
---
CPMAddPackage是cpm.cmake，cmake包管理器提供的一个函数，用于在cmake配置阶段自动下载，配置和引入第三方依赖，是cmake生态里的一个轻量级包安装器。

我们看下面这段代码：

```cmake
CPMAddPackage(
  GITHUB_REPOSITORY jarro2783/cxxopts   # 从 GitHub 的 jarro2783/cxxopts 仓库获取
  VERSION 3.3.1                          # 指定版本为 3.3.1
  OPTIONS "CXXOPTS_BUILD_EXAMPLES NO"    # 不编译 cxxopts 的示例程序
          "CXXOPTS_BUILD_TESTS NO"       # 不编译 cxxopts 的测试
          "CXXOPTS_ENABLE_INSTALL YES"   # 启用 cxxopts 的安装规则
)
```

执行之后，cpm会自动把cxxopts源码下载到我们的构建目录里，然后add_subdirectory进来，让它成为我们的项目构建的一部分，我们就可以直接在`target_link_libraries` 里直接链接 `cxxopts::cxxopts` 这个目标来使用它。[文档](https://raw.githubusercontent.com/00mjk/CPM.cmake/refs/heads/master/README.md#1) 

它在ModenCppStarter脚手架项目里被使用，至于威慑每年采用了CPM是为了免去手动管理依赖的麻烦，传统方式需要先clone再去add_subdirectory，要么得依赖系统预装的库（`find_package`）。CPM 把“下载 + 配置 + 引入”这三步合为一行声明，版本也锁定在 CMake 文件里，项目克隆下来直接配置就能构建，不需要额外操作。

CPM和CMake FetchContent的关系是封装与底层，CPM.camke本质是对CMake原声的FetchContent模块的一层轻量级封装，没有重新实现一套下载机制，只是在这个基础上增加了版本控制、缓存、更简洁的API等实用功能。

你调用 `CPMAddPackage(...)` 时，CPM 内部最终会调用 FetchContent 的机制（如 `FetchContent_Declare` 和 `FetchContent_MakeAvailable`）来完成实际的下载与配置工作。

除此以外，他还可以把当前项目的对应位置的文件夹当作包处理，通过CPM机制引入当前的构建：

```cmake
CPMAddPackage(NAME Greeter SOURCE_DIR ${CMAKE_CURRENT_LIST_DIR}/..)
```

它通常出现在 `standalone/` 或 `test/` 这类子项目的 `CMakeLists.txt` 里，用来“消费”主库本身。这行 `CPMAddPackage` 的核心作用是：**把当前项目的根目录（`..`，相对于当前 `CMakeLists.txt` 所在位置）作为一个名为 `Greeter` 的包，通过 CPM 机制引入到当前构建中**。

