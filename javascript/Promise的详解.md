---
date: 2026-12-27
tags:
  - javascript
  - promise
  - typescript
---
TypeScript的官方将Promise的类型声明给拆分为了多个.d.ts文件，并不是把Promise的实现拆分为多个模块，这个是按照ECMA的标准实现的。以实现不同版本新增的语言标注能力，逐步扩展Promise的类型定义。

这个和JavaScript的原型链是两回事，不过后面有机会可以联系在一起，TypeScript 的 `lib.*.d.ts` 是标准库类型声明文件。它们描述JavaScript的运行环境提供了哪些API，以及这些API的参数、返回值和类型关系，比如：

- `lib.es2015.promise.d.ts`：ES2015 引入的 Promise 基础 API。
- `lib.es2018.promise.d.ts`：ES2018 对 Promise 相关类型的扩展。
- `lib.es2020.promise.d.ts`：ES2020 的 Promise 扩展。
- `lib.es2021.promise.d.ts`：ES2021 引入的 `Promise.any()` 等能力。
- `lib.es2024.promise.d.ts`：ES2024 的 Promise 扩展。
- `lib.es2025.promise.d.ts`：ES2025 引入的 Promise 新能力。

因此，这样的拆分就可以根据不同ecma版本来提供不同api，新标准只需要声明新增的API，不必重复定义整个Promise，ts也可以根据target和lib的配置来选择需要的标准库声明。

以Promise的声明为例，这个是基础的声明

```ts
interface Promise<T> {
    /**
     * Attaches callbacks for the resolution and/or rejection of the Promise.
     * @param onfulfilled The callback to execute when the Promise is resolved.
     * @param onrejected The callback to execute when the Promise is rejected.
     * @returns A Promise for the completion of which ever callback is executed.
     */
    then<TResult1 = T, TResult2 = never>(onfulfilled?: ((value: T) => TResult1 | PromiseLike<TResult1>) | undefined | null, onrejected?: ((reason: any) => TResult2 | PromiseLike<TResult2>) | undefined | null): Promise<TResult1 | TResult2>;

    /**
     * Attaches a callback for only the rejection of the Promise.
     * @param onrejected The callback to execute when the Promise is rejected.
     * @returns A Promise for the completion of the callback.
     */
    catch<TResult = never>(onrejected?: ((reason: any) => TResult | PromiseLike<TResult>) | undefined | null): Promise<T | TResult>;
}
```

这里是实例接口的`Promise<T>`，因此可以看得出，一个Promise的实例是thenable、catch的能力的。不慌着看懂，我们接下来去看构造器：


```ts
/// <reference no-default-lib="true"/>

interface PromiseConstructor {
    /**
     * A reference to the prototype.
     */
    readonly prototype: Promise<any>;

    /**
     * Creates a new Promise.
     * @param executor A callback used to initialize the promise. This callback is passed two arguments:
     * a resolve callback used to resolve the promise with a value or the result of another promise,
     * and a reject callback used to reject the promise with a provided reason or error.
     */
    new <T>(executor: (resolve: (value: T | PromiseLike<T>) => void, reject: (reason?: any) => void) => void): Promise<T>;

    /**
     * Creates a Promise that is resolved with an array of results when all of the provided Promises
     * resolve, or rejected when any Promise is rejected.
     * @param values An array of Promises.
     * @returns A new Promise.
     */
    all<T extends readonly unknown[] | []>(values: T): Promise<{ -readonly [P in keyof T]: Awaited<T[P]>; }>;

    // see: lib.es2015.iterable.d.ts
    // all<T>(values: Iterable<T | PromiseLike<T>>): Promise<Awaited<T>[]>;

    /**
     * Creates a Promise that is resolved or rejected when any of the provided Promises are resolved
     * or rejected.
     * @param values An array of Promises.
     * @returns A new Promise.
     */
    race<T extends readonly unknown[] | []>(values: T): Promise<Awaited<T[number]>>;

    // see: lib.es2015.iterable.d.ts
    // race<T>(values: Iterable<T | PromiseLike<T>>): Promise<Awaited<T>>;

    /**
     * Creates a new rejected promise for the provided reason.
     * @param reason The reason the promise was rejected.
     * @returns A new rejected Promise.
     */
    reject<T = never>(reason?: any): Promise<T>;

    /**
     * Creates a new resolved promise.
     * @returns A resolved promise.
     */
    resolve(): Promise<void>;
    /**
     * Creates a new resolved promise for the provided value.
     * @param value A promise.
     * @returns A promise whose internal state matches the provided promise.
     */
    resolve<T>(value: T): Promise<Awaited<T>>;
    /**
     * Creates a new resolved promise for the provided value.
     * @param value A promise.
     * @returns A promise whose internal state matches the provided promise.
     */
    resolve<T>(value: T | PromiseLike<T>): Promise<Awaited<T>>;
}

declare var Promise: PromiseConstructor;
```

