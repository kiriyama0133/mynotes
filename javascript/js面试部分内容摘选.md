---
date: 2026-10-12
tags:
  - javascript
---
本笔记摘选了一些面试的时候可能会经常被问到的js问题，可以尽量背熟悉。


### 0.1 + 0.2 === 0.3 嘛？为什么？

**不等于。** `0.1 + 0.2 === 0.3` 返回 `false`，实际结果是 `0.30000000000000004`，因为 **JavaScript 的数字用 IEEE 754 双精度浮点数表示**，而 `0.1`、`0.2`、`0.3` 这些十进制小数，在二进制里都是**无限循环小数**，无法精确表示。

把十进制的 `0.1` 转成二进制：

```js
0.1 × 2 = 0.2    → 0
0.2 × 2 = 0.4    → 0
0.4 × 2 = 0.8    → 0
0.8 × 2 = 1.6    → 1
0.6 × 2 = 1.2    → 1
0.2 × 2 = 0.4    → 0  ← 回到 0.2，开始循环
...
```

结果是 `0.000110011001100110011...`，无限循环。**双精度浮点数只有 52 位尾数**，存不下无限循环，所以只能**截断或舍入**。存进去的 `0.1` 已经不是精确的 `0.1`，而是一个**非常接近但略有偏差的值**。

JavaScript 的设计目标之一是**简单**。Brendan Eich 在 1995 年设计 JS 时，选择了“一种数字类型”的方案：

- 不用区分 `int` 和 `float`。
    
- 所有数字都是 64 位双精度浮点数。
    
- 整数的最大安全范围是 `2^53 - 1`。


### 运行时类型检测

在js中，在运行时检测对象不能仅仅凭借typeof，因为typeof只能区分原始类型和对象，无法区分具体的对象类型，要判断是不是 Map 这种类型，就需要使用instanceof 或者Object.prototype.toString。


```js
typeof new Map()      // "object"
typeof {}             // "object"
typeof []             // "object"
typeof new Date()     // "object"
typeof new Set()      // "object"
typeof null           // "object"
```

typeof只会返回几种字符串，分别是undefined、object、boolean、number、bigint、string、symbol、function，**除了 `function`，所有引用类型都是 `"object"`。** 所以 `typeof` 无法区分 `Map`、`Set`、`Array`、`Date`。

instanceof检查的是原型链，也就是对象的原型链上有没有这个构造函数的prototype。

```js
new Map() instanceof Map  // true
```

**跨 iframe / 跨 window 失效** ：

```js
// iframe 里的 Map
const iframeMap = iframe.contentWindow.Map

new Map() instanceof iframeMap  // false ❌
```

因为 iframe 有自己的 `Map` 构造函数，`Map.prototype` 不是同一个对象。**原型链上找的是当前 window 的 `Map.prototype`，不是 iframe 的。**

更加可靠的是 使用Object.prototype.toString方法：

```js
Object.prototype.toString.call(new Map())      // "[object Map]"
Object.prototype.toString.call(new Set())      // "[object Set]"
Object.prototype.toString.call([])             // "[object Array]"
Object.prototype.toString.call(new Date())     // "[object Date]"
Object.prototype.toString.call({})             // "[object Object]"
Object.prototype.toString.call(null)           // "[object Null]"
Object.prototype.toString.call(undefined)      // "[object Undefined]"
```

`Object.prototype.toString` 会读取对象内部的 `[[Class]]` 或 `Symbol.toStringTag` 属性，返回 `[object Xxx]`。**跨 iframe 有效** ， 因为 `[[Class]]` 是引擎内部的标记，不受 window 隔离影响。**不受原型链修改影响**：因为不依赖 `prototype`。


```js
export function getType(value: unknown) {
  return Object.prototype.toString.call(value).slice(8, -1).toLocaleLowerCase()
}

console.log(getType(new Map()))

```

### 脚本和模块

在JS中，如果没有export，js就会被当成脚本，但是有export就会当做模块，这是 JavaScript 的一个核心区别。

|维度|Script|Module（ESM）|
|---|---|---|
|**触发条件**|没有 `import` / `export`|有顶层 `import` / `export`|
|**`<script>` 标签**|`<script>`（默认）|`<script type="module">`|
|**作用域**|全局|模块级（文件作用域）|
|**顶层 `this`**|`window`（浏览器）|`undefined`|
|**变量共享**|全局变量挂到 `window`|不挂到 `window`|
|**变量提升**|有|有，但有 TDZ|
|**严格模式**|默认非严格|默认严格|
|**`await` 顶层**|不允许|允许|
|**`import()` 动态导入**|允许|允许|
|**`.js` 默认解析**|Script|Module|

script
```js
// a.js
var foo = 'hello'  // 挂到 window.foo

// b.js
console.log(foo)   // "hello"，能访问
```

module
```js
// a.js
export const foo = 'hello'  // 模块级，不挂到 window

// b.js
console.log(foo)   // ❌ ReferenceError，访问不到
```

判断一个文件是script还是module可以看有没有import/export。也可以看script标签：

```js
<!-- Script -->
<script src="script.js"></script>

<!-- Module -->
<script type="module" src="module.js"></script>
```

也可以看pacakge.json里的type字段，type:module 中.js文件默认当做module，type:commonjs或者没有.js文件默认当做cmj，mjs当做module，cjs当做cjs.

还有一点，我们都知道import esm是异步方法，我们可以看看@types+node的类型定义层面，


```ts
            /**
             * The absolute `file:` URL of the module.
             *
             * This is defined exactly the same as it is in browsers providing the URL of the
             * current module file.
             *
             * This enables useful patterns such as relative file loading:
             *
             * ```js
             * import { readFileSync } from 'node:fs';
             * const buffer = readFileSync(new URL('./data.proto', import.meta.url));
             * ```
             */
            url: string;
```

`import.meta` 在 TypeScript 里的类型定义分几层：

| 类型定义来源                            | 提供什么                                                        |
| --------------------------------- | ----------------------------------------------------------- |
| **TypeScript 内置（`lib.es5.d.ts`）** | `ImportMeta` 空接口                                            |
| **`lib.dom.d.ts`**                | `import.meta.url`（浏览器环境）                                    |
| **`@types/node`**                 | `import.meta.url`、`import.meta.resolve`（Node 环境）            |
| **Vite（`vite/client`）**           | `import.meta.env`、`import.meta.hot`、`import.meta.glob`      |
| **Nuxt**                          | `import.meta.client`、`import.meta.server`、`import.meta.dev` |

我们可以看看Vite / Nuxt 对 `import.meta` 的类型扩展：

```ts
interface ImportMeta {
	browser: boolean;
	client: boolean;
	dev: boolean;
	server: boolean;
	test: boolean;
}
```

这些用来标记代码运行在什么环境。Vite 在构建时把 `import.meta.client` 替换成 `true` 或 `false`，运行时零开销。


### await和事件循环

我们一直说await是等待任务完成，但是原理模型是需要了解的，**`await` 不是“阻塞”，它是“挂起当前函数，让出线程”。**

