---
date: 2026-12-15
tags:
  - boost
  - cpp
  - asio
---
学习asio的网络编程最适合的就是先去编写一个同步阻塞版本的https客户端，通过代码来细细品位tcp连接、tls握手再到http读写和tls关闭的全链路流程。

深入了解之前有必要先了解一下boost.asio的命名空间版图和beast的关系。boost.asio的所有内容都位于boost::asio的所有内容都位于boost::asio以及其子命名空间下，树性结构如下：

```
boost
└── asio                      # 核心 I/O 引擎（io_context, buffer, 读写自由函数）
    ├── ip                    # 网络通信（地址、端点、协议）
    │   ├── tcp               # TCP 相关（socket, resolver, endpoint）
    │   ├── udp               # UDP 相关
    │   └── icmp              # ICMP 相关
    ├── ssl                   # TLS/SSL 加密流（OpenSSL 封装）
    ├── error                 # 基础错误码枚举
    ├── local                 # POSIX 本地套接字
    └── windows               # Windows 特有句柄
```

boost::asio是i/o操作的核心，我们之后是要到的io_context上下文就在这里，除此以外，通用缓冲区buffer、steambuf以及所有读写操作的自由函数read、write、async_read、async_write也都是直接位于这个命名空间。

我们在开始编写正式代码之前会通过命名空间的展开来简化：

```cpp
namespace net = boost::asio;
namespace ssl = net::ssl;
namespace beast = boost::beast;
namespace http = beast::http;

using tcp = net::ip::tcp;
```

boost::asio::ip是网络通信层，ip层负责地址和端点，重要类型包括address、tcp、udp、icmp，以及自由函数connect和async_connect。tcp本身是一个命名空间或者类作用域，socket是它内部的一个类型别名。

boost::asio::ssl是tls加密层，这是asio对openssl的封装层，核心类型主要是ssl::context，tls配置容器来设置证书路径、验证模式等。`ssl::stream<Stream>`把TLS加密叠在一个已有的流上，比如`ssl::stream<tcp::socket>`。

ssl::stream的next_layer()返回底层的tcp::socket，因此connect要作用于next_layer上，因为tcp连接发生在TLS加密之前。

boost::asio::error是基础错误码，命名空间里存放着io操作返回的基础错误码枚举。

boost.beast是构建在boost.asio之上的http/websocket协议层，不是asio的一部分，而是依赖asio提供的传输能力比如dns解析、tcp连接、tls加密流等来承载http消息。

beast自己的命名空间结构是：

```
boost::beast
├── core                    # 缓冲区（flat_buffer）、流工具（ostream）
├── http                    # HTTP 消息容器（request, response）与算法
└── websocket               # WebSocket 流
```

我们之后用到的flat_buffer也是来自boost::beast::core里，而http::request则来自boost::beast::http里。boost的http::write(stream, req)和http::read(stream, buffer, res)是泛型算法，它们接受任何满足**SyncReadStream/SyncWriteStream 概念的流**。你传进去的是 `ssl::stream<tcp::socket>`，Beast 并不知道它是 TLS 流，它只是把http消息序列化以后写入流里，或者从流里解析出http消息，加密和解密是完全交给asio ssl的事情。

## 上下文管理

在https客户端里，我们需要使用两个上下文核心对象：**`net::io_context ioc`** 和 **`ssl::context ctx`**，除此以外还有几个承担容器/管理器的角色的对象比如tcp::resolver、beast::flat_buffer，等会我会把职责和生命周期以及相互关系讲一下。

io_context或者叫做ioc，是整个asio的io执行上下文，是boost.asio的核心运行环境，所有网络io对象socket、resolver、ssl::stream在构造的时候都要绑定到某个io_context上，内部管理事件循环和服务注册表。

在异步模式下，ioc.run()会阻塞在这里，等待操作系统通知，linux的底层通常是epoll，哪些文件描述符就绪然后调度对应的回调。

asio抽象了一层io_context服务，比如解析dns、定时器、socket操作，背后都有对应的service注册在io_context里，除了io就绪事件，post、dispatch投递的回调也是由他来排队执行的。

所有绑定到它的对象，在操作完成前都必须保证io_context还或者，并且通常同一个io_context不能随便跨线程并发run，除非用`strand` 或线程安全保护。

ssl::context ctx 是tls的配置和证书的上下文，它对openssl的SSL_CTX做了RAII的封装，代表一套TLS的配置策略，保存了如何进行tls通信的规则，而不是某个具体连接的状态，我们会使用几个set来定义策略：

```cpp
ssl::context ctx(ssl::context::tls_client);
ctx.set_default_verify_paths();
ctx.set_verify_mode(ssl::verify_peer);
```