描述了全局Promise的构造器的类型，而不是Promise的实例本身，至此可以建立一个认识。Promise在ts的类型系统里，被拆分为了两个两个角色，分别是构造器的角色和实例的角色。

这里有两个完全不同的概念：

|声明|含义|
|---|---|
|`prototype: Promise<any>`|构造器的 `prototype` 属性，指向 Promise 实例的原型对象|
|`new <T>(...)`|描述如何通过 `new Promise(...)` 创建 Promise 实例|

例如

```ts
const promise = new Promise<number>((resolve, reject) => {
    resolve(100);
});
```

可以理解为Promise是构造器对象，new Promise就是调用构造器，然后构造器创建了一个Promise实例。实例的类型就是`Promise<number>`，实例通过原型链访问 `Promise.prototype` 上的方法，例如 `then`、`catch` 和 `finally`。

结合我们脑袋里仅剩下的一点原型链的知识：

```ts
const promise = new Promise((resolve) => {
    resolve(100);
});

console.log(promise.__proto__ === Promise.prototype); // true

console.log(Promise.prototype.constructor === Promise); // true

console.log(Object.getPrototypeOf(Promise) === Function.prototype); // true
```

`__proto__`  不是一个普通对象实例上会有的一个属性，是一个历史遗留的访问器属性。它通过的 getter 和 setter 操作对象内部的 `[[Prototype]]`。

```ts
const obj = {};

console.log(obj.__proto__ === Object.prototype); // true
```

我们可能会想当然以为obj内部有个 `__proto__` ，保存了`Object.prototype`。

实际上呢，是因为js对象里有一个规范的内部属性：

```js
[[Prototype]]
```

它才是真正保存对象原型引用的内部属性。

`__proto__` 的 getter 和 setter 定义在哪里？它实际上定义在：

```js
Object.prototype
```

你可以验证：

```js
const descriptor = Object.getOwnPropertyDescriptor(
    Object.prototype,
    "__proto__"
);

console.log(descriptor);
```

有点像Promise，像就对了。Object和Promise一样，都可以看做js中的内置构造器，都具有prototype的属性，用来关联实例的原型对象。

```js
const obj = new Object();

console.log(obj.__proto__ === Object.prototype); // true
console.log(Object.getPrototypeOf(obj) === Object.prototype); // true
```

不过`Object()` 和 `new Object()` 都可以调用，而且行为大体相同。另外，`Object` 与 `Promise` 有一个重要区别：

Object可以不传参数创建普通对象，也可以根据传入值来返回对应对象，Promise必须传入executor函数，并且创建具有Promise内部状态的实例。

**Object.prototype** 你可以查看：

```js
console.log(Object.getOwnPropertyNames(Object.prototype));
```

```json
[
    "constructor",
    "__defineGetter__",
    "__defineSetter__",
    "hasOwnProperty",
    "__lookupGetter__",
    "__lookupSetter__",
    "isPrototypeOf",
    "propertyIsEnumerable",
    "toString",
    "valueOf",
    "__proto__",
    "toLocaleString"
]
```
而且Object构造器体内还有个静态方法create，作用是创建一个对象，并显示指定对象的`[[Prototype]]`，这和 `new Object()` 有一个很重要的区别。