同步阻塞说的类似于fs.readFileSync这样的node环境方法，线程卡在这里，什么都做不了，await会让当前函数暂停，让线程去做别的事情，也叫做suspending：

```js
// 异步挂起
const data = await fs.readFile('a.txt')  // 当前函数暂停，线程去处理其他任务
console.log('done')                      // 等数据到了，函数恢复执行
```


```js
async function fetchData() {
  console.log('1')
  const data = await fetch('/api')  // 挂起点
  console.log('2')
}

fetchData()
console.log('3')

1. 执行 fetchData，打印 "1"
2. 遇到 await，fetchData 挂起，返回一个 Promise
3. 主线程继续执行，打印 "3"
4. fetch 完成后，fetchData 恢复，打印 "2"
```

我们知道await挂起的是async方法，不是整个程序，await之后的代码会被注册为Promise的.then回调，这个回调进入的是微任务队列，而不是宏任务队列。
**微任务队列**和**宏任务队列** 

| 队列        | 存放内容                                   | 执行时机                 |
| --------- | -------------------------------------- | -------------------- |
| **微任务队列** | Promise.then、await 恢复、MutationObserver | 每个宏任务结束后，**清空所有微任务** |
| **宏任务队列** | setTimeout、setInterval、I/O、UI 渲染       | 每轮事件循环取**一个**宏任务     |

我们知道事件的循环是： 执行调用栈里的同步代码，调用栈清空，开始执行微任务队列，微任务队列清空，执行下一个宏任务，然后继续调用栈清空。

`await` 恢复是微任务，所以**会在调用栈清空后立刻执行**，不会等 UI 渲染或 setTimeout。


```js
console.log('A')

setTimeout(() => console.log('B'), 0)  // 宏任务

Promise.resolve().then(() => console.log('C'))  // 微任务

async function foo() {
  console.log('D')
  await null  // 挂起
  console.log('E')  // 微任务
}

foo()

console.log('F')

A          ← 同步
D          ← 同步
F          ← 同步
C          ← 微任务
E          ← 微任务（await 恢复）
B          ← 宏任务
```

E在B之前，因为await恢复是微任务，setTimeout是宏任务，我们分析就可以知道，微任务队列里面有Promise.then、await恢复，宏任务队列里面有SetTimeout。因此顺序就是同步A同步D同步F微任务C微任务E宏任务B。

>[!tip] **事件循环负责协调调用栈、微任务队列和宏任务队列。同步代码在调用栈中执行；调用栈清空后，先清空所有微任务；然后取一个宏任务执行；如此循环。**


### JS的核心运行机制

刚才讲了同步、异步方法的细节，现在来讲讲执行上下文，这个是理解JS运行原理的核心，await、事件循环、this、变量查找都建立在执行上下文。

根据ECMA，js里有三种上下文，分别是全局执行上下文、函数执行上下文、Eval执行上下文。它们描述了js代码在不同执行环境下如何被执行的问题。

全局上下文只有一个，是脚本创建的时候创建的，是脚本的顶层代码。

```js
var name = "Alice";

let age = 20;

function sayHello() {
    console.log("Hello");
}

console.log(name);
```

当 JavaScript 开始执行这个 Script 时，会建立全局执行上下文。

```
1. 创建阶段
   ├── 创建变量环境（var、函数声明）
   ├── 创建词法环境（let、const）
   ├── 确定 this 绑定
   └── 建立作用域链

2. 执行阶段
   ├── 逐行执行代码
   ├── 变量赋值
   └── 函数调用（创建新的执行上下文）

3. 销毁阶段
   └── 函数返回，上下文出栈
```

词法环境管理通过词法声明(let、const)创建的绑定和函数声明等。变量环境里管理了var等变量声明所建立的绑定，规范中它是一种词法环境记录。ThisBinding确定了当前执行上下文里的this指向，这是帮助理解的简化示意。实际规范结构还涉及环境记录、外部环境引用等细节。

另外，浏览器经典 Script 和 ECMAScript Module 的全局环境行为并不完全相同。例如，模块顶层的 `this` 是 `undefined`。

然后我们来聊聊执行上下文和作用域链的关系：

```js
const a = 10;

function foo() {
    const b = 20;

    function bar() {
        const c = 30;

        console.log(a, b, c);
    }

    bar();
}

foo();
```

作用域链就是执行上下文的外部引用链，变量查找会沿着这条链向上寻找。执行foo的时候会创建一个函数执行上下文；执行bar的时候又会创建一个新的函数执行上下文：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798373765743-chsgdw1p.webp)

bar在执行的时候：

```ts
console.log(a, b, c);
```

引擎需要解析三个标识符，c在当前函数的词法环境里找到；b在当前环境里没有，沿着外部环境可以找到foo的词法环境；a如果继续向外，最终在全局词法环境里可以找得到。

这就是我们熟悉的**作用域链**。

**作用域链主要由词法环境之间的外部环境引用构成，而不是简单地由当前执行上下文栈决定。**

也就是说，函数在哪里定义，决定了它的外部词法环境；函数在哪里调用，并不会直接改变它的作用域链。

所以不要把执行上下文栈和作用域链给混淆了。

```ts
const name = "Global";

function foo() {
    const name = "Foo";

    function bar() {
        console.log(name);
    }

    return bar;
}

const fn = foo();

function baz() {
    const name = "Baz";
    fn();
}

baz();
```

显而易见是输出Foo，因为先找到Foo嘛，`bar` 定义在 `foo` 内部，它的外部词法环境引用指向 `foo` 的词法环境。即使 `bar` 在 `baz` 中被调用，它也不会把自己的外部词法环境切换成 `baz`。

这正是词法作用域与动态作用域的区别。

既然了解了执行上下文在函数调用的时候创建的，但函数的作用域却是在函数定义的时候确定的，这两个时间点不同。这会引出三个重要机制：

1. 函数对象创建时，如何保存它的外部词法环境？
2. 函数执行时，如何创建新的函数词法环境？
3. `[[Environment]]` 内部槽和 `LexicalEnvironment` 之间是什么关系？

首先，保存外部的词法环境，先看例子：

```ts
const a = 10;

function foo() {
    const b = 20;

    function bar() {
        console.log(a, b);
    }

    return bar;
}

const fn = foo();
fn();
```

当js执行到了bar的函数声明时候，会创建对应的函数对象。从规范模型来看，这个函数对象有一个非常重要的内部槽：

```js
[[Environment]]
```

它用来保存函数创建的时候所在的词法环境，因此，概念上可以这样理解：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798387915681-zpvxsqvk.webp)

事实上，可以把词法环境之间的`[[OuterEnv]]` 引用想象成一个单向链表：


```
bar.[[Environment]]
       │
       ▼
foo 的 LexicalEnvironment
       │
       ▼
Global LexicalEnvironment
       │
       ▼
      null
```

所以链表是一个好的概念模型但不是规范强制的底层数据结构。

下一个问题：函数执行时，如何创建新的函数词法环境？

例如：

```js
function foo(x) {
    const a = 10;
    let b = 20;

    console.log(a, b);
}

foo(100);
```