**`tls_client`**：指定这个上下文以客户端身份工作。如果是服务器端，会传 `tls_server` 并加载证书私钥。
**`set_default_verify_paths()`**：让 OpenSSL 从系统默认路径加载 CA 根证书，用来验证对端证书链。
**`set_verify_mode(ssl::verify_peer)`**：要求校验服务端证书，校验不通过就握手失败。

除此以外还可以配置TLS版本范围、密码套件、会话缓存、ALPN协议列表、客户端证书等，这些配置都是整条连接共用的，所以放在context很适合，而不是stream里。

其实这个就可以从tls握手的原理上来讲的，以tls1.2为例子，一次握手需要：

1.客户端发送支持的tls版本，密码套件列表、随机数以及要访问的域名SNI； -- ClientHello步骤
2.服务器选定好版本和密码套件，发回服务器的随机数； -- ServerHello
3.服务器发送证书链，叶子证书+中间CA；-- Certificate
4.密钥交换，双方会协商出本次会话的对称密钥；
5.结束，双方各自发送校验消息，确认握手过程没有被篡改

完成之后进入应用数据阶段，http请求在这之后使用对称密钥加密传输。context就是握手前的固定策略，上面那三行都是握手中的客户端依据规则判断和协商。**`set_default_verify_paths()`**：加载系统 CA 根证书。握手第 3 步服务端发来 Certificate 时，客户端要沿着证书链一路验证到某个受信任的根 CA，这些根 CA 就来自这里。

然后ssl::stream就会持有这一条连接特有的tls会话状态，底层传输next_layer()是tcp::socket，tls握手的所有消息都是通过通过这个tcp socket收发的。
`SSL_set_tlsext_host_name` 设置在 `stream` 上而不是 `context` 上，因为 **SNI 是每个目标域名不同的**。同一个 `ssl::context` 可以给多个 `ssl::stream` 共用，但每个 stream 连的 host 可能不同，ClientHello 里带的 SNI 必须各自设置。

如下：

```cpp
ssl::stream<tcp::socket> stream(ioc, ctx);
SSL_set_tlsext_host_name(stream.native_handle(), host.c_str());

net::connect(stream.next_layer(), endpoints);
stream.handshake(ssl::stream_base::client);
```

`stream.handshake(ssl::stream_base::client)` 这一步才真正驱动上面的握手流程，构造并发送ClientHello，读取ServerHello/Certificate，用 `ctx` 里的信任锚验证证书，完成密钥交换，最后验证 Finished。

握手之后stream内部保存了本次会话的对称密钥和加密状态，后续的`http::write(stream, req)` 就是用它做加密。

`ssl::stream<tcp::socket> stream(ioc, ctx);` ssl::stream在构造的时候会把ctx传递进去，stream在握手的时候会从ctx读取配置，创建对应的SSL会话对象，一个ssl::context可以被多个ssl::stream共享，适合同一套TLS策略开多个连接的场景。

要注意生命周期，context必须要活的比所有使用它的ssl::stream要长，如果代码里的ctx是https_get的局部变量，stream也在同一个作用域，析构的顺序就是stream先与ctx，才是安全的。

## 基础容器和管理器

asio/beast中，不是所有对象都是stl意义的容器，更多是资源管理器、状态机、消息容器和字节缓冲区，我们会按照一次https请求的执行，并除去上方的io_context和ssl::conext之后的关键对象讲解一下。

tcp::resolver是dns的解析器管理器：

```cpp
tcp::resolver resolver(ioc);
auto endpoints = resolver.resolve(host, port);
```

resolver是绑定到某个 `io_context` 的**域名解析资源对象**，内部封装了系统 DNS 查询能力（Linux 下通常是 `getaddrinfo` 的封装）。它自己不是结果容器，是发起并管理解析过程的对象。

因为socket需要具体ip和端口，connect之前我们只有目标url和端口，我们需要它帮我们把主机名和服务名翻译成可连接的端点，构造的时候绑定io_context，resolve调用期间完成解析，解析完成之后解析器对象本身还可以复用，但是结果是endpoints持有。

同步模式下不依赖事件循环，但是底层依然是通过`io_context` 管理服务。值的注意的是resolve返回的是一个端点序列范围，类型是`tcp::resolver::results_type`。每个元素是一个 `endpoint`，包含：

- IP 地址（IPv4 或 IPv6）
    
- 端口号（443）

因为一个域名可能对应多个 A/AAAA 记录：

- 多个 IPv4 地址
    
- 多个 IPv6 地址
    
- 不同网络接口或 CDN 节点

`net::connect` 会**按顺序尝试 endpoints 里的每一个端点**，直到某个 TCP 连接成功。成功后会设置好底层 socket 连接状态。如果第一个 IP 不通，它会继续试下一个，不用你手动循环。


```cpp
net::connect(stream.next_layer(), endpoints);
```

