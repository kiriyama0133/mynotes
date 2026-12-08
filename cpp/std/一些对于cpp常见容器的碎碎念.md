---
date: 2026-10-26
tags:
  - cpp
  - cmake
  - std
  - stl
---
个人认为对于一些常见容器，非常具有记录的必要，因此创建了这个笔记用于记录一些我们在实际开发中可能会遇到的问题，这样让我们多少对于一些常见容器有更深的了解。

## 哈希容器

std::unordered_map 是cpp里的标准的哈希表容器，能够提供平均O1的查找、插入、删除。本质是桶数据+链表/节点的开放寻址或链地址法实现，标准只规定了接口和行为，不规定具体实现。

模板参数的完整形式：

```cpp
template<
    class Key,
    class T,
    class Hash = std::hash<Key>,
    class KeyEqual = std::equal_to<Key>,
    class Allocator = std::allocator<std::pair<const Key, T>>
> class unordered_map;
```

我们一般只会用到前面两个参数，后面几个不会用到，但是我们可以在模板里扩展其功能。

```cpp
  const std::unordered_map<std::string, greeter::LanguageCode> languages{
      {"en", greeter::LanguageCode::EN},
      {"de", greeter::LanguageCode::DE},
      {"es", greeter::LanguageCode::ES},
      {"fr", greeter::LanguageCode::FR},
  };
```

`unordered_map` 的五个模板参数就是五个扩展点，每一个都可以用自定义类型替换。

自定义hash是Hash模板参数，当`Key` 是自定义类型，或标准 `std::hash` 不满足需求时，传入自己的哈希函数对象。

```cpp
struct Point { int x, y; };

struct PointHash {
    std::size_t operator()(const Point& p) const {
        return std::hash<int>{}(p.x) ^ (std::hash<int>{}(p.y) << 1);
    }
};

struct PointEqual {
    bool operator()(const Point& a, const Point& b) const {
        return a.x == b.x && a.y == b.y;
    }
};

std::unordered_map<Point, std::string, PointHash, PointEqual> map;
```

还能特化std::hash来让自定义类型直接可用，而不需要修改容器模板参数：

```cpp
namespace std {
template<> struct hash<Point> {
    size_t operator()(const Point& p) const noexcept {
        return hash<int>{}(p.x) ^ (hash<int>{}(p.y) << 1);
    }
};
}
// 之后 std::unordered_map<Point, std::string> 直接可用（仍需 operator==）
```

这段代码定义一个哈希函数对象，专门用来计算Point类型对象的哈希值，供 `std::unordered_map` / `std::unordered_set` 使用。

`std::unordered_map` 默认用 `std::hash<Key>` 计算键的哈希值，我们使用了显式特化的语法标记，它的作用是让编译器对于某个模板的某一个具体类型参数。

如果需要通用的话，就使用：

```cpp
// 通用模板
template<typename T>
struct MyHash {
    std::size_t operator()(const T& v) const { /* 通用逻辑 */ }
};

// 显式特化：当 T = Point 时，使用这个版本
template<>
struct MyHash<Point> {
    std::size_t operator()(const Point& p) const { /* 专门为 Point 写的逻辑 */ }
};
```

哈希冲突的时候，容器需要判断两个key是否真的相等，默认使用`std::equal_to<Key>`，即 `operator==`，可以替换为忽略大小写的比较，按照id比较等：

```cpp
struct CaseInsensitiveEqual {
    bool operator()(const std::string& a, const std::string& b) const {
        return std::equal(a.begin(), a.end(), b.begin(), b.end(),
            [](char x, char y) { return std::tolower(x) == std::tolower(y); });
    }
};
// 配合对应的 CaseInsensitiveHash 使用
```

这两种方法可以让`unordered_map` 正常工作，但它们的作用范围、侵入性和适用场景有本质区别，我们上面实现的是外部函数对象的方式，和直接在strcut里重载运算符是两种不同的设计取向。

哈希和相等逻辑**定义在 `Point` 之外**，作为独立类型存在。`Point` 本身保持“纯数据”身份，不承担任何容器相关的语义。

但是使用的时候必须要显示传递给容器：

```cpp
std::unordered_map<Point, Value, PointHash, PointEqual> map;
```

而运算符重载写起来更简洁，相等的语义内嵌在了Point自身，哈希通过特化std::hash注册进标准库，使用的时候直接写：

```cpp
std::unordered_map<Point, Value> map;  // 无需额外模板参数
```

对比起来说，外部对象的办法是零侵入的，Point可以是一个纯粹的聚合类型，甚至可以是来自第三方的库，我们不需要修改它一行代码，运算符重载方式要求你修改 `Point` 的定义（加 `operator==`），并特化 `std::hash`，对类型本身有侵入。

运算符重载 + `std::hash` 特化后，`Point` 在**所有**使用默认哈希/相等的地方都能直接工作，包括 `unordered_set<Point>`、其他容器、以及别人写的代码。外部函数对象只在你显式传入它的容器里生效，换个容器或换个文件就得再传一次。

