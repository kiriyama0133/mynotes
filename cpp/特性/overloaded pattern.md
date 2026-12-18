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

## cv限定

cv限定管理的是常量性与易变性（所谓immutable）的修饰，引用绑定排序规则是一个表达式（含有cv属性和值类别）在绑定到引用或者参与重载排序的时候，哪种转换更优秀，怎么匹配的问题。

cv限定是 const 和 volatile的缩写，合并叫做cv限定符，用来给类型附加额外的读写语义修饰，const承诺通过这个类型/访问路径不修改对象，对const对象的写操作是编译错误。volatile告诉编译器这个对象的值可能在程序控制流之外被改变，比如硬件寄存器、信号处理函数、内存映射IO，禁止编译器做激进的寄存器换出或者优化掉读写。

常见的组合中，一个类型可以有四种cv组合：

int，无const；const int 仅const；volatile int 仅volatile；const volatile int 两个都有。

指针和类型推导里，常区分顶层cv和底层cv。

顶层的cv ： 修饰对象和指针本身是否可以改，比如int* const p 中，const在 * 的右边，修饰的就是指针p本身不能改指向，但是`*p` 指向的int是可以改变的，传值参数`void f(const int x)` 里的 `const` 也是顶层 cv。

这里`int* const p` 怎么解释？ 表示指针p本身不可变，你不能改p存的地址，即 `p = &other` 报错，但是它指向的int值是可以变的，你可以`*p = 20`。

`const int* p`的意思是指向的int值不可变，你不能通过`*p = 20`来改，但是呢 p指针存的地址可以变：`p = &other`。

>看const紧凑谁，cpp里，const修饰它左边最近的东西，如果const在最左边就修饰右边的东西。

底层cv：修饰所指向、引用目标的类型属性，比如`const int* p` 中，`const` 在 `*` 左边，修饰的是 `*p` 不可改，但 `p` 自己可以改指向。

非 `const` 引用 `T&` **不能**绑定到 `const T`（否则就绕过了 `const` 保护），`const T&` **可以**绑定到 `T`、`const T`、右值（临时对象）甚至可隐式转换为 `T` 的表达式（这也是为什么 `const T&` 能接临时对象和字面量）。

关键狼来了，cpp里有引用绑定排序规则：

表达式有值类别，比如左值lvalue、纯右值prvalue、亡值xvalue。

左值引用T& 非 const 只能绑定可修改的左值，而不能是右值、临时对象，也不能绑定到const左值。

常量左值引用const T& 可以绑定到左值、右值，前提是cv兼容或可以转换。

右值引用T&& 只能绑定到右值，而不能绑定到具名左值。

转发引用/万能引用比如模板参数T&&，在模板实参推导里，T&&可以根据传入的实参是左值 or 右值来发生引用折叠（`& + & -> &`，`& + && -> &`，`&& + & -> &`，`&& + && -> &&`），从而既能接左值也可以接右值，配合`std::forward<T>` 保留原值类别。

### 引用折叠

cpp里，不能直接写引用的引用，比如`int& &` 或 `int&& &` 写进源码会直接报错，但当模板类型推导、typedef / 类型别名using或者decltype背后组合出引用的引用的时候，cpp会自动把它们给折叠位单一引用。

原则上：只要其中有一个是左值引用&，结果就是左值引用&；只有两个都是右值引用&&的时候结果才是右值引用&&。

四种组合如下：

- `T& &` $\rightarrow$ `T&`
    
- `T& &&` $\rightarrow$ `T&`
    
- `T&& &` $\rightarrow$ `T&`
    
- `T&& &&` $\rightarrow$ `T&&`

函数模板 `template<typename T> void f(T&& x)` 中，这里的 `T&&` 叫**转发引用（万能引用）**（前提是 `T` 必须经过模板实参推导，且形式严格为 `T&&`）：

我们传入int a =1;的时候，编译器就推导T为int&，代入到形参T&&里得到int& &&，折叠之后变成int&，所以x就成了左值引用，绑定到a。
当你传入右值1或者移动语义move(a)的时候，编译器推导出T为int，代入到形参里T&&，就可以得到int&&，所以x成了右值引用，绑定到右值。