http::request是http请求消息容器：


```cpp
http::request<http::string_body> req{http::verb::get, target, 11};
```

它是 beast的http 请求消息对象，本质是结构化的请求容器，包含了GET方法、请求目标、HTTP版本11（HTTP/1.1)、头部字段集合（Host、User-Agent、Accept）、body。

模板参数http::string_body表示 body 的存储策略：body 存在 `std::string` 里，读写方便，适合普通文本/JSON。其他常见还有：

- `http::empty_body`：没有 body
    
- `http::file_body`：body 直接对应文件
    
- `http::dynamic_body`：动态类型 body


```cpp
net::connect(stream.next_layer(), endpoints);
        stream.handshake((ssl::stream_base::client));

        http::request<http::string_body> req {
            http::verb::get,
            target,
            11
        };

        req.set(http::field::host, host);
        req.set(http::field::user_agent, "boost-asio-client");
        req.set(http::field::accept, "application/json");

```


同理，response就是http的响应容器：

```cpp
http::response<http::string_body> res;
http::read(stream, buffer, res);
```

和req对称，保存了状态码、原因短语、HTTP版本、响应头部字段、body字符串。

使用read可以从stream里读取原始字节到buffer这个输入字节缓冲区里，解析状态行和头部，并根据`Content-Length` 或 `Transfer-Encoding: chunked` 判断 body 长度，把 body 填进 `res.body()`，在解析完了之后返回。

```cpp
        http::write(stream, req);

        beast::flat_buffer buffer;
        http::response<http::string_body> res;
        http::read(stream, buffer, res);

```

`flat_buffer` 是 Beast 提供的**动态连续内存字节缓冲区**。可以理解成一个会自动扩容的字节数组，支持：

- 追加写入（从流里读）
    
- 消费读取（交给解析器消费）
    
- 保证数据连续，方便查找和切片

可以用vector替代，但是beast的读写算法和解析器需要满足缓冲区接口`DynamicBuffer` 概念的对象。因为flat_buffer是专门为了网络io设计的一个可以高效追加、可消费前部、支持buffer_to_string等工具，并有内部管理内存增长和压缩的类。

```cpp
        boost::system::error_code ec;
        stream.shutdown(ec);
        if (ec && ec != ssl::error::stream_truncated) {
            throw boost::system::system_error(ec);
        }
        beast::flat_buffer out_buf;
        beast::ostream(out_buf) << res;
```

ostream是输出适配器，`http::write(stream, res)` 要求第一个参数是**同步写流**，而 `flat_buffer` 只是缓冲区，不是流，所以直接 `http::write(out_buf, res)` 编译不过。

`beast::ostream` 是一个轻量适配器，把 `flat_buffer` 包装成支持 `<<` 的输出流。`<< res` 会把完整的 HTTP 响应（状态行 + 头部 + 空行 + body）序列化写进 `out_buf`。

### TLS错误容忍

一般来说tls的关闭，不是简单关掉 TCP，而是应用层的 `close_notify` 协议交互：

- 本端发送一条 TLS `close_notify` 告警记录，声明不会再发应用数据了。
    
- 等待对端也发来 `close_notify`。
    
- 双方都收到后，才算 TLS 层优雅关闭，然后才关闭底层 TCP。

`ssl::stream::shutdown(ec)` 驱动这个过程。如果对端正常回发了 `close_notify`，`ec` 为成功。如果对端没回发、直接关了 TCP（现实中很多 HTTPS 服务器、CDN 为了省事都这么干），OpenSSL 会报告“短读/截断”，Asio 把它映射为：

```cpp
boost::asio::ssl::error::stream_truncated
```

从而可以避免错误：`Error: shutdown: stream truncated [asio.ssl.stream:1]`

其实这个也不算服务器的错误，算是一种节省资源的行为。TLS 协议要求 `close_notify`，是为了防止**截断攻击**：如果应用层协议没有自带消息边界，只靠“连接结束”判断数据收完，攻击者可以在中间提前断开连接，让接收方把不完整的数据当成完整数据。但这里应用层是 **HTTP**，而 `http::read(stream, buffer, res)` 已经成功返回了。HTTP 消息自带边界：

- 有 `Content-Length`：读到指定字节数就算完整；
    
- 有 `Transfer-Encoding: chunked`：读到终止 chunk 就算完整。

`http::read` 能正常返回，说明 `res` 的状态行、头部、body 已经完整解析出来了。此时 TLS 层有没有收到 `close_notify`，不影响已经拿到的响应完整性。

如果没有http的消息边界先行保证完整性，就有点危险，如果你不用 `http::read`，而是直接用 `ssl::stream` 读到 EOF 来判断结束，那忽略 `stream_truncated` 就很危险——你无法区分正常结束和对端被截断。