```js
const prototype = {
    name: "Prototype",
    sayHello() {
        console.log("Hello");
    }
};

const obj = Object.create(prototype);

console.log(obj.name); // "Prototype"
obj.sayHello();        // "Hello"

console.log(
    Object.getPrototypeOf(obj) === prototype
); // true
```

我们将obj的内部 `[[Prototype]]` 设置为 `prototype`，`obj` 自身并没有 `name` 和 `sayHello`，4. 访问这些属性时，通过原型链找到 `prototype` 上的属性。

我们，发现，引用原型链上的方法竟然使用的是 . ，这个有点不符合直觉，**JavaScript 中** `.` **和** `[]` **都会沿着原型链查找属性**。

如果只想去访问自身的属性的话，我们只能用js提供的hasOwn方法，这个在Object构造器上：

```js
const parent = {
    parentMethod() {}
};

const child = Object.create(parent);

child.ownMethod = function () {};

console.log(Object.hasOwn(child, "ownMethod"));    // true
console.log(Object.hasOwn(child, "parentMethod")); // false
```

我们可以很轻松地找到ts标准库描述普通对象实例的接口Object的声明：


```ts
interface Object {
    /** The initial value of Object.prototype.constructor is the standard built-in Object constructor. */
    constructor: Function;

    /** Returns a string representation of an object. */
    toString(): string;

    /** Returns a date converted to a string using the current locale. */
    toLocaleString(): string;

    /** Returns the primitive value of the specified object. */
    valueOf(): Object;

    /**
     * Determines whether an object has a property with the specified name.
     * @param v A property name.
     */
    hasOwnProperty(v: PropertyKey): boolean;

    /**
     * Determines whether an object exists in another object's prototype chain.
     * @param v Another object whose prototype chain is to be checked.
     */
    isPrototypeOf(v: Object): boolean;

    /**
     * Determines whether a specified property is enumerable.
     * @param v A property name.
     */
    propertyIsEnumerable(v: PropertyKey): boolean;
}
```
`interface Object` **描述的是** `Object.prototype` **提供给普通对象实例的成员，而不是** `Object` **构造器本身。**

它描述了普通对象可以使用的实例成员。

这些成员大部分都能在 JavaScript 的 `Object.prototype` 上找到。


![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798362990329-hbi1o6y3.webp)

`Promise.prototype` 是实例的原型对象；`Promise.__proto__`是构造器自身的原型，也就是 `Function.prototype`。`Promise.prototype.constructor` 返回的是Promise构造器

为什么PromiseConstructor需要声明new？因为TypeScript需要知道Promise是一个可以被new调用的构造器，在类型层面：

```ts
interface PromiseConstructor {
    new <T>(
        executor: (
            resolve: (value: T | PromiseLike<T>) => void,
            reject: (reason?: any) => void
        ) => void
    ): Promise<T>;
}
```

这里的 `new` 是 TypeScript 的构造签名。它表达了一个类型映射：

$$
\text{executor}: T \rightarrow \text{Promise<T>} 
$$

OK，整理一下，Promise就是一个内置构造器函数对象，在JS里我们叫做Function Object，它的原型链最终会到达Function.prototype上，也就是FunctionConstructor里面的prototype指向的原型链对象：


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
```

然后prototype指向：

```ts
/**
 * Creates a new function.
 */
interface Function {
    /**
     * Calls the function, substituting the specified object for the this value of the function, and the specified array for the arguments of the function.
     * @param thisArg The object to be used as the this object.
     * @param argArray A set of arguments to be passed to the function.
     */
    apply(this: Function, thisArg: any, argArray?: any): any;

    /**
     * Calls a method of an object, substituting another object for the current object.
     * @param thisArg The object to be used as the current object.
     * @param argArray A list of arguments to be passed to the method.
     */
    call(this: Function, thisArg: any, ...argArray: any[]): any;