随后配合后续的需要传入的类型比如说`std::forward<T>(x)`，如果T是int&，T&&折叠为 `int&` $\rightarrow$ 保持左值属性；如果 `T` 是 `int`，`T&&` 折叠为 `int&&` $\rightarrow$ 恢复右值属性，方便移动。

### 排序规则

那么什么是排序规则？

我们调用重载函数，也就是带overload的函数的时候编译器会为每个实参构造隐式转化序列，并按照等级排序（标准转换序列 > Promotion > Conversion）以及cv限定的宽松程度。

精准匹配优于整型提升，整型提升优于常规转换；同个等级下，cv更严格/匹配更近优先：

```cpp
void g(int&);        // #1 非常量左值引用
void g(const int&);  // #2 常量左值引用
```

如果传入int x = 1;，是一个非常量的左值，那两个都行，但是int& 比const int&更匹配。如果传入的是const int cx = 1; 就只能选2了，因为是常量左值引用。
传入右值临时值1，1就无法绑定，只能选2，`void g(int&)` 根本进不了可行列表

那么还有左值和右值引用的重载：

```cpp
void h(std::string& s);   // #1 仅接左值
void h(std::string&& s);  // #2 仅接右值（适合移动语义）
```
如果传具名变量std::string str就走第一个，是拷贝/引用左值；传右值临时值对象或者std::move(str)就走第二个，可移动窃取资源。

模板函数重载也有排序，当两个函数模板都能匹配同一个调用的时候，比如一个接收 `T`、一个接收 `const T&`，或者一个接收 `T*`、一个接收 `const T*`，编译器会通过“把一个模板的形参代入另一个模板做推导”来判断**哪个模板更特化（更具体）**，更特化的模板优先。

### SFINAE

这是一种cpp的模板元编程技术，利用SFINAE，替换失败不是错误，利用`std::enable_if_t`给构造函数模板加启用条件约束。


```cpp
template <typename Key, typename Value>
struct Entry {
	Key key;
	Value value;
	std::size_t hash;

	template <typename K, typename V,
			typename = std::enable_if_t<!std::is_same_v<std::decay_t<K>, Entry>
				&& !std::is_same_v<std::decay_t<V>, Entry>>>
	Entry(K&& k, V&& v, std::size_t h)
		: key(std::forward<K>(k)),
		  value(std::forward<V>(v)),
		  hash(h) {}
};
```
这个 `typename = std::enable_if_t<...>`会在模板参数列表里占据一个匿名默认类型参数位置，条件成立也就是返回true的时候`std::enable_if_t<true>` 等价于 `void`，表示这个构造函数有效，能参与重载决议；

不成立的时候，`std::enable_if_t<false>` 实例化失败，按 SFINAE 规则**静默剔除这个构造函数候选**，而不是直接报硬错误。

这种方式可以避免抢走拷贝或者移动构造，`Entry(K&& k, V&& v, std::size_t h)` 里的 `K&&` 和 `V&&` 是**转发引用**，几乎能匹配任意类型。

你如果不加`enable_if` 限制，在你写：

```cpp
Entry<std::string, int> a("age", 18, 12345);
Entry<std::string, int> b(a); // 想拷贝构造 a！
```

想要使用拷贝构造的话，由于在 `b(a)` 里，第一个实参是 `Entry<std::string, int>&`（左值），编译器生成的默认拷贝构造函数签名是`Entry(const Entry&)`（需要把 `a` 绑定到 `const Entry&`，涉及加 `const`）；

但是我们的模板里`Entry(K&& k, V&& v, std::size_t h)` 推导 `K = Entry<std::string, int>&`，形参折叠成 `Entry&`，不加const，匹配比拷贝构造更好，结果编译器会优先选择这个3参数模板去实例化，把a看成key传递进去，导致初始化value、hash的时候因为参数个数/类型不对而导致内部错误。

所以我们加上：