执行`foo(100)` 时，会创建一个新的函数执行上下文，并建立相应的函数词法环境。函数调用本身就是会创建新的函数词法环境，不需要块级作用域等情况。

块级作用域实现

```js
{
  let a = 1
  const b = 2
}
```

每进入一个代码块{}，就会创建一个新的词法环境。

```
外层词法环境
  ├── 环境记录: {}
  └── 外部引用: null

内层词法环境（{} 内）
  ├── 环境记录: { a: 1, b: 2 }
  └── 外部引用: → 外层词法环境
```

这个可以多记忆一点，因为块级作用域的本质就是进入块级的时候创建词法环境，离开的时候销毁。let也会创建一个块级词法环境，for循环是let面试经常被问到的，为什么let可以解决var闭包问题。

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0)
}
// 输出：3 3 3
```

最后的问题：`[[Environment]]` 内部槽和 `LexicalEnvironment` 之间是什么关系？

`[[Environment]]` **是函数对象的一个内部槽，它保存着函数创建时所在的词法环境；**`LexicalEnvironment` **则是执行上下文的一个组成部分，表示当前代码执行时使用的词法环境。**

函数作用域的实现

```js
function foo() {
  var a = 1
  function bar() {}
}
```

函数在调用时候创建新的执行上下文，foo函数有词法环境、变量环境，这个都知道。然后this指向undefined。

闭包的实现

```js
function outer() {
  let a = 1

  function inner() {
    console.log(a)  // 访问外层的 a
  }

  return inner
}

const fn = outer()
fn()  // 1
```

inner返回后，它的执行上下文应该被销毁的，但是我们发现inner作用域引用了outer的词法环境，所以outer的词法环境不会被回收。闭包就相当于一个函数+他创建时候的词法环境链。

作用域和执行上下文的关系

这个可能在面试会被提及，作用域是静态的词法概念，执行上下文是运行时概念。前者决定能够访问哪些变量，后者是执行时的环境。我们写代码的时候发现inner可以访问outer里的属性，这个就是写代码时候确认的，inner的词法作用域链上包含outer。


### this问题

this是**函数执行时的上下文对象**，它的值取决于**函数怎么被调用**，而不是怎么被定义（箭头函数除外）。

js里有五种绑定this的方法，分别是new绑定，this就会指向新创建的对象，比如说new Foo()，然后是显示绑定，call/apply/bind 指定对象，比如foo.call(this)，再就是隐式绑定，this会指向调用方法的对象，比如obj.foo()，再来是默认绑定，this会指向undefined(严格)/(非严格)，最后是箭头函数，this会指向外层作用域this，()->this。

**优先级高的规则赢**：`new` > 显式 > 隐式 > 默认。
箭头函数比较特殊，它不遵循前面4条规则，而是词法绑定，所以要单独列出来说。new呢，是最高优先级：

```js
function Foo(name) {
  this.name = name
}

const obj = new Foo('张三')
console.log(obj.name)  // '张三'
```

我们在typecsriptteam.native-preview中可以看看Function的定义：

```ts
interface FunctionConstructor {
    /**
     * Creates a new function.
     * @param args A list of arguments the function accepts.
     */
    new (...args: string[]): Function;
    (...args: string[]): Function;
    readonly prototype: Function;
}

declare var Function: FunctionConstructor;
```

new Function()和 Function()效果一样，都返回新函数，这个是Function的特殊之处，Function既是构造函数也是普通函数。readonly prototype: Function 表示Function.prototype是不可重新赋值的，表示Function.prototype是不可重新赋值。

### arguments

arguments是普通函数内部自动可用的一个**类数组对象**，包含了调用该函数时候传入的所有实参，他不是数组，但是长得像数组，可以按索引访问，也有length属性。

```js
function foo(a, b) {
    console.log(arguments);        // [1, 2, 3]（类数组）
    console.log(arguments.length); // 3
    console.log(arguments[0]);     // 1
    console.log(arguments[1]);     // 2
    console.log(arguments[2]);     // 3
}

foo(1, 2, 3);
```

而 fn: Function ， fn.length访问的就是这个方法至少需要多少个参数了，并且箭头函数也是有的，你可以访问得到。

### call实现

call的原有ts类型定义为：

```ts
/**
 * Calls a method of an object, substituting another object for the current object.
 * @param thisArg The object to be used as the current object.
 * @param argArray A list of arguments to be passed to the method.
 */
call(this: Function, thisArg: any, ...argArray: any[]): any;
```

先写个简单实现：

```ts
declare global {
  interface Function {
    mycall: (this: Function, thisArg: this, ...args: any[]) => any;
  }
}

Function.prototype.mycall = function
  (
    this: Function,
    thisArg: any,
    ...args: any[]
  ) {
  const key = Symbol('function')
  thisArg = thisArg ?? globalThis
  thisArg[key] = this
  try {
    return thisArg[key](...args)
  } finally {
    delete thisArg[key]
  }
}
```

请注意，我们的实现可以给函数调用，但是Object不能调用它，因为Object是全局构造函数。疑？Object也带了个函数啊，是的，确实是可以调用，LSP提醒也确实告诉我们里面有mycall可以用，但是你去调用就会发生有趣的事情。


```ts
Object.mycall(null, null)
```


![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798389957650-y1rrz0jv.webp)

Object本身是一个函数对象，可以访问mycall，但是我们第一个参数应该是thisArg，第二个参数才是后续普通参数才对。

看我们一开始定的参数，this是Function，表示调用mycall的时候，接受者应该是个函数对象，thisArg这里的this是多态this类型，表示参数类型是当前接受者的具体类型。

例如：

```ts
Object.mycall(null, null);
```

此时接收者是 `Object`，所以 `thisArg` 被要求是 `Object` 构造函数的类型，而不是 `null`。但我们希望 `call` 的第一个普通参数可以是任意值，包括 `null`、数字、字符串和对象。

所以这里应该写成：

```ts
export {};

declare global {
  interface Function {
    mycall: (this: Function, thisArg: any, ...args: any[]) => any;
  }
}
```

随后这个调用就可以实现了，第一个参数就是Object，是当前调用的目标函数，两个null，一个传递给目标函数的this，一个传递给目标函数的第一个普通参数。

这个可以当做教学版本，但是不等价与原生的call，原生的call还可以正确处理严格模式下的this；不需要临时向目标对象添加属性。

这是因为原生 `call` 最终调用的是函数对象内部的 `[[Call]]` 机制，而不是通过临时属性模拟调用。

总之总之！ call允许我们将函数对象本身和函数执行时期的this绑定解耦，使得调用者能够在调用的时候指定函数执行时候的this。

这个可以说就是bind的反向似的，我们马上来讲讲bind

### bind的实现

bind是提前指定this，返回一个新的函数，如

```ts
const sayHello = say.bind(person);