    /**
     * For a given function, creates a bound function that has the same body as the original function.
     * The this object of the bound function is associated with the specified object, and has the specified initial parameters.
     * @param thisArg An object to which the this keyword can refer inside the new function.
     * @param argArray A list of arguments to be passed to the new function.
     */
    bind(this: Function, thisArg: any, ...argArray: any[]): any;

    /** Returns a string representation of a function. */
    toString(): string;

    prototype: any;
    readonly length: number;

    // Non-standard extensions
    arguments: any;
    caller: Function;
}
```

你去ide里打开，然后输出Promise.bind，看看是不是：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798365266070-j588dlgq.webp)

然后发现了一个奇怪的点，Function的原型链对象上的prototype指向的是any，以及已经找不到constructor属性了。

在 TypeScript 的 `lib.es5.d.ts` 中，可以找到类似这样的声明

```ts
interface Function {
    /**
     * Returns the prototype of the function.
     */
    readonly prototype: any;

    // ...
}
```

这里的Function是函数对象的实例接口，我们平常function声明的就是函数对象，不等同于Function构造器本身。

```ts
// 方式一：函数声明
function foo() {
    return 100;
}

// 方式二：函数表达式
const bar = function () {
    return 200;
};

// 方式三：Function 构造器
const baz = new Function("return 300");
```

这三种方式创建的都是函数对象，只是创建机制不一样，你看注释。

js里函数也是对象，所以这里三个创建的函数都是对象，具体来说是有调用能力的对象，`Function` 本身也是一个函数对象，而且它是一个构造器。

```ts
const foo = new Function("a", "b", "return a + b");

console.log(foo(10, 20)); // 30

console.log(
    Object.getPrototypeOf(foo) === Function.prototype
); // true
```
而且有个很细节的问题，Promise的实例对象模型上没有像Function一样有prototype。

**Promise 实例没有** `prototype`**，不是因为它继承了** `Object`**，而是因为** `prototype` **属性本来就不是所有对象都会拥有的属性。它主要存在于具有相应构造能力的函数对象上。**

**Function 类型的实例有 prototype** 的原因是：

```ts
function Foo() {}

console.log(Foo.prototype); // 一个对象
```
因此，JavaScript 为它提供了一个 `prototype` 属性，用于指定通过 `new Foo()` 创建的实例的原型。

```ts
const instance = new Foo();

console.log(
    Object.getPrototypeOf(instance) === Foo.prototype
); // true
```
这里的 `prototype` 是构造器函数对象上的属性，不是实例自动拥有的属性。

Promise也是一样，

```ts
const promise = new Promise(resolve => {
    resolve(100);
});
```
你可以分别检查：

```ts
console.log(Promise.prototype); // 存在

console.log(promise.prototype); // undefined

console.log(promise.__proto__ === Promise.prototype); // true
```

但是**Promise 实例不需要 prototype**，因为实例的原型已经由构造器确定了。

我们可以把关系写成：
$$

 Promise.prototype \xrightarrow{\text{被实例引用}} promise.[[Prototype]] 
$$

Promise 实例只需要通过原型链访问 `then()`、`catch()`、`finally()`，并不需要再拥有一个 `prototype` 属性。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798366667650-evzfln9a.webp)

但要注意，`promise.hasOwnProperty("then")` 通常返回 `false`，因为 `then` 是定义在 `Promise.prototype` 上的，而不是实例自身的属性。

## class语法糖

大家都知道，在后期，javascript还是提供了class，但是Js的class并没有引入对象模型，他还是在现有的函数对象、原型链和构造机制上，提供了规范类语法。

不过要注意：它不只是简单地把 `function` 换了个名字。`class` 还引入了构造限制、严格模式、私有字段、静态成员等语言语义。

我们知道，在原先你要定义一个所谓的类，那就是要定义函数，来当做构造函数来使用：

```js
function Person(name) {
    this.name = name;
}

