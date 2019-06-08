这其实是一个老生常谈的问题了，我们重提这个话题，其实需要把这个问题放到ES6中来看，同时把一些清楚说清楚。

**什么是变量提升**: 被认为是，Javascript中执行上下文(特别是创建和执行阶段)工作方式的一种认识。

>NOTE: “变量提升”意味着变量和函数的声明会在物理层面移动到代码的最前面，但这么说并不准确。实际上变量和函数声明在代码里的位置是不会动的，而是在编译阶段被放入内存中。

那么变量提升的作用就是，在变量初始化之前，只要在内存中，那么代码行便可调用该变量

### 常规的变量提升
```javascript
console.log(a);
var a = 1;

// 等价于
var a;
console.log(a);
a = 1;
```

另外js中的`function`也存在变量提升，其实是申明的代码先放入内存中了

```javascript
a();
function a() {
    console.log('hello world');
}
```

来看下以下代码输出什么
```javascript
console.log(x in window);
console.log(x);
var x = 1;

var y = 3;
(function() {
    console.log(y);
    var y = 4;
})()
```

理解了概念了以后，我们无妨先输出下等价代码
```javascript
var x;
var y;
console.log(x in window);
console.log(x);

y = 3;
(function() {
    var y;
    console.log(y);
    y = 4;
})()
```
在`x in window`之前因为已经声明了x，这时候x是undefined，而undefined 在window是true,关于这点要特别小心。
> If you set a property to undefined but do not delete it, the in operator returns true for that property.
> 如果你只是将一个属性的值赋值为undefined，而没有删除它，则 in 运算仍然会返回true。 

```
// true, undefined, undefined;
```

### Let, Const？
在观察ES6是否存在变量提升下，我们先看下Let的一些描述
- let声明的变量的作用域是块级的；
- let不能重复声明已存在的变量；
- let允许你声明一个作用域被限制在块级中的变量、语句或者表达式

反过来看如果let变量的绑定会收到变量提升的约束，那么它就无法满足作用域是块级的，因为一旦被提升，它的执行上下文就切换成全局的或者函数级的，一旦在块级之外存在同样的变量，就存在矛盾。
所以看下面一个例子

```javascript
let x = "global";
(function() {
    console.log(x); // Uncaught ReferenceError: x is not defined
    let x = 'block';
    console.log(x)
}());
```
按照ES5的标准和习惯思路，我们可能会认为第一次打印，将会打印出`global`。然而这里直接语法糖报错了。`Uncaught ReferenceError`,当我们去掉 `let x = 'block';`这一行时，代码就正常执行了。

其实所谓的变量提升，真正有关系的是JS引擎内部创建的执行上下文的过程执行顺序和代码书写顺序存在不同的原因。

### JavaScript执行上下文

>每次当控制器转到ECMAScript可执行代码的时候，就会进入到一个执行上下文。

那什么是可执行代码呢？

#### 全局代码
这种类型的代码是在“程序”级处理的：例如加载外部js文件或者本地`<script>`标签内的代码。全局代码不包括任何function内的代码。这个是默认的代码运行环境，一旦代码被载入，引擎最先进入的就是这个环境。

#### 函数代码
任何一个函数体内的代码，但是需要主要的是，具体的函数体内的代码是不包括内部函数的代码(闭包？)

#### eval代码
eval内部代码