sayHello("Alice");
sayHello("Bob");
```

原来的method不会变，但是bind创建的新的函数对象；新函数内部保存原函数和预先绑定的this，以后调用新函数的时候，自动使用之前绑定的this。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798390910088-tk4bymti.webp)

我们可以从底层的视角来看看 bind 的实现机制。

规范中的 Bound Function 会保存几个关键内部状态：

- `[[BoundTargetFunction]]`：原始函数。
- `[[BoundThis]]`：预先绑定的 this 值。
- `[[BoundArguments]]`：预先绑定的参数。

总之，**Bound Function 保存的是调用所需的绑定信息。** 就像一个封装了目标方法、绑定了状态和参数的委托对象 **C#** `Func<>`

`Func<>` 可以保存一个可调用的函数引用，并通过 `Invoke` 执行。如果我们要模仿一下的话，可以这样写：

```cs
Func<string, string> Bind(
    Func<object, string, string> target,
    object thisArg,
    string greeting)
{
    return name => target(thisArg, $"{greeting} {name}");
}
```

这就很接近bind的思想了。

不过要记住：C# 委托的 `Target` 和 JavaScript 的 `[[BoundThis]]` 并不完全相同，后者是专门用于函数调用 `this` 绑定的内部槽。

实现：

```ts
Function.prototype.mybind =
  function (this: Function, thisArg: any, ...argArray: any[]) {
    const target = this
    const boundThis = thisArg
      const boundFn = function (...boundArgs : any[]) {
        return Reflect.apply(target, boundThis, [...boundArgs, ...argArray])
      }
    return boundFn
}

```

这里用`Reflect.apply`，是为了直接调用目标函数，并明确传递 `this` 和参数列表。

Reflect是js里提供的一个内置对象，和我们之前学习的`Function.prototype.call/apply/bind` 有很深的关系。它提供了一组方法，能让我们显式、统一的方式来执行js的底层对象操作。

其中的 `Reflect.apply` 和 `Reflect.construct`，恰好对应我们刚才讨论的两种函数调用机制。

原生的bind还支持new调用绑定函数，这其实是 `bind` 实现中一个非常重要的区别。`new` **调用会忽略 Bound Function 保存的** `[[BoundThis]]`**。**

刚才的实现不支持，无论外部怎么调用 `boundFn`，内部始终使用：

```js
Reflect.apply(target, boundThis, args);
```

`Reflect.apply` 永远是普通函数调用，不会执行构造调用。

因此：

```js
new boundFn();
```

并不会正确地模拟原生 `bind` 的构造行为。

在此基础上，我们可以判断是否当前调用是new的构造调用，并使用`Reflect.construct`：

```ts
Function.prototype.mybind =
  function (this: Function, thisArg: any, ...argArray: any[]) {
    const target = this
      const boundFn = function (this: any, ...boundArgs : any[]) {
        const args = [...boundArgs, ...argArray]
        if (new.target) {
          return Reflect.construct(target, args, new.target === boundFn
            ? target
            : new.target)
        }
        return Reflect.apply(target, thisArg, args)
      }
    return boundFn
}
```

最后那个三元运算符用于判断 **当绑定函数被** `new` **调用时，应该由谁决定新对象的原型？**

`Reflect.construct` 的第三个参数是 `newTarget`，它决定构造过程中使用哪个构造函数的 `prototype` 来确定新对象的原型，同时也会影响目标函数内部的 `new.target`。

```ts
function Person(this: any, name: string) {
  this.name = name;
}

const BoundPerson = Person.bind(null, "Alice");

const person = new BoundPerson();
```

进入 `boundFn` 时：

```ts
new.target === boundFn;
```

这是因为我们直接通过 `new BoundPerson()` 调用它。那么三元运算符：

```ts
new.target === boundFn ? target : new.target
```

就会选择：

```ts
target
```

也就是原函数 `Person`。最终相当于：

```ts
Reflect.construct(Person, ["Alice"], Person);
```

为什么这里选择 `Person`？

因为我们希望：

```ts
Object.getPrototypeOf(person) === Person.prototype;
```

也就是新对象具有原函数的原型关系。第二种就是通过继承的构造函数调用boundFn，看这个例子：

```ts
function Person(this: any, name: string) {
  this.name = name;
}

const BoundPerson = Person.bind(null, "Alice");

class Student extends BoundPerson {}

const student = new Student();
```

执行：

```ts
new Student();
```

进入 `boundFn` 时：

```ts
new.target === Student;
```

注意，这里并不是 `boundFn`！因此三元运算符选择：

```ts
new.target
```

也就是：

```ts
Student
```

最终相当于：

```ts
Reflect.construct(Person, ["Alice"], Student);
```

这样创建出来的对象就能保持正确的继承关系，因为实际发起构造调用的是派生类 `Student`。


这个语法看起来很奇怪，new.target这样的是js提供的一个特殊元属性，用于获取当前函数调用对应的构造目标，它最常见的用法就是判断函数是否是通过new或者其他构造调用机制来执行的。

```ts
function Person(name: string) {
  console.log(new.target);
  console.log(this);

  this.name = name;
}

Person("Alice");      // 普通调用
new Person("Alice");  // 构造调用
```

在普通调用里

```ts
new.target === undefined
```

没有构造调用。

new调用中

```ts
new.target === Person
```

```ts
function Person(this: any, name: string) {
  this.name = name;
}

const person = { name: "Alice" };

const BoundPerson = Person.bind(person, "Bob");
```

到这里，`bind` 已经创建了一个新函数，现在有两种调用方式。

**普通调用：**

```ts
BoundPerson();

console.log(person.name); // Bob
```

此时应该使用预先绑定的 `person` 作为 `this`。**构造调用：**

```ts
const instance = new BoundPerson();

console.log(instance.name); // Bob
console.log(instance === person); // false
console.log(instance instanceof Person); // true
```

这里就发生了变化：

- 不再使用绑定的 `person` 作为 `this`。
- 创建一个新的实例对象。
- 仍然使用预置参数 `"Bob"`。

因此，`bind` 必须区分这两种调用。

### new的实现

上面吗的内容吃透了之后，那么new的实现就十分简单了，new的过程也可以轻松理解了。

一个new的过程可以拆分为：

创建一个对象、执行构造函数并将新对象作为this，处理构造函数的返回值，如果构造函数显式返回一个对象，那么 `new` 返回这个对象；否则返回刚才创建的 `obj`。

```ts
function mynew<T>(ctor: new (...args: any[]) => T, ...args: any[]) {
    
}
```

belike。。。。

这个类型声明是真的有点神奇我认为。构造器可以声明 new ()，这个是ts的类型系统和js运行时之间的边界：

**一个值在 TypeScript 中被声明为构造函数类型，并不意味着它在运行时就能被** `new`**。** 真正决定能不能 `new` 的，是这个值在 JavaScript 运行时是否具有构造能力。

我们先看一个例子：

```ts
class Person {
  constructor(public name: string) {}
}

type Constructor = new (...args: any[]) => any;

function createInstance(ctor: Constructor) {
  return new ctor("Alice");
}

createInstance(Person);
```

这里的关键是：

```ts
type Constructor = new (...args: any[]) => any;
```

它不是普通的函数类型，而是 **构造签名**。 普通的调用签名和构造前面是不一样的！

TypeScript 用两种不同的签名描述函数对象的调用能力：

```ts
// 普通调用签名
type Callable = (...args: any[]) => any;