// 将方法挂载到原型对象上
Person.prototype.sayHello = function () {
    console.log(`Hello, I'm ${this.name}`);
};

const p1 = new Person("Alice");
const p2 = new Person("Bob");

p1.sayHello();
p2.sayHello();
```

最终原型链是：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798367084754-qwbsyoy8.webp)


在2015年的ES6引入了class之后：

```js
class Person {
    constructor(name) {
        this.name = name;
    }

    sayHello() {
        console.log(`Hello, I'm ${this.name}`);
    }
}

const p1 = new Person("Alice");
const p2 = new Person("Bob");
```

它看起来与传统构造函数非常不同，但观察运行时结构：

```js
console.log(typeof Person); // "function"

console.log(
    Object.hasOwn(Person.prototype, "sayHello")
); // true

console.log(
    Object.hasOwn(p1, "sayHello")
); // false

console.log(
    p1.sayHello === p2.sayHello
); // true
```

新瓶装旧酒罢了。

只是class里会有TDZ，和let、const的行为类似，不像传统函数声明可以在声明之前调用。这些都是 `class` 自己引入的语义，而不是简单的文本替换，详细请看MDN。

## ts里的异步类型设计

到这里我们已经学习好了原型链和promise的基本构造了，可以深入ts的类型系统里学习为什么要去设计一些异步类型，`Awaited<T>`、`PromiseLike<T>` 这些类型。

首先，为什么TypeScript不直接去使用`Promise<T>` **描述所有异步结果，而是还要设计** `PromiseLike<T>` **这样的抽象？**

这个问题实际上涉及 TypeScript 类型系统最重要的设计思想之一： 结构化类型系统

假设有一个异步函数：

```ts
async function getUser() {
    return {
        id: 1,
        name: "Alice"
    };
}
```

TypeScript 推断：

```
// Promise<{
//     id: number;
//     name: string;
// }>
```

那么我们现在需要编写一个函数，接收异步结果，并提取最终结果的类型。

最直观的设计可能是：

```ts
type MyAwaited<T> = T extends Promise<infer U> ? U : T;
```

```ts
type A = MyAwaited<Promise<string>>;
// string

type B = MyAwaited<Promise<number>>;
// number
```

看起来似乎没有啥问题，但是你不能只判断Promise啊，在js里有个概念叫做thenable，它并不一定就是真的通过new Promise创建的对象，只要对象具有符合Promise解析机制的then方法，那他就可以参与Promise额度异步协调：

```ts
const customPromiseLike = {
    then(resolve: (value: number) => void) {
        resolve(100);
    }
};
```

```ts
/**
 * Creates a new resolved promise.
 * @returns A resolved promise.
 */
resolve(): Promise<void>;
```

这个我们一般叫做鸭子类型。他不是原生的Promise，但是却被原生的Promise给接纳了：

```ts
Promise.resolve(customPromiseLike).then(value => {
    console.log(value); // 100
});
```
也就是说，Promise是一种具体的异步对象实现，Thenable是一种基于行为约定的对象，JavaScript的Promise解析机制可以接纳符合约定的Thenable。

如果 TypeScript 的类型系统只检查：

```ts
T extends Promise<infer U>
```

那么这个自定义对象就无法被正确识别为可解包的异步对象，这就是 `PromiseLike<T>` 存在的第一个重要原因。

我们现在专门拆解 `PromiseLike<T>`，重点看它为什么只定义 `then()`，以及 `then()` 的类型为什么这么复杂。

在 TypeScript 的标准库 `lib.es5.d.ts` 中，核心定义如下：

```ts
interface PromiseLike<T> {
    then<TResult1 = T, TResult2 = never>(
        onfulfilled?: (
            value: T
        ) => TResult1 | PromiseLike<TResult1> | null,
        onrejected?: (
            reason: any
        ) => TResult2 | PromiseLike<TResult2> | null
    ): PromiseLike<TResult1 | TResult2>;
}
```

never使用的次数真的挺低的，unknown比他还要高很多，但是`unknown` **和** `never` 并不是两个用途相似的类型，它们分别处于的是类型系统的两个极端。

unknown可以接受任意类型的值，但是使用之前需要收窄类型，比如：

```ts
function handle(value: unknown) {
    // value.toString(); // 类型错误

    if (typeof value === "string") {
        value.toUpperCase(); // OK
    }
}
```

它的设计理论：

>我允许你传入任何东西，但你不能在没有验证的情况下假设它是什么。

因此很适合json的解析结果、外部的api数据、不可信的输入、不确定类型的异常值。

never压根就不存在可以赋予的值。

```ts
let value: never;