我们首先来看下什么是执行环境栈
```javascript
function foo(i) {
  if (i < 0) return;
  console.log('begin:' + i);
  foo(i - 1);
  console.log('end:' + i);
}
foo(2);

// 输出:

// begin:2
// begin:1
// begin:0
// end:0
// end:1
// end:2
```
这里先不关心执行结果。我们都知道，浏览器中的JS解释器被实现为单线程，这也就意味着同一时间只能发生一件事情，其他的行为或事件将会被放在叫做执行栈里面排队。下面的图是单线程栈的抽象视图：
![](http://imgstore.zuimo.me/8653cf8cbf304a80d529c7a71b6e7b62.png)

当浏览器首次载入你的脚本，它将默认进入全局执行上下文。如果，你在你的全局代码中调用一个函数，你程序的时序将进入被调用的函数，并创建一个新的执行上下文，并将新创建的上下文压入执行栈的顶部。

如果你调用当前函数内部的其他函数，相同的事情会在此上演。代码的执行流程进入内部函数，创建一个新的执行上下文并把它压入执行栈的顶部。浏览器总会执行位于栈顶的执行上下文，一旦当前上下文函数执行结束，它将被从栈顶弹出，并将上下文控制权交给当前的栈。这样，堆栈中的上下文就会被依次执行并且弹出堆栈，直到回到全局的上下文.

这个过程细节

1. 创建阶段（当函数被调用，但未执行任何起内部代码之前）
    * 创建作用域链(Scope Chain)
    * 创建变量，函数和参数
    * 确定'this'的值
2. 执行阶段
    * 初始化变量的值和函数的引用，解释/执行代码。

如果把一个执行上下文抽象为一个对象，这个对象具有三个属性
1. Scope Chain 包含所有腹肌执行上下文的变量对象
2. Variable 包含内部变量，参数(arguments),以及函数声明引用
3. this this指针指向的上下文。

当调用foo时，解释器执行代码
1. 查找函数的代码，并调用
2. 在执行找到的代码之前，先创建上下文环境。
    * 初始化作用域链
    * 创建变量对象
        - 创建arguments对象，检查上下文，初始化参数名称和值并创建引用的复制
        - 扫描上下文的函数声明(非函数表达式)
            * 为发现的每一个函数声明，在变量对象上(Variable)创建一个属性，即一个函数引用。
            * **如果函数中名字已经存在，引用指针将被重写**。
        - 扫描上下文的变量声明
            * 为发现的每一个变量声明，在变量对象上创建一个属性，即变量本身，并初始化为undefined
            * **如果变量的名字已经在变量对象里存在，将不会进行任何操作并继续扫描**
        - 确定this的值
3. 激活/代码执行阶段
    * 在当前上下文运行/解释函数代码，并随着代码一行行指派变量的值

来看一段代码
```javascript
function foo (i) {
    var x = 'hello'
    var y = function(){}
    function z () {}
}

foo('world')
```
当我们调用`foo('world')`时，我们得到一个抽象对象
```javascript
{
    SCOPE_CHAIN: {...},
    VARIABLE_OBJECT: {
        arguments: {
            0: 'world',
            length: 1
        },
        i: 'world',
        z: function c的一个引用
        x: undefined,
        y: undefined
    },
    THIS: {...}
}
```

注意，上下文在创建阶段，是有`先后顺序优先级的`。这个是关键，当我们反过来看变量提升这个问题时，很多答案都自然揭晓了。
`arguments(形参) => function declare => variable declare`
对于上文中重点提到的两句话：变量名已经存在的情况下，函数声明和变量声明处理方式不一样，函数是覆盖式的操作，而变量不做任何处理，即永远无法访问到这个所谓的变量.看下面两断代码

**如果函数中名字已经存在，引用指针将被重写**
```javascript
function foo(x) {
    console.log(x);
    function x () {
        return 'world'
    }
}

foo('hello')
```

根据上面，我们可以了解到，调用foo('hello')时，找到foo函数，并执行，创建执行上下文，创建时，`函数x`被创建为`VARIABLE_OBJECT`的一个函数属性引用，且因为arguments优先级更高，所以先被创建，这时候再次出现x，会覆盖原有的引用,创建并赋值完成后（变量提升），逐行运行代码

**如果变量的名字已经在变量对象里存在，将不会进行任何操作并继续扫描**
```javascript
function foo() {
    console.log(x);
    var x = 'hello';
    function x () {
        return 'world'
    }
}
foo();
```
其实也是一个'变量提升'的过程，因为优先级的原因`function x`先被创建，等到`var x`创建变量属性对象的时候，x已经存在，适用上面的条件，将被忽略。so, 这里不是`undefined`;

但是要注意下面这种情况

```javascript
function foo1 (x) {
    var x = 10
    function x() {}
    console.log(x)
}
foo1(20) //'10'

function foo2 (x) {
    var x 
    function x () {}
    console.log(x)
}
foo2(20) //'function a(){}'
```

`函数的声明比变量优先级要高，并且定义过程不会被变量覆盖，除非是赋值`,其实这个赋值指的并不是初始化的值为'10'，而是执行代码阶段，被重写了，导致调用时期值已经改变。

### 参考
1. [术语解释](https://developer.mozilla.org/zh-CN/docs/Glossary/Hoisting)
2. [in 操作符](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/in)