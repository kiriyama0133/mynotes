---
date: 2026-12-25
tags:
  - browser
  - web-client
  - http
  - tcp
---
我们在http的请求中，时常会看到客户端向服务端发送的请求里定义了允许的编码方式，那么这些编码方式决定了什么，身为一个合格的前端开发者应该注意其中的什么。

例如：

```http
GET /assets/app.js HTTP/1.1
Host: example.com
Accept-Encoding: gzip, br
```

服务器或者CDN可以选择Brotli压缩：

```http
HTTP/1.1 200 OK
Content-Type: application/javascript
Content-Encoding: br
Vary: Accept-Encoding

[这里是 Brotli 压缩后的二进制数据]
```

浏览器在收到了之后，会根据和Cntent-Encoding: br 来自动解压，再把解压后的Javascript交给后续的处理流程，

Brotli 是google开源的一种通用无损数据压缩算法，主打Web 传输场景，压缩率通常比gzip更好，结合了现代变体LZ77、霍夫曼编码、二阶上下文建模==以及超 13==,000 个词条的预定义字典（约 120 KB），对文本和短内容尤其友好。详情可参考 [MDN Brotli 压缩术语表](https://developer.mozilla.org/zh-CN/docs/Glossary/Brotli_compression) 和 [Brotli 维基百科](https://zh.wikipedia.org/zh-cn/Brotli)。 [[1](https://developer.mozilla.org/zh-CN/docs/Glossary/Brotli_compression), [2](https://juejin.cn/post/6966035328704446500), [3](https://zh.wikipedia.org/zh-cn/Brotli), [4](https://github.com/BinaryDevil/Post2Share/blob/master/Technical/Brotli-Compression.md)]

## 常见的格式

常见的内容编码如下：

|编码|含义|说明|
|---|---|---|
|`gzip`|Gzip|兼容性非常好，应用广泛|
|`br`|Brotli|面向 HTTP 场景设计，通常压缩率更好|
|`deflate`|DEFLATE|较早的 HTTP 压缩格式|
|`zstd`|Zstandard|压缩和解压速度较好，逐渐用于 Web|
|`identity`|不压缩|使用原始表示|

还可能看到：

```http
Accept-Encoding: gzip, br, zstd
```

需要注意：

- `identity` 表示不进行内容编码，通常默认可接受。
- `*` 表示匹配未明确列出的内容编码。
- `q` 用来表达偏好权重，例如 `br;q=1.0, gzip;q=0.8`。
- `q=0` 表示不接受该编码。

## 经过Nginx

如果nginx已经用了gzip压缩的响应，通常就不会再被brotli压缩一次，brotli和gzip是两种替代下的http内容编码，因此不是前后串联的两道压缩工序。

如果是nginx来压缩的话，asp.net 只需要返回原始json即可：

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"name":"Alice","age":20}
```

Nginx 根据客户端的 `Accept-Encoding` 选择 Gzip：

```http
HTTP/1.1 200 OK
Content-Encoding: gzip
Vary: Accept-Encoding

[Gzip 压缩后的二进制数据]
```

如果 CDN 只是转发响应，它不会再把这份 Gzip 数据压缩成 Brotli。

因为此时响应已经有：

```http
Content-Encoding: gzip
```

CDN 知道响应体已经进行了内容编码。

如果cdn来负责brotli，nginx不负责，那么CDN 拿到原始响应后，可以根据客户端能力选择 Brotli：

```http
Content-Encoding: br
Vary: Accept-Encoding
```

也可以选择 Gzip。

## ws的编码

websocket也是二进制帧，但是没有规定必须使用gzip和brotli，传输的是应用定义的字节数据，可以是Protobuf、MessagePack、CBOR，也可以是图片、音频等原始二进制。

根据RFC 6455，ws协议有两种主要的数据帧，分别是Text类型和Binary类型，opencode分别是0x1和0x2。

例如：

**文本消息：**

```ts
const ws = new WebSocket("wss://example.com/ws");

ws.send(JSON.stringify({
  type: "chat",
  content: "Hello"
}));
```

传输的数据本质上是 UTF-8 文本，内容类似：

```
{"type":"chat","content":"Hello"}
```

**二进制消息：**

```ts
const buffer = new Uint8Array([0x01, 0x02, 0x03, 0x04]);

ws.send(buffer);
```

这时传输的是四个字节，而不是四个字符。在此之上，ws的二进制消息还可以压缩，不过得使用另一套机制。ws有一个常见的扩展是`permessage-deflate`，由RFC 7692定义，使用 DEFLATE 算法对 WebSocket 消息进行压缩。注意，它不是 Brotli，也不是 HTTP 的 `Content-Encoding: gzip`。

握手过程中可以看到类似：

```http
GET /ws HTTP/1.1
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Extensions: permessage-deflate
```

服务端接受后：

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Extensions: permessage-deflate
```

之后，双方可以对消息进行压缩和解压。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798198487027-qhrrn3k5.webp)

这里还有一个容易混淆的点：WebSocket 握手是 HTTP，但握手完成后，消息传输不再是普通 HTTP 请求/响应。因此，HTTP 的 `Accept-Encoding: gzip, br` 并不负责控制 WebSocket 消息压缩。

## 前端开发者有必要主动优化吗

前端开发者不需要自己去实现压缩算法，按照场景区分再来验证和看看。在一个普通的vue/react引用中，根据业务场景来选择。

如果一个大型的json api返回的数据很大，比如一个几个MB的json，那么gzip/brotli带来的收益就比较明显，但是也要考虑网络带宽的瓶颈、服务端压缩是否消耗过多的cpu、json本身是否存在大量重复字段；接口是否可以分页；是否只返回前端需要的字段。

结合前端工程实际，我会这样排序：

1. **资源体积**
    
    Tree Shaking、Code Splitting、按需加载，减少根本不需要传输的内容。
    
2. **传输压缩**
    
    静态资源优先 Brotli，兼容性需要时使用 Gzip。
    
3. **缓存策略**
    
    Hash 文件使用 `max-age=31536000, immutable`，HTML 入口使用 `no-cache`。
    
4. **网络请求优化**
    
    减少请求数量、避免重复请求、合理使用分页和增量更新。
    
5. **数据协议优化**
    
    对高频、大体积消息，再考虑 Protobuf、MessagePack 和 WebSocket 压缩。