// value = 100;     // 错误
// value = "hello"; // 错误
```

`never` 表示不可能出现的值。

所以看回去刚才的PromiseLike：

```ts
declare const p: PromiseLike<number>;

const result = p.then(value => {
    return value.toString();
});
```

我们没有传入失败回调。

因此：

```ts
TResult1 = string;
TResult2 = never;
```

最终：

```ts
PromiseLike<string | never>
```

而：

```ts
string | never
```

等价于：

```ts
string
```

所以最终结果就是：

```ts
PromiseLike<string>
```

如果默认是 `unknown`：

```ts
TResult2 = unknown;
```

那么结果会变成：

```ts
PromiseLike<string | unknown>
```

而：

```ts
string | unknown
```

等价于：

```ts
unknown
```

这样即使成功回调明确返回了 `string`，最终结果也会被扩大为 `unknown`。

不同 TypeScript 版本的声明可能存在细节差异。这里先分析它的核心结构。我们把它拆成三个部分：

```ts
interface PromiseLike<T> {

    // 1. 泛型参数
    // 2. then 方法的泛型参数和回调
    // 3. then 方法的返回值

}
```

PromiseLike自定义了then，这说明 JavaScript Promise 规范中的关键识别协议是 `then`，而不是 `instanceof Promise`。

因此 TypeScript 使用：

```ts
interface PromiseLike<T> {
    then(...): ...;
}
```

而不是要求它完整实现：

```ts
interface PromiseLike<T> {
    then(...): ...;
    catch(...): ...;
    finally(...): ...;
}
```

这体现了一个重要的设计原则：**接口只描述当前抽象所需要的行为契约。**

泛型T表示最终能够兑现的值，我们可以看最简单部分：

```ts
interface PromiseLike<T> {
    then(
        onfulfilled?: (value: T) => any
    ): any;
}
```

那么它的成功回调就应该接收：

```ts
(value: number) => any
```

也就是说：

```ts
promise.then(value => {
    // value: number
});
```

`T` 并不表示 PromiseLike 对象本身的类型，而是它成功兑现时提供的值的类型，这一点非常重要。

这里的 `onrejected` 是一个回调函数，它有三种可能的返回形式：

```ts
// 直接返回普通值
(reason) => string

// 返回另一个 PromiseLike
(reason) => PromiseLike<string>

// 返回 null
(reason) => null
```

`never` 是 `TResult2` 的默认类型参数，表示没有提供失败回调时，不需要将失败回调产生的结果类型纳入联合类型。

另外，`null` 是回调返回值类型中的一个允许选项，并不是表示 Promise 进入了某种特殊的失败状态。

即便reject之后还可以继续执行异步任务：

例如：

```ts
const p = Promise.reject("网络错误");

p.then(
    value => {
        console.log("成功:", value);
        return value;
    },
    reason => {
        console.log("失败:", reason);

        // 恢复失败状态，返回一个普通值
        return 100;
    }
).then(value => {
    console.log("继续执行:", value);
});
```

输出：

```
失败: 网络错误
继续执行: 100
```

这里发生了一个重要的状态转换：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798371004716-nnk82det.webp)

**原始 Promise 的状态不会改变，但** `then()` **会创建一个新的 Promise。**

因此，失败回调正常返回一个值时，新 Promise 就会变成 Fulfilled。

这是一种叫做异步状态机的计算模型，Promise 有三个不可逆的状态：

|状态|含义|
|---|---|
|Pending|等待结果|
|Fulfilled|成功完成|
|Rejected|失败完成|
![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798371039306-i9x3guzx.webp)

**Promise 链其实可以看作计算图**

```ts
const result = fetchUser()
    .then(user => getProfile(user.id))
    .then(profile => transform(profile))
    .catch(error => recover(error));
