---
date: 2026-11-26
tags:
  - cpp
  - cmake
  - cxxopts
---
cxxopts是一个轻量级的、仅头文件的c++命令行选项解析库，核心作用是帮你处理程序启动的时候传入的各种命令行参数，比如 `--help`、`-f file.txt` 或 `--count=5` 这类 GNU 风格的选项。

对于解析命令行参数，提供了一套简洁的API，能让你定义程序支持哪些选项比如说短选项-d 长选项--debug，并且自动将argv里的字符串解析成你制定的类型，比如说int std::string std::vector等。

你只需在定义选项时附上描述，cxxopts 就能自动生成格式规整的 `--help` 输出，省去手动拼接帮助文本的麻烦。

下面是一个能直接运行的 cxxopts 示例，涵盖短选项、长选项、默认值、向量参数和自动帮助信息。


```cpp
#include <cxxopts.hpp>
#include <iostream>
#include <string>
#include <vector>

int main(int argc, char* argv[]) {
    try {
        cxxopts::Options options("myapp", "一个演示 cxxopts 用法的示例程序");

        options.add_options()
            ("h,help", "显示帮助信息")
            ("n,name", "你的名字", cxxopts::value<std::string>()->default_value("世界"))
            ("c,count", "重复次数", cxxopts::value<int>()->default_value("1"))
            ("v,verbose", "输出详细信息")
            ("f,files", "输入文件列表", cxxopts::value<std::vector<std::string>>())
            ("d,debug", "启用调试模式", cxxopts::value<bool>()->default_value("false"));

        auto result = options.parse(argc, argv);

        if (result.count("help")) {
            std::cout << options.help() << std::endl;
            return 0;
        }

        std::string name = result["name"].as<std::string>();
        int count = result["count"].as<int>();
        bool verbose = result.count("verbose") > 0;

        for (int i = 0; i < count; ++i) {
            std::cout << "你好，" << name << "！" << std::endl;
        }

        if (verbose) {
            std::cout << "[详细] 重复次数: " << count << std::endl;
        }

        if (result.count("files")) {
            auto files = result["files"].as<std::vector<std::string>>();
            std::cout << "输入文件:" << std::endl;
            for (const auto& f : files) {
                std::cout << "  - " << f << std::endl;
            }
        }

        bool debug = result["debug"].as<bool>();
        if (debug) {
            std::cout << "[调试] 参数解析完成" << std::endl;
        }

    } catch (const cxxopts::exceptions::exception& e) {
        std::cerr << "参数错误: " << e.what() << std::endl;
        return 1;
    }

    return 0;
}
```

- **`add_options()` 链式调用**：每个选项的格式是 `"短名,长名"`，后面跟描述和可选的 `cxxopts::value<T>()`。不写 `value<T>()` 时默认是布尔开关。
    
- **`default_value()`**：给选项设默认值，`result["name"].as<std::string>()` 在用户没传时也能拿到默认值。
    
- **`result.count("xxx")`**：判断某个选项是否被用户显式指定过。对于布尔开关，常用 `count() > 0` 来判断是否开启。
    
- **`std::vector<std::string>`**：同一选项重复出现（如 `-f a.txt -f b.txt`）会自动收集成向量。
    
- **异常处理**：参数格式错误（如给 `--count` 传了非数字）会抛 `cxxopts::exceptions::exception`，捕获后输出友好提示。
    
- **`options.help()`**：自动根据你注册的选项生成格式化的帮助文本，省去手写 usage 的麻烦。