这种把行为从类型里抽离出来的作为独立课题还的思想叫做策略模式和泛型编程的交叉，在开发里面的频率很高。

我们常用的算法比如说排序，就有三个参数，`std::sort(begin, end, comp)` 的第三个参数就是策略对象，换成不同比较器就改变排序语义。

我们来编写一个简单的比较器：

```cpp
// compare L2 norm of two points
struct PointCompare {
    bool operator()(const Point& a, const Point& b) const {
        int da = a.x*a.x + a.y*a.y;
        int db = b.x*b.x + b.y*b.y;
        if (da != db) return da < db;
        if (a.x != b.x) return a.x < b.x;
        return a.y < b.y;
}
};
```

## 针对自定义结构体的fmt特化

就像刚才我们定义的Point一样，我们想要去打印出来它对应的值，我们当然可以直接用模板实现cout的特化，但是呢，fmt才是我们经常使用的字符输出的组件，因此我们可以通过fmt来特化输出格式。

官方给我们的建议是直接特化 `fmt::formatter<Point>` 模板，这是 fmt 官方推荐的方式，通过继承已有的 `formatter<string_view>`，你可以自动获得对齐、宽度等标准格式说明符的支持，只需实现 `format` 方法即可。

>注意，应该在fmt的命名域内特化


```cpp
#include <fmt/format.h>

// 特化必须定义在 fmt 命名空间内
template <>
struct fmt::formatter<PointNamespace::Point> : formatter<string_view> {
    // parse 方法继承自 formatter<string_view>，无需重写
    auto format(const PointNamespace::Point& p, format_context& ctx) const
        -> format_context::iterator {
        return fmt::format_to(ctx.out(), "({}, {})", p.x, p.y);
    }
};
```

如果只是把Point简单地当作字符串输出，不需要复杂格式的字符解析，可以用 `format_as` 更省事。它必须定义在**与 `Point` 相同的命名空间**里：

```cpp
namespace PointNamespace {
    auto format_as(const Point& p) {
        return fmt::format("({}, {})", p.x, p.y);
    }
}
```

这样 `fmt::print("{}", p)` 也能直接工作。但注意：**不要同时提供 `format_as` 和 `formatter` 特化**，两者只能选其一。

之所以要继承 `formatter<string_view>` 的核心目的，是为了直接复用fmt已经为字符串类型写好了的、完整的格式说明符解析逻辑，可以让我们不必为了支持`{:>10}` 这类对齐、宽度控制而自己从头实现一遍解析器。

像我们上面写的特化方法只需要实现format方法，parse方法完全不用管，因为它继承自 `formatter<string_view>`，而 `string_view` 的格式化器已经实现了完整的 `parse`，能识别所有标准的字符串格式说明符。

别人写 `fmt::format("{:>10}", point)` 时，`formatter<Point>` 会自动用继承来的 `parse` 解析 `>10`（右对齐、宽度 10），然后把解析结果传给你的 `format` 方法去输出。

而且有没有发现这个方法要接受一个上下文，返回一个迭代器。因为上下文是fmt库以及c++20在格式化过程中用来传递状态和输出位置的上下文对象，而format方法必须返回迭代器，因为需要告诉调用方写到哪里了，以便后续内容可以从正确位置继续写入。

`format_context` 是 `basic_format_context` 的一个类型别名，专门用于 `char` 类型的格式化输出。本身携带输出迭代器，指向最终结果，比如std::string的当前位置，通过ctx.out()获取；还有格
式化参数，如果格式字符串引用了其他类型比如 `{0}` 或 `{1}`，可以通过 `ctx.arg(n)` 访问它们。

## 高性能地使用vector

在高性能场景下，默认应该直接存储结构体本身而不是指针，只有在少数且无法回避的硬需求下，我们才会考虑指针。

核心原因是cpu缓存的局部性原理，`td::vector` 的元素在内存中是连续存放的，当你顺序遍历时，CPU 的硬件预取器能高效地把整块数据拉进缓存，后续访问几乎都是缓存命中。