// 构造签名
type Constructor = new (...args: any[]) => any;
```

具体实现：

```js
function mynew<T>(ctor: new (...args: any[]) => T, ...args: any[]) {
  const obj = Object.create(ctor.prototype)
  const target = Reflect.apply(ctor, obj, args)
  return target !== null && (typeof target === 'object' || typeof target === 'function')
    ? target
    : obj
}
```

这个调用的是`[[Call]]`，而不是 `[[Construct]]`，在处理class的情况下，会出现错误，因为 `class` 构造器不允许通过普通函数调用的方式执行。

不过，如果我们直接使用 `Reflect.construct`，实际上就把 `new` 的核心构造工作交给引擎了，而不是自己模拟。

### 数组可以调用的方法

数组可以调用的函数分为实例方法，挂载到Array.prototype上的，数组可以直接使用。静态方法是挂载在Array的构造函数上的，通过Array.xxx调用。

实例方法：

|方法|作用|
|---|---|
|`push(...items)`|末尾添加，返回新长度|
|`pop()`|删除末尾，返回被删元素|
|`unshift(...items)`|开头添加，返回新长度|
|`shift()`|删除开头，返回被删元素|
|`splice(start, deleteCount, ...items)`|任意位置增删，返回被删元素数组|
|`reverse()`|反转，返回原数组|
|`sort(compareFn?)`|排序，返回原数组|
|`fill(value, start?, end?)`|填充，返回原数组|
|`copyWithin(target, start?, end?)`|内部复制，返回原数组|

|方法|作用|
|---|---|
|`concat(...items)`|合并，返回新数组|
|`slice(start?, end?)`|截取，返回新数组|
|`join(sep?)`|转字符串|
|`indexOf(item, from?)`|找索引，找不到返回 -1|
|`lastIndexOf(item, from?)`|从后找索引|
|`includes(item, from?)`|是否包含，返回 boolean|
|`find(cb)`|找第一个满足的元素|
|`findIndex(cb)`|找第一个满足的索引|
|`findLast(cb)`|从后找第一个满足的元素（ES2023）|
|`findLastIndex(cb)`|从后找索引（ES2023）|
|`filter(cb)`|过滤，返回新数组|
|`map(cb)`|映射，返回新数组|
|`flat(depth?)`|扁平化|
|`flatMap(cb)`|map + flat|
|`at(index)`|支持负数索引|
|`with(index, value)`|返回替换后的新数组（ES2023）|
|`toReversed()`|反转副本（ES2023）|
|`toSorted(cmp?)`|排序副本（ES2023）|
|`toSpliced(...)`|splice 副本（ES2023）|
静态方法：

|方法|作用|
|---|---|
|`Array.from(iterable, mapFn?, thisArg?)`|从类数组/可迭代对象创建数组|
|`Array.fromAsync(iterable)`|异步版 `from`（ES2023）|
|`Array.of(...items)`|用参数创建数组|
|`Array.isArray(x)`|判断是否数组|

 `Array` 是 `ArrayConstructor` ，这个可以在ts的lib.es5.d.ts里找，大致如下：
 
```ts
interface ArrayConstructor {
    new (arrayLength?: number): any[];
    new <T>(arrayLength: number): T[];
    new <T>(...items: T[]): T[];
    isArray(arg: any): arg is any[];
    from<T>(arrayLike: ArrayLike<T>): T[];
    of<T>(...items: T[]): T[];
    // ...
}

declare var Array: ArrayConstructor;
```

Array是ArrayConstructor类型的变量，它同时是函数。push在Array.prototype上：

```ts
interface Array<T> {
    push(...items: T[]): number;
    pop(): T | undefined;
    map<U>(cb: (v: T, i: number, arr: T[]) => U): U[];
    // ...
}

interface ArrayConstructor {
    // 静态方法
}

declare var Array: ArrayConstructor;
```

可以看到push是定义在`Array<T>`上的，对应Array.prototype上，所有数组实例共享。[]或者new Array()都可以得到Array实例。`[]`是语法糖，或者严格来说是数组字面量，由规范里的ArrayLiteral生产式定义。两者创建的对象原型链完全一样。

### 生成器与迭代器

[[生成器与迭代器]] 

### 流式操作

流式操作远不止“读取大文件”。围绕 **Web Streams API**（`ReadableStream`、`WritableStream`、`TransformStream`），可以构建出一整套**数据处理管道**

比如说，读取视频文件，你可以把流接到目标：

```ts
const response = await fetch('/video.mp4');
const writable = new WritableStream({
    write(chunk) {
        console.log('收到', chunk.length, '字节');
    }
});

await response.body.pipeTo(writable);
```

流可以经过转换器，body有个方法叫做pipeThrough，能够把字节转换为字符串，字符串转换为大写：

```ts
const response = await fetch('/data.txt');
const stream = response.body
    .pipeThrough(new TextDecoderStream())      // 字节 → 字符串
    .pipeThrough(new TransformStream({         // 字符串 → 大写
        transform(chunk, controller) {
            controller.enqueue(chunk.toUpperCase());
        }
    }));

for await (const chunk of stream) {
    console.log(chunk);
}
```

你甚至可以用tee把流直接一分为2交给两个消费者：

```ts
const response = await fetch('/data');
const [stream1, stream2] = response.body.tee();

// 两个消费者同时处理
stream1.pipeTo(new WritableStream({ write(c) { /* ... */ } }));
stream2.pipeTo(new WritableStream({ write(c) { /* ... */ } }));
```

#### 常用场景

解压操作gz；

```ts
const response = await fetch('/data.gz');
const stream = response.body
    .pipeThrough(new DecompressionStream('gzip'));

const text = await new Response(stream).text();
console.log(text);
```

压缩为gzip：

```ts
const stream = new Blob(['hello world'])
    .stream()
    .pipeThrough(new CompressionStream('gzip'));

const compressed = await new Response(stream).arrayBuffer();
```

文本接编码；

```ts
const response = await fetch('/data.txt');
const stream = response.body
    .pipeThrough(new TextDecoderStream());

for await (const chunk of stream) {
    console.log(chunk);  // 字符串
}

const stream = new ReadableStream({
    start(controller) {
        controller.enqueue('hello');
        controller.enqueue('world');
        controller.close();
    }
}).pipeThrough(new TextEncoderStream());
```

#### 流式数据格式解析

js里常见的流式处理的api有`ReadableStream`、`WritableStream`、`TransformStream` 这些。但是在学习的时候不能是直接去背诵这些，应该把它看做一个从底层数据表示、数据传输机制、到高层抽象接口逐步构建起来的系统。

流式操作的学习应该从流式API的设计哲学入手，为什么会出现Stream这个概念，为什么需要背压、管道、锁、取消和错误传播。

学习了这些之后，我们就去了解如何把底层的数据给包装成统一的流式接口，再然后是异步数据的传输和控制机制。

二进制的数据结构ArrayBuffer、SharedArrayBuffer、TypedArray、Uint8Array、DataView、字节序。

在学习Stream之前，必须了解几个数据结构之间的关系，js里 ArrayBuffer 能够给我提供一块原始的二进制内存，SharedArrayBuffer提供可以被多个执行上下文共享的内存。TypedArray以特定数值类型访问内存；Uint8Array以无符号8位整数访问内存，也就是逐字节访问；DataView灵活按照不同的类型、字节序读取和写入到内存；blob表示不可变的原始二进制数据；TextEncoder / TextDecoder 能够在字符串与UTF-8字节之间转换。

ArrayBuffer是内存，TypedArray是观察和操作内存的视图工具。

```ts
const buffer = new ArrayBuffer(8);