```

以抽象成：

```
fetchUser
    |
    v
getProfile
    |
    v
transform
    |
    v
recover（仅在前面出现拒绝时进入）
```

每一个 `then()` 都会产生一个新的 Promise，形成一条异步计算链，这也是为什么 `PromiseLike<T>` 的 `then()` 返回值仍然是 `PromiseLike<...>`：它必须能够继续参与下一轮异步组合。

## 构造器上的静态方法

race、all、any和allSettled都是构造器上的静态方法，它们实际上是在解决不同的**异步任务协调问题**。

这些方法不负责启动异步任务，而是负责协调一组已经提供给它们的Promise或者Thenable，并把多个异步结果给组合成一个新的Promise，例如：

```js
const p1 = fetch("/api/user");
const p2 = fetch("/api/config");

const result = Promise.all([p1, p2]);
```

fetch调用时候已经启动了请求，Promise.all 做的是等待并组合它们的结果；

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798372136069-d14w6oss.webp)

all使用的是计数器+结果数组实现的，假设我们有三个异步任务：

```ts
const p1 = Promise.resolve("A");
const p2 = Promise.resolve("B");
const p3 = Promise.resolve("C");

const result = Promise.all([p1, p2, p3]);
```

最终结果：

```
["A", "B", "C"]
```

这里有一个非常重要的问题：**异步任务完成的顺序不一定等于输入顺序。**

虽然完成顺序是：

```
B → C → A
```

但是最终输出依然是：

```
["A", "B", "C"]
```

为什么？

因为 `Promise.all()` 保存的是每个任务在输入数组中的索引，而不是按照完成顺序 `push` 结果。

```ts
function myAll(promises) {
    return new Promise((resolve, reject) => {
        const results = [];

        let completedCount = 0;

        promises = Array.from(promises);

        if (promises.length === 0) {
            resolve([]);
            return;
        }

        promises.forEach((promise, index) => {
            Promise.resolve(promise).then(
                value => {
                    // 按照原始索引保存结果
                    results[index] = value;

                    completedCount++;

                    // 所有任务成功后统一 resolve
                    if (completedCount === promises.length) {
                        resolve(results);
                    }
                },
                reason => {
                    // 任何一个失败，整体立即 reject
                    reject(reason);
                }
            );
        });
    });
}
```

牢记这里的计数器的使用方法。`Promise.all()` 不仅接受原生 Promise，还接受普通值和 Thenable：

```ts
Promise.all([
    100,
    Promise.resolve(200),
    {
        then(resolve) {
            resolve(300);
        }
    }
]);
```
race是竞赛，谁先完成就用谁的结果：

```ts
const p1 = new Promise(resolve => {
    setTimeout(() => resolve("A"), 3000);
});

const p2 = new Promise(resolve => {
    setTimeout(() => resolve("B"), 1000);
});

const p3 = new Promise(resolve => {
    setTimeout(() => resolve("C"), 2000);
});

Promise.race([p1, p2, p3]).then(console.log);
```

这里不需要计数器，也不需要结果数组。

它只需要把每个 Promise 的结果都接到同一个外部 Promise 上：

```ts
function myRace(promises) {
    return new Promise((resolve, reject) => {
        for (const promise of promises) {
            Promise.resolve(promise).then(
                resolve,
                reject
            );
        }
    });
}
```

你可以看到：

```ts
Promise.resolve(promise).then(resolve, reject);
```

每个任务都在竞争调用同一对 `resolve` 和 `reject`。但 Promise 有一个非常重要的性质：**状态一旦敲定，就不能再改变。**

例如：

```ts
const p = new Promise(resolve => {
    resolve("first");
    resolve("second");
    resolve("third");
});