如果你存放的是指针，哪怕是智能指针，vector里连续的也只是8字节地址，每次解引用的时候访问真正的对象时候，对象本身很可能是散落在了堆内存的不同位置，导致cpu频率停下等待内存，出现所谓的指针追逐开销，有实测数据显示，在顺序遍历轻量结构体时，连续存储比指针存储快 **3.5 到 5 倍**；另一项针对复杂对象的测试中，`vector<Object>` 也比 `vector<Object*>` 快约 **6.4%**。[文档](https://stackoverflow.com/questions/22703663/c-performance-of-vector-of-pointer-to-objects-vs-performance-of-objects/22704000#22704000#1)[](https://github.com/Knguyen-dev/TCP-Chat-Server/wiki/Performance-&-Benchmarks#1)

因此，对于小对象、POD类型，或者遍历访问是核心操作的场景下，直接存储值就是更优的选择。

当然指针存储不是完全不能用，但通常是为了即觉功能性问题，或者规避可量化的性能瓶颈。

比如说多态存储，容器里要放同一个基类的不同派生类对象，你直接存储值就会发生对象切片（裁切？），派生类的数据和虚函数表会丢失，属于功能性错误，只能用指针。

或者是你的地址稳定性有要求，业务代码持有指向容器内元素的指针或者引用，并且要求这些指针在vector扩容、插入、删除之后依然有效。vector扩容会移动元素地址，而堆上对象的地址不会变。

我们在实际的开发里需要有个性能的权衡，对象如果非常大，移动的成本变得很大的时候，比如说sizeof超过128字节，且移动构造函数不是平凡实现的时候，指针存储的综合开销更能更低，如果对象是平凡可移动的比如纯POD，哪怕很大，直接存储的缓存收益依然覆盖拷贝成本。

对于我来说，我在开发ui组件库的时候，会使用vector存储一个组件的子组件数组，`vector<unique_ptr<Widget>>`在 UI 开发中很常见，主要是为了地址稳定性，子组件的地址不会因为父容器vector扩容而改变，这对依赖指针或引用相互引用的 UI 树至关重要。但在高性能场景下，这种写法确实会带来**缓存不友好**和**指针追逐**的开销。

如果我们考虑组件类型集合是固定的，可以使用std::variant值存储，比如按钮、标签、输入框等固定几种，这是最直接的优化路径。把 `vector<unique_ptr<Widget>>` 换成 `vector<std::variant<Button, Label, InputField, ...>>`。这样每个子组件**直接内联存储在 vector 的连续内存中**，遍历绘制时 CPU 缓存命中率会显著提升，同时消除了每个元素一次堆分配的开销。

### variant优化

variant听起来有点像所谓的基类的意思的了，在容纳多种类型，统一处理这个方向上有点类似i。但是机制和继承组合这一套不一样，你有一个容器，里面可以放`Button`、`Label`、`InputField` 等不同类型，你希望用统一的方式遍历它们、对每种类型做不同处理。

这个金额我们用`Widget*` 基类指针遍历子组件、通过虚函数分派，在**使用意图**上是一样的。

只是继承+虚函数是运行时的，`idget*` 指向的对象具体是什么类型，编译期不知道，运行时通过虚表查找决定调用哪个 `draw()`。

variant是编译器封闭的，`ariant<Button, Label, InputField>` 的类型集合在**编译期就固定了**。它内部有一块足够大的存储（大小等于最大成员，加上一个判别索引），同一时刻只持有其中一种类型。

>但是确实可能比体积大，因为存放智能指针的vector里每个元素8字节，对象在堆上，如果最大组件是200字节，那么vector里每个元素多占200字节。

多态行为通过`std::visit` 配合一个 visitor 来实现，visitor 内部对不同类型的组件做不同处理。

我们确实花了太多的时间来记录variant了，但是这个应该是值的的，这个确实在优化上挺重要的。

visitor是配合variant使用的可调用对象，作用是给定一个variant，可以根据当前实际持有的类型，执行对应的处理逻辑，标准库提供`std::visit(visitor, variant)` 来完成这个分派。最直观的写法就是重载了operator()的struct，或者用c++17的overloaded技巧把多个lambda组合成一个visitor：

```cpp
// 组合多个 lambda，每个处理一种类型
template<class... Ts> struct overloaded : Ts... { using Ts::operator()...; };
template<class... Ts> overloaded(Ts...) -> overloaded<Ts...>;

std::visit(overloaded{
    [](const Button& b)      { /* 绘制按钮 */ },
    [](const Label& l)       { /* 绘制标签 */ },
    [](const InputField& f)  { /* 绘制输入框 */ }
}, component);
```

visit会读取variant内部的判别标签，在编译期生成一个switch式的分派，跳转到对应的lambda执行，这和虚函数调用在效果上是相似的，但是机制不同，因为虚函数是运行时再去查虚表，有间接跳转开销，但是类型集合开放。visit的分派逻辑在编译器生成，通常是可以吃到编译器的优化的，可以优化成跳转表甚至内联，没有虚表查找开销，但是类型集合封闭。

visitor还有一个特性，它会强制你处理所有类型，如果你的variant有三种类型，但是visitor只写两种`operator()`，编译会直接报错。

代价是：`variant` 的大小等于最大成员的大小，如果某个组件类型特别大，会浪费一些空间。新增组件类型需要修改 variant 的类型列表和所有 visitor，扩展性不如继承体系灵活，如果控件类型相对固定的化，这个代价还是值得。

如果需要保留多态和地址稳定性，可以用对象池管理指针，如果你需要动态增删组件、且组件类型是开放的，可以随时派生新的Widget，那么`unique_ptr` 的间接层无法完全消除，但可以优化**分配开销**。

### 平凡可移动

这里解释一下，平凡实现等表达指的是c++移动语义在底层实现上的两种不同方式，平凡可移动是最高档次，编译器可以直接用内存拷贝类似memcpy来完成移动。而移动构造函数不是平凡实现，意味着编译器不能直接拷贝，而是得调用我们成员实现的移动逻辑。

平凡在c++是一个有着严格定义的术语，核心意思是这个操作的行为简单到编译器可以完全用底层内存操作来替代，而不产生任何语义上的副作用。