const bytes = new Uint8Array(buffer);
const ints = new Uint16Array(buffer);
const floats = new Float32Array(buffer);

bytes[0] = 255;
bytes[1] = 1;

console.log(bytes);
console.log(ints);
console.log(floats);
```

这三个TypedArray并不是三块独立的内存，都可以指向buffer，这个ArrayBuffer。它们只是用不同的数据类型解释同一组字节。

MDN对这种设计称为Buffer和View的分离，这样可以灵活操作底层的内存，也可以避免为每种数据类型设计完全独立的存储机制。
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Typed_arrays?utm_source=chatgpt.com

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798443749334-hsb1h4ni.webp)

我们要理解Uint8Array的重要性，看一组简单数据：

```ts
const buffer = new ArrayBuffer(4);
const bytes = new Uint8Array(buffer);

bytes[0] = 72;
bytes[1] = 101;
bytes[2] = 108;
bytes[3] = 108;
```

内存中可以理解为：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798443841986-b1qdd5y6.webp)

在流式操作里，我们经常使用Uint8Array，因为网络传输、文件读取、二进制协议等场景，本质上都是涉及字节序列。

例如HTTP的响应体可以逐个块地提供字节数据，JavaScript可以在完整文件下载之前开始处理这些数据。

https://developer.mozilla.org/zh-CN/docs/Web/API/Streams_API

>Stream API 允许 JavaScript 以编程方式访问从网络接收的数据流，并且允许开发人员根据需要处理它们。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798444187445-8kqns0wn.webp)

还有更多的优点——你可以检测流何时开始或结束，将流链接在一起，根据需要处理错误和取消流，并对流的读取速度做出反应。

假设我们通过js去下载一个100MB的文件：

```js
const response = await fetch("/large-file.bin");

const buffer = await response.arrayBuffer();
```

这段代码就可以发起HTTP的请求，等待响应数据读取完成，然后将响应体作为一个完整的ArrayBuffer返回，将完整的缓冲区交给后续代码处理。

但是这里存在问题，如果文件还没有下载完成，能不能先处理好已经下载的部分，例如：

- 下载了前 1 MB，就先解析这部分数据。
    
- 下载了接下来的 1 MB，继续解析。
    
- 不需要等待剩余的 98 MB。

这就是流式处理希望解决的问题。现在我们可以正式认识三个最重要的 API。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798444389840-irinvlek.webp)

第一个接口用于读取数据，典型的操作是getReader；第二个是转换数据，典型的是transform；第三个是写入数据，典型的是getWriter。

这不是说所有流都必须经过三个阶段。你可以单独读取，也可以直接写入，或者将它们连接成一条管道。

MDN 的 [Streams API 总览](https://developer.mozilla.org/zh-CN/docs/Web/API/Streams_API?utm_source=chatgpt.com) 对这三类接口有完整介绍。

现在我们来找用于测试的网站，Hetzner Test Files 就比较不错，不同地区都有测试服务器。这样我们可以稳定地观察 `Uint8Array` Chunk、读取进度和背压。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798444545861-x2he4wee.webp)

我们写个下载10MB的程序：

```ts
async function streamDownload(url: string) {
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`HTTP Error: ${response.status}`)
  }
  const reader = response.body!.getReader()
  let totallBytes = 0
  let chunkCount = 0
  while (true) {
    const { value, done } = await reader.read()
    if (done) break;
    totallBytes += value.byteLength
    chunkCount++
    console.log({
      chunkCount,
      chunkSize: value.byteLength,
      totallBytes,
      type: value.constructor.name
    })
  }

  console.log('Download completed:', { totallBytes, chunkCount})
}

streamDownload("https://cdn.truefilesize.com/test/test-10mb.bin?utm_source=chatgpt.com");

...

  totallBytes: 10422693,
  type: 'Uint8Array'
}
{
  chunkCount: 710,
  chunkSize: 16384,
  totallBytes: 10439077,
  type: 'Uint8Array'
}
{
  chunkCount: 711,
  chunkSize: 16384,
  totallBytes: 10455461,
  type: 'Uint8Array'
  totallBytes: 10471845,
  type: 'Uint8Array'
}
{
  chunkCount: 713,
  chunkSize: 13915,
  totallBytes: 10485760,
  type: 'Uint8Array'
}

```

```
fetch(url)
   │
   ▼
Response
   │
   └── body
         │
         ▼
   ReadableStream<Uint8Array>
         │
         │ getReader()
         ▼
   ReadableStreamDefaultReader
         │
         │ read()
         ▼
   Promise<ReadableStreamReadResult<Uint8Array>>
         │
         ▼
   { value, done }
```

getReader创建了读取器，来消费原有的可读流，`ReadableStream` 是数据流本身，`ReadableStreamDefaultReader` 是消费者与这个流交互的接口。

在我们node.js的fetch实现中，我们可以看到：

```ts
ReadableStream<Uint8Array<ArrayBuffer>>
```

每个数据块都是基于ArrayBuffer的Uint8Array视图。所以：

```ts
const response = await fetch(url);

const body = response.body;
```

`body` 并不是完整的 10 MB 文件，而是一个能够持续提供字节块的异步数据源接口。

>注意，TypeScript 类型只是静态描述；运行时真正决定读取行为的是 Web Streams API 的实现。

不错，那么配合fs，我们就可以实现文件下载了，我们可以获取到了一块数据之后使用fs创建并在结尾处写入。


```ts
import { createWriteStream } from 'node:fs'
import { once } from "node:events";

async function streamDownload(url: string, outputPath: string) {
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`HTTP Error: ${response.status}`)
  }

  if (!response.body) {
    throw new Error("Response body is empty");
  }

  const reader = response.body!.getReader()
  const writer = createWriteStream(outputPath)
  let writerError: Error | undefined;
  let totallBytes = 0
  let chunkCount = 0
  while (true) {
    const { value, done } = await reader.read()
    if (done) break;
    if (writerError) throw writerError
    const canContinue = writer.write(value)
    totallBytes += value.byteLength
    chunkCount++
    console.log({
      chunkCount,
      chunkSize: value.byteLength,
      totallBytes,
      type: value.constructor.name
    })
    if (!canContinue) await once(writer, 'drain')
  }
  const finishPromise = once(writer, 'finish')
  writer.end()
  await finishPromise
  console.log('Download completed:', { totallBytes, chunkCount})
}

