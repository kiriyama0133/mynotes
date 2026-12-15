---
date: 2026-12-14
tags:
  - cpp
  - string
---

string_view不是字符串容器，而是一个指向已有字符串序列的非拥有型视图，它和std::string的区别在于string_view不管理内存、不负责分配和释放，只是记录从哪个地址开始，长度是多少。

C++17以前，函数如果只读字符串，参数通常是写成const std::string&，但是调用法如果手里是const char*、C字符串字面量、或者std::string的子串，就会被迫构造临时std::string，产生堆分配和拷贝来传递一个只读的视图。

string_view把字符序列引用+长度打包为轻量级对象，传参的时候按值拷贝两个机器字（指针+长度），不分配，不拷贝字符，就能统一接受std::string、const char*、字面量和子串。

>子串是一个字符串中的连续的一部分，在string_view里的子串string_view::substr(pos, len)返回的还是一个string_view，但是它不复制字符，只是调整起始指针+长度。我们解析文本的时候经常用按分隔符号切分，比如日志解析；CSV读取；URL拆分、词法分析

## 内部结构

标准里没有规定具体的实现，但是常见的实现是两个成员：

```cpp
const char* data_;   // 指向字符序列起始位置
std::size_t size_;   // 字符数量
```

它本身很小，通常16字节（64位平台），可以低成本按值传递，它提供类似字符串的只读接口`size()`、`data()`、`substr()`、`find()`、`operator[]`、迭代器等，但不提供修改字符的接口。

它本身不拥有数据，不延长底层数据的生命周期，如果从临时string里构造string_view，临时对象销毁之后，视图就会悬空，这个是个坑。

也不保证以\0结尾，它只是指针+长度，data()返回的缓冲区不一定有终止符，需要传给C API的时候要小心，不能直接当`const char*` 用。

它可以切片，是零成本的，`sv.substr(pos, len)` 不复制字符，只返回一个新的 `string_view`，指向原缓冲区的子区间。这在解析文本、分割字符串时非常高效。不能通过它修改字符（除非显式去掉 const，但语义上它设计为只读视图）。

它很适合作为函数参数、临时局部变量；不适合长期存放在容器里，除非你能保证底层数据活得跟他一样久。

## 使用

我们经常把它用作函数参数`void parse(std::string_view sv)`，调用方传 `std::string`、字面量、`const char*` 都无需拷贝。

```cpp
struct HttpResponseView {
    std::string_view status_line;
    std::string_view headers;
    std::string_view body;
};

inline HttpResponseView parse_response(std::string_view raw) {
    HttpResponseView out;
    const auto sep = raw.find("\r\n\r\n");
    if (sep == std::string_view::npos) {
        throw std::runtime_error("invalid Http response");
    }
    out.headers = raw.substr(0, sep);
    out.body = raw.substr(sep+4);

    const auto line_end = out.headers.find("\r\n");
    out.status_line = (line_end == std::string_view::npos)
        ? out.headers
        : out.headers.substr(0, line_end);
    return out;
}
```