p.then(console.log);
```

最终只会输出：

```
first
```

所以 `race` 不需要自己维护一个 `hasWinner` 标志。外层 Promise 自身的状态机制就能保证只有第一个有效的敲定结果生效。

race主要牢记的是Promise的不变性，这个是重要的特性。

注意一个边界情况：

```ts
Promise.race([]).then(console.log);
```

这个 Promise 会永远处于 Pending，因为没有任何竞争者能够敲定它。

any只会关心第一个成功的结果，感觉和race有些像，假设：

```ts
const p1 = Promise.reject("A failed");

const p2 = new Promise(resolve => {
    setTimeout(() => resolve("B success"), 2000);
});

const p3 = Promise.reject("C failed");

Promise.any([p1, p2, p3]).then(console.log);
```

最终结果：

```
B success
```

虽然 `p1` 和 `p3` 更早失败，但是 `any` 不关心单个任务的失败，只关心有没有任务成功。

如果所有任务都失败：

```ts
Promise.any([
    Promise.reject("A"),
    Promise.reject("B"),
    Promise.reject("C")
]).catch(error => {
    console.log(error instanceof AggregateError); // true
    console.log(error.errors); // ["A", "B", "C"]
});
```

最终得到 `AggregateError`，其中的 `errors` 按照输入顺序记录拒绝原因。

实现方法：

```ts
function myAny(promises) {
    return new Promise((resolve, reject) => {
        const errors = [];

        let rejectedCount = 0;

        promises = Array.from(promises);

        if (promises.length === 0) {
            reject(new AggregateError([], "All promises were rejected"));
            return;
        }

        promises.forEach((promise, index) => {
            Promise.resolve(promise).then(
                // 第一个成功的任务直接决定结果
                resolve,

                reason => {
                    errors[index] = reason;
                    rejectedCount++;

                    // 所有任务都失败才整体失败
                    if (rejectedCount === promises.length) {
                        reject(
                            new AggregateError(
                                errors,
                                "All promises were rejected"
                            )
                        );
                    }
                }
            );
        });
    });
}
```

这里需要使用计数器模式，和all的结构很像，all是成功数量达到总数成功，这里是失败数量达到总数就是失败。

 **Promise.allSettled()：不关心成败，只等待全部完成**

假设我们有三个请求：

```ts
const tasks = [
    Promise.resolve("User"),
    Promise.reject("Config Error"),
    Promise.resolve("Permission")
];

Promise.allSettled(tasks).then(console.log);
```

结果：

```json
[
    { status: "fulfilled", value: "User" },
    { status: "rejected", reason: "Config Error" },
    { status: "fulfilled", value: "Permission" }
]
```

这里的设计就很直观了：

- 每个任务成功，都记录 `{ status: "fulfilled", value }`。
    
- 每个任务失败，都记录 `{ status: "rejected", reason }`。
    
- 无论成功还是失败，都增加完成计数。
    
- 等全部完成后，再统一 resolve。
    

它实际上可以看作一个特殊的 `Promise.all()`：**先把每个任务的成功和失败都转换成普通的结果对象，再等待所有结果。**

简化实现：

```ts
function myAllSettled(promises) {
    return new Promise(resolve => {
        const results = [];

        let completedCount = 0;

        promises = Array.from(promises);

        if (promises.length === 0) {
            resolve([]);
            return;
        }

        promises.forEach((promise, index) => {
            Promise.resolve(promise).then(
                value => {
                    results[index] = {
                        status: "fulfilled",
                        value
                    };

                    completedCount++;

                    if (completedCount === promises.length) {
                        resolve(results);
                    }
                },

                reason => {
                    results[index] = {
                        status: "rejected",
                        reason
                    };

                    completedCount++;

                    if (completedCount === promises.length) {
                        resolve(results);
                    }
                }
            );
        });
    });
}
```