streamDownload("https://cdn.truefilesize.com/test/test-10mb.bin?utm_source=chatgpt.com", '1.bin');
```

我们用once监听事件。

```ts
await once(writer, 'drain');
```

注册一个drain事件的监听器，当前异步函数暂停在了await，当drain事件发生的时候promise就完成了，异步函数就会继续执行。

这让传统的事件驱动模型可以自然地与 `async/await` 配合。

drain是缓冲区恢复可写，

```ts
const canContinue = writer.write(value);

if (!canContinue) {
  await once(writer, 'drain');
}
```

write的返回值并不代表数据是否写入成功，而是表示当前是否可以继续向writable写入数据，true是缓冲区尚未达到背压阈值，可以继续写入；false是缓冲区到了超过高水位，应该暂停写入。

当底层逐渐处理掉缓冲区中的数据，缓冲区恢复到可以继续写入的状态时，就会触发 `drain`

finish表示所有写入任务都完成了：

```ts
const finishPromise = once(writer, 'finish');

writer.end();

await finishPromise;
```

writable的写入生命周期就正常结束了。

这样断点续传的实现也就可以轻松来实现了。要考虑服务器是否是支持断点续传功能的，应该看看在断点处请求的时候：

```http
GET /test-10mb.bin HTTP/1.1
Range: bytes=5242880-
```

看服务器支不支持Range，如果支持的话，就会返回：

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 5242880-10485759/10485760
```
`206` 表示服务器返回的是部分内容，而不是完整文件。


```ts
import { createWriteStream } from "node:fs";
import { once } from "node:events";

async function streamDownload(
  url: string,
  outputPath: string
) {
  const pauseAt = 5 * 1024 * 1024; // 5 MiB
  let totalBytes = 0;
  let chunkCount = 0;
  let interrupted = false;

  // 第一次创建文件，后续追加写入
  const writer = createWriteStream(outputPath, {
    flags: "w"
  });

  let writerError: Error | undefined;

  writer.on("error", (error) => {
    writerError = error;
  });

  try {
    while (true) {
      // 第二次请求携带 Range
      const headers: Record<string, string> = {};

      if (interrupted) {
        headers.Range = `bytes=${totalBytes}-`;
      }

      const response = await fetch(url, { headers });

      if (!response.ok) {
        throw new Error(`HTTP Error: ${response.status}`);
      }

      // 验证服务器是否支持断点续传
      if (interrupted) {
        if (response.status !== 206) {
          throw new Error("Server does not support HTTP Range");
        }

        const contentRange =
          response.headers.get("content-range");

        if (!contentRange?.startsWith(`bytes ${totalBytes}-`)) {
          throw new Error("Invalid Content-Range");
        }

        console.log("Resume download:", contentRange);
      } else if (response.status !== 200) {
        throw new Error("Unexpected initial response status");
      }

      if (!response.body) {
        throw new Error("Response body is empty");
      }

      const reader = response.body.getReader();
      let reachedEOF = false;

      try {
        while (true) {
          const { value, done } = await reader.read();

          if (done) {
            reachedEOF = true;
            break;
          }

          if (writerError) throw writerError;

          let chunk = value;

          // 第一次下载达到 5 MiB 时精确截断
          if (!interrupted && totalBytes + chunk.byteLength >= pauseAt) {
            const remaining = pauseAt - totalBytes;
            chunk = chunk.subarray(0, remaining);
          }

          const canContinue = writer.write(chunk);

          totalBytes += chunk.byteLength;
          chunkCount++;

          console.log({
            chunkCount,
            chunkSize: chunk.byteLength,
            totalBytes
          });

          if (!canContinue) {
            await once(writer, "drain");
          }

          // 达到断点，取消当前读取
          if (!interrupted && totalBytes >= pauseAt) {
            console.log("Reached 5 MiB, interrupting...");
            interrupted = true;

            await reader.cancel();
            break;
          }
        }
      } finally {
        reader.releaseLock();
      }

      if (reachedEOF) {
        break;
      }

      // 第一次中断后，回到外层 while，
      // 使用 Range 请求继续下载
    }

    const finishPromise = once(writer, "finish");
    writer.end();
    await finishPromise;

    console.log("Download completed:", {
      totalBytes,
      chunkCount
    });

  } catch (error) {
    writer.destroy();
    throw error;
  }
}

streamDownload(
  "https://cdn.truefilesize.com/test/test-10mb.bin",
  "./resume.bin"
).catch(console.error);

```

到这里，流式操作的网络处理就完结了！


#### 音视频处理

音频流式

```ts
const response = await fetch('/audio.mp3');
const audioContext = new AudioContext();
const source = audioContext.createMediaStreamSource(
    new MediaStream([/* ... */])
);
```

视频流式录制：

```ts
const stream = await navigator.mediaDevices.getUserMedia({ video: true });
const recorder = new MediaRecorder(stream);

const writable = new WritableStream({
    write(chunk) {
        // 把录制的数据块上传或保存
    }
});

recorder.ondataavailable = (e) => {
    writable.getWriter().write(e.data);
};
```


vueuse提供了两个处理web worker的组合式函数：useWebWorker和useWebWorkerFn，分别对应托管现成Worker脚本和直接包装函数体两种场景。


```ts
import { useWebWorkerFn } from '@vueuse/core'

const { workerFn } = useWebWorkerFn((numbers) => {
  // 这里是耗时的重计算
  return numbers.sort((a, b) => a - b)
})

// 调用 workerFn，返回 Promise
const sorted = await workerFn(hugeArray)

```

### 闭包的实现

闭包主要是通过上下文对象和作用域链实现的，**内部函数引用了外部函数的变量的时候**，v8会把这些变量从栈上搬到堆上的上下文对象中，这样内部的函数可以通过作用域链来访问它们。正常情况下函数执行的时候局部变量会分配在调用栈上，函数一旦返回，变量就会随着栈帧一起销毁。但是闭包会打破这个规则，v8发现一个内部函数引用了外部函数变量，那么就让这个变量在外部函数返回后仍需存活，v8会把这些被引用的变量以及可能其他被引用的变量从栈提升到堆上，封装成一个上下文对象。

可以把上下文理解为一个特殊的环境记录，用来保存那些需要活过外部函数生命周期的变量。每个函数对象内部都有一个隐藏的 `[[Environment]]`槽，称为Scope内部属性，当函数被创建的时候，这个属性会指向它定义时候所处的词法环境，也就是外层context对象。闭包执行并需要访问外部的变量，v8就会沿着这条链去找。

v8不会盲目保存所有变量，而是依靠惰性解析，v8首次解析代码的时候遇到**函数声明**会跳过其内部代码，**只生成顶层的AST和字节码**，然后进行静态分析，只把内部函数实际引用的变量提升到上下文对象，而不是外部函数所有的局部变量，如果某个变量没有被闭包引用，他依然留在栈上，执行完销毁。

结合之前的js核心运行机制可以推断出：

词法环境和变量环境是抽象概念，v8层面，它们会被具象化为context对象，变量提升到context对象，**发生在外层函数执行的时候**，而不是内层函数查找的时候。V8 在编译外层函数时，就已经通过**静态分析**知道了 哪些变量会被内层函数引用，这些变量应该放在上下文的哪个槽位，所以外层函数一执行，V8 就直接在堆上创建 Context，把这些变量放进去。内层函数创建时，直接拿到这个 Context 的引用。