```cpp
!std::is_same_v<std::decay_t<K>, Entry> && !std::is_same_v<std::decay_t<V>, Entry>
```

如果K或者V去掉引用之后和cv限定`std::decay_t`之后就是Entry本身，就禁用这个构造函数模板，让拷贝/移动构造走正常的拷贝/移动构造函数。

这里可以拆解出好几个关键的要点：

```cpp
template <class _Ty>
using decay_t = typename decay<_Ty>::type;
```

可以看出这个是个模板类方法，能够把传入的类剥掉引用（&、&&）和顶层的const/volatile以及数组和函数退化，只拿到类型。

```cpp
#ifdef __clang__
template <class _Ty1, class _Ty2>
_INLINE_VAR constexpr bool is_same_v = __is_same(_Ty1, _Ty2);
```

用剥离后的类型来判断是不是Entry。如果你用C++ 20，可以用requires子句来替代enable_if_t：

```cpp
template <typename K, typename V>
    requires (!std::same_as<std::remove_cvref_t<K>, Entry> &&
              !std::same_as<std::remove_cvref_t<V>, Entry>)
Entry(K&& k, V&& v, std::size_t h)
    : key(std::forward<K>(k)),
      value(std::forward<V>(v)),
      hash(h) {}
```

最后，依靠`std::forward<T>(expr)`来实现完美转发，在这个模板函数里，把一个已经变成具名变量的转发引用参数，按照最初传入的值类别，继续传给下一个函数或者成员变量初始化，不直接写key(k)。

因为一旦一个右值引用参数有了名字比如k，在函数体和初始化列表里k本身就是一个左值了，因为可以用取地址&k，如果不处理直接用k或者std::move(k)就会有几个问题：

直接 `key(k)`：哪怕调用方传进来的是个临时对象/右值，`k` 在里面也是左值，于是会强制走拷贝构造，丢掉了移动语义的性能收益。

直接写`key(std::move(k))`：哪怕调用方传进来的是个具名左值（比如外面的 `std::string name = "abc"; Entry e(name, ...);`），`std::move(k)` 也会把它强转成右值，把调用方原本还想继续用的 `name` 掏空/移动走，造成后续使用悬空或意外修改。

## 特殊成员函数


```cpp
Bucket() = default;
Bucket(const Bucket&) = delete; // ban copy-ctor
Bucket& operator=(const Bucket&) = delete;

Bucket(Bucket&&) noexcept = default;
Bucket& operator=(Bucket&&) noexcept = default;
```

我们在编写运行时的类的时候，必须要严格管控对象的生命周期和资源所有权规则，比如说Bucket桶，我们不想让它被拷贝，从而防止从其他地方修改，就可以删除掉这个规则：

```cpp
Bucket(const Bucket&) = delete;
Bucket& operator=(const Bucket&) = delete;
```

禁止通过另一个Bucket对象来构造当前的Bucket：

```cpp
Bucket<int, int> a;
Bucket<int, int> b(a);  // 编译错误
```

这里的 `Bucket(const Bucket&)` 就是拷贝构造函数，因为拷贝构造就要满足不修改被复制的源对象、能够接受普遍左值对象、能够接受const左值对象。

所以说标准的拷贝形式就是这样！第二行也是一样，将=操作符给禁用了，之后想要用 b = a也会编译错误。

移动构造是另一种写法：

```cpp
Bucket(Bucket&&) noexcept = default;
Bucket& operator=(Bucket&&) noexcept = default;
```

传递一个右值引用时允许的，通常用于移动资源：

```cpp
Bucket<int, int> a;
Bucket<int, int> b(std::move(a));
```

因为Bucket内部用了：

```cpp
std::unique_ptr<Page> head_;
std::size_t size_ = 0;
```

`unique_ptr` 有一个重要特性，允许移动，不允许拷贝行为：

```cpp
std::unique_ptr<int> a = std::make_unique<int>(10);

// auto b = a;            // 编译错误：不能拷贝
auto c = std::move(a);    // 合法：可以移动
```


