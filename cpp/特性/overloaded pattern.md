---
date: 2026-12-02
tags:
  - cpp
  - overloaded
---
这个是C++17里的一个经典技巧，叫 **overloaded**（也叫 overload pattern）。它的作用是：**把多个 lambda（或函数对象）组合成一个单一的函数对象，这个组合对象对所有 lambda 的参数类型都有对应的 `operator()` 重载**。配合 `std::visit` 使用，就能写出“一个 visitor 处理 variant 所有类型”的简洁代码。

下面放一段实例代码：


```cpp
struct Point {
    int x;
    int y;
};

struct Point3D {
    int x;
    int y;
    int z;
};

using PointVariant = std::variant<Point, Point3D>;

template <class... Ts> struct overloaded : Ts... { using Ts::operator()...; };
template <class... Ts> overloaded(Ts...) -> overloaded<Ts...>;
extern auto printVisitor = overloaded {
    [](const Point& p) { return fmt::format("({}, {})", p.x, p.y); },
    [](const Point3D& p) { return fmt::format("({}, {}, {})", p.x, p.y, p.z); },
};

```

从模板那里开始看，第一行是类模板的定义和继承：

```cpp
template <class... Ts>
struct overloaded : Ts... {
    using Ts::operator()...;
};
```

`template <class... Ts>` 是可变参数模板。意思就是模板数量不固定，Ts是一个模板参数包装，可以接受任意数量、任意类型的模板参数，`overloaded<Lambda1, Lambda2, Lambda3>` 会让 `Ts` 展开为 `{Lambda1, Lambda2, Lambda3}`。

`struct overloaded : Ts...`  是基类包展开，`Ts...` 在基类列表里展开，意思是 `overloaded` **同时继承自 `Ts` 里的每一个类型**。

```cpp
overloaded<Lambda1, Lambda2, Lambda3>
// 等价于
struct overloaded : Lambda1, Lambda2, Lambda3 { ... };
```

每个lambda都是一个有唯一类型的类，lambda表达式的类型是编译器生成的匿名类，所以继承它们就是继承了它们各自的`operator()`。

`using Ts::operator()...;`，这里看上去又是展开的样子。确实，这是using声明包展开，派生类会隐藏基类的同名函数，如果你继承了两个基类，都有各自的`operator()`，那么在派生类里直接调用 `obj(args)` 时，编译器会因为“名字查找找到多个基类的 `operator()` 但不确定用哪个”而报歧义错误，或者只看到某一个。

`using Ts::operator()...;` 把每个基类的 `operator()` **全部引入到派生类的作用域**，让它们处于同一层，形成**重载集合**，展开后等价于：

```cpp
using Lambda1::operator();
using Lambda2::operator();
using Lambda3::operator();
```

这样，`overloaded` 对象被调用时，编译器会像处理普通重载函数一样，根据实参类型在所有引入的 `operator()` 里选最匹配的那个。

然后是推导指引：

```cpp
template <class... Ts>
overloaded(Ts...) -> overloaded<Ts...>;
```

c++17引入了一个新特性，叫做推导指引CTAD，就是上面这样的写法。类模板在使用的时候通常需要显式写模板参数`overloaded<Lambda1, Lambda2>{...}`。但我们希望写成：

```cpp
overloaded{
    [](const Point& p) { ... },
    [](const Point3D& p) { ... }
};
```

让编译器**从构造函数的实参自动推导出 `Ts`**。问题在于：`overloaded` 的隐式构造函数来自继承的基类，编译器无法自动从“传入两个 lambda”推导出“应该继承这两个 lambda 的类型”。

因此这行的语法是`构造函数签名 -> 类模板特化`。它的含义是：**如果你用 `Ts...` 类型的实参构造 `overloaded`，那么推导出的类型就是 `overloaded<Ts...>`**。

你写 `overloaded{lambda1, lambda2}` 时，实参类型是 `Lambda1` 和 `Lambda2`（lambda 的匿名类型），推导指引匹配 `overloaded(Ts...)`，推出 `Ts = {Lambda1, Lambda2}`，结果类型是 `overloaded<Lambda1, Lambda2>`，即继承自这两个 lambda 的类。

```cpp
auto visitor = overloaded{
    [](const Point& p)   { fmt::print("2D\n"); },
    [](const Point3D& p) { fmt::print("3D\n"); }
};

编译器实际上生成的东西等价于：
// 两个 lambda 的匿名类型，假设叫 L1、L2
struct overloaded_L1_L2 : L1, L2 {
    using L1::operator();
    using L2::operator();
};

// 推导指引让它被推导为 overloaded<L1, L2>
overloaded_L1_L2 visitor{ L1{}, L2{} };
```

调用 `std::visit(visitor, variant)` 时，`std::visit` 内部根据 variant 当前类型调用 `visitor(point)` 或 `visitor(point3d)`，编译器在 `L1::operator()` 和 `L2::operator()` 之间按参数类型选匹配的重载。

我们得到了一个具体的，有类型的对象，内部同时拥有了两个lambda的`operator()`，并且通过 `using Ts::operator()...` 把它们提升到了同一作用域，形成重载集合。

我们接下来可以配合 `std::visit` 对 `PointVariant` 进行分派：

```cpp
std::vector<PointVariant> points = { Point{1,2}, Point3D{3,4,5} };

for (auto& v : points) {
    std::string s = std::visit(printVisitor, v);  // 根据实际类型调用对应 lambda
    fmt::print("{}\n", s);
}
```