静态分析和逃逸分析

静态分析和逃逸分析是包含关系：

```
编译优化
  ├── 静态分析（Static Analysis）        ← 大类：编译期分析代码性质
  │     ├── 逃逸分析（Escape Analysis）   ← 子类：分析变量是否“逃逸”
  │     ├── 死代码消除
  │     ├── 常量折叠
  │     └── 内联分析
  └── 动态分析（Dynamic Analysis）        ← 运行时分析
```

静态分析是“在编译期分析代码性质”的总称，逃逸分析是其中专门用来判断“变量是否会逃出当前作用域”的技术。逃逸本意是指一个变量或者对象的生命周期是否会超出它被创建时的作用域，变量只在当前函数内使用，函数返回即销毁就叫做不逃逸，反之就是逃逸到堆。变量被传递到其他线程就叫做逃逸到其他线程。

### GC机制

js的垃圾回收是引擎自动管理内存的机制，负责识别并回收不再被使用的内存，防止内存泄漏，v8的gc策略是分代回收+增量标记+并发清理的组合策略。

gc不关心这个变量叫什么，只关心这个对象还能不能访问到，从根对象出发，沿着引用链遍历，**能达到的对象就是可达的**，不能达到的就是不可达，会被回收掉。

根对象包括了window/globalThis，调用栈上的变量（当前执行函数的局部变量、参数）。闭包捕获的变量、DOM引用。

v8把堆内存分为了新生代和老生代，针对不同生命周期采用不同策略，新生代比较小可能就1-8MB，老生代比较大，可能几百MB甚至GB，新生代的生命周期比较短，老生代周期比较长。

新生代使用Scavenge复制算法进行回收，老生代使用mark-sweep+mark-compact。把新生代分为两个半区：**From 空间**和**To 空间**。

```
From 空间（使用中）    To 空间（空闲）
┌─────────────┐      ┌─────────────┐
│ 活对象       │      │             │
│ 死对象       │      │             │
└─────────────┘      └─────────────┘
```

从根出发，标记from空间中的活对象，把活对象复制到To空间，清空From空间，交换From和To的对象，如果对象经过多次 Scavenge 仍然存活，会被**晋升到老生代**。

分代思想是个很成熟的模型，就像CLR也是采用的三代模型的gc回收。第一代充当缓冲区，短期存活的对象有机会再0代回收后被快速清理，而不必升到2代，clr有大型对象堆LOH，任何大于85KB的对象会直接分配到LOH上，并被标记为2代， 它**只在完全 GC（第 2 代回收）时才会被清理**，且**默认不会被压缩**[](https://github.com/rambhawan/Computer-Compiler-Lang/blob/825822d3e676b2dc5a93d649ae8a4555cb606b93/Pro%20.Net%20Performance.pdf?_x_output_type_b6db407c4_=embedded_pdf#53#19)[](https://m.yisu.com/zixun/102253.html)。这是因为移动大对象内存的代价很高，V8 没有专门的 LOH，所有对象都在新生代或老生代中处理。
### TS的类型

在ts之中，函数会被看做值，类型是函数类型(x: number) => string。方法是对象里的函数属性，类型也是函数类型。类方法是类原型上的函数，类型也是函数类型。因此可以推理得出：方法的泛型 = 函数类型的泛型，不是所有方法都有独立的类型系统。

泛型参数 `<T>`可以写在函数签名上，而不是写在类型别名/接口/类上。我们知道泛型有两种写法：

```ts
type Box<T> = {
    value: T;
};
//   ^^^ T 是 Box 的类型参数
const b: Box<number> = { value: 1 };   // 用类型时确定 T

function identity<T>(x: T): T {
    //           ^^^ T 是函数的类型参数
    return x;
}
identity<number>(1);   // 调用函数时确定 T
```

两种泛型位置不同，分别叫做类型级泛型和调用级泛型。

### Ts的基本模式

ts有个非常常见的模式，使用interface来描述实例，一份interface描述构造函数并且包含静态方法，然后class同时满足。

我们使用的Array Function Promise全都是按照这个模式来编写的：

```ts
// 1. 实例接口
interface User {
    name: string;
    age: number;
    greet(): string;
}

// 2. 构造函数接口（含静态方法）
interface UserConstructor {
    new (name: string, age: number): User;   // 构造签名
    create(name: string, age: number): User; // 静态方法
    readonly MAX_AGE: number;                 // 静态属性
}

// 3. 类实现两者
class UserImpl implements User {
    static MAX_AGE = 150;
    
    constructor(public name: string, public age: number) {}
    
    greet() {
        return `Hi, I'm ${this.name}`;
    }
    
    static create(name: string, age: number): User {
        return new UserImpl(name, age);
    }
}

// 4. 用构造函数接口约束类本身
const UserClass: UserConstructor = UserImpl;   // ✅
```

这样的方式可以让我们解耦接口和实现，还支持依赖注入、工厂函数和类统一。以及还忘记提了，可以仿照Promise一样，使用declare var Promise: PromiseConstructor

这是lib.es2015.promise.d.ts里的做法，用一个var声明把值（构造函数）和类型（实例）分开，这个是ts声明库类型时的经典模式。


```ts
// ===== 1. 实例接口 =====
interface Promise<T> {
    then<TResult1 = T, TResult2 = never>(
        onfulfilled?: ((value: T) => TResult1 | PromiseLike<TResult1>) | null,
        onrejected?: ((reason: any) => TResult2 | PromiseLike<TResult2>) | null
    ): Promise<TResult1 | TResult2>;
    catch<TResult = never>(
        onrejected?: ((reason: any) => TResult | PromiseLike<TResult>) | null
    ): Promise<T | TResult>;
    finally(onfinally?: (() => void) | null): Promise<T>;
    readonly [Symbol.toStringTag]: string;
}

// ===== 2. 构造函数接口 =====
interface PromiseConstructor {
    readonly prototype: Promise<any>;
    
    // new 签名
    new <T>(
        executor: (
            resolve: (value: T | PromiseLike<T>) => void,
            reject: (reason?: any) => void
        ) => void
    ): Promise<T>;
    
    // 静态方法
    resolve(): Promise<void>;
    resolve<T>(value: T | PromiseLike<T>): Promise<T>;
    reject<T = never>(reason?: any): Promise<T>;
    all<T extends readonly unknown[] | []>(values: T): Promise<...>;
    race<T>(values: Iterable<T | PromiseLike<T>>): Promise<T>;
    allSettled<T>(values: Iterable<T | PromiseLike<T>>): Promise<...>;
    any<T>(values: Iterable<T | PromiseLike<T>>): Promise<T>;
}

// ===== 3. 用 declare var 声明"值" =====
declare var Promise: PromiseConstructor;
```

这种三段式方法很有用，declare var....这种一般用来告诉ts运行时有个全局变量叫做Promsie，类型为PromiseConsturctor，但是声明不会生成代码，如果没有declare的话，ts就把他当做变量声明了，导致结果就是编译成js，代码执行，全局Promise覆盖为undefined。