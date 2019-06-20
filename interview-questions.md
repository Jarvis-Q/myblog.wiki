这里列举一些我能够回答，或者回答的自认还行，或者能找到相关解答比较贴切的答案。


### 1. 获取一个数字数组中的最大值
```javascript
/**
 * 说明：获取一个数字数组中的最大值
 * 输入: [1, 5, 3, 9, 2, 7]
 * 输出: 9
 */

function getMaxFromArray (arr) {
    return Math.max.apply(null, arr);
}
// 这里利用的`max`接受多个参数进行大小比较。
// apply 改变this的绑定，接受一个类数组参数
// 所以理论上也支持call.只是需要逐个获取数组成员，用ES6代码可以简洁些

return Math.max.call(null, ...arr)
```

### 2. 驼峰命名字符串转匈牙利命名
```javascript
/**
 * 匈牙利命名字符串转换成下划线命名
 * 将驼峰命名的字符串(例如：personFirstName)转成匈牙利命名字符串(例如：person_first_name)
 * 示例：
 *  const str2 = 'personFirstName';
 *  parseStrToHungarianNotation(str2); // 返回 'person_first_name'
 */
function parseStrToHungarianNotation (str) {
    return str.replace(/([A-Z])/g, "_$1").toLowerCase();
}
```

### 3. 函数add(a,b)可以返回a与b之和，请修改add函数，使得add(a)(b)得到相同的结果

```js
function add () {
    // todo
}
```
这里需要的思路是函数柯里化。函数的可以自行查询[维基百科](https://zh.wikipedia.org/zh/%E6%9F%AF%E9%87%8C%E5%8C%96)

> 柯里化：就是把接受多个参数的函数转变为一个接受单一参数的函数，并且返回接受余下的参数而且返回结果的新函数。

举个栗子
```javascript
function add (a, b) {
    return a + b;
}
// 执行add函数，一次传入两个参数即可
add(1, 2) //3
// 假设有一个curry函数可以做到柯里化
var addCurry = curry(add);
addCurry(1)(2) // 预期输出为3
```

在用柯里化之前还是了解下为什么我们要用到柯里化。我们还是举个栗子

```javascript
function ajax(method, url, data) {
    var xhr = new XMLHttpRequest();
    xhr.open(method, url, true);
    xhr.send(data);
}

// 函数重用，加入我们在业务系统中调用了多次
ajax('GET', 'api.business.com/getUser', 'id=1000');
ajax('GET', 'api.business.com/getAuthorize', 'id=1000');
ajax('POST', 'api.business.com/createUser', '{name:"张三", pwd: "test23@#"}');
ajax('POST', 'api.business.com/updateProfile', '{id: 1000,name:"张三"}');

// 这时我们柯里化
var ajaxCurry = curry(ajax);
var post = ajaxCurry('POST');
post('api.business.com/createUser', '{name:"张三", pwd: "test23@#"}')

var postCreate = post('api.business.com/createUser');
postCreate('{name:"张三", pwd: "test23@#"}');

```
当然我们可以试着用其他方式来实现`post`和`postCreate`，这里用柯里化的目的可以提高函数的适用性，当然缺点就是其代码复用性或者通用性看似下降了。关于什么时候应该用柯里化，函数式编程，我觉得是一个很大的问题，或许我们可以开一个单章来聊一聊。

回归正题，本体的解题思路即柯里化。接下来我们就要看如何实现这个柯里化函数`add`了

```javascript
function add (x) {
    return function (y) {
        return x + y;
    }
}
```
但是，如果我们希望实现一个通用的函数，则需要对其进行改造，以适应add(x)(y)(z)(...),如果依然按照这种写法，将变成一个类似回调地狱的问题。

要实现一个通用函数，我们需要了解一个核心思想 **比较多次接受的参数总数与函数定义时的入参数量，当接受参数的数量大于或等于被 Currying 函数的传入参数数量时，就返回计算结果，否则返回一个继续接受参数的函数。**

```javascript
function currying(fn , ...args) {
    let _args = args || [];
    let length = fn.length;

    return (...rest) => {
        let _allArgs = _args.slice(0);
        // 一个深拷贝
        _allArgs = _allArgs.concat([].slice.call(rest));
        if (_allArgs.length < length) {
            // 参数数量不满足函数要求，则返回的是柯里化的函数
            return currying.call(this, fn, ..._allArgs);
        } else {
            // 如果参数函数大于或等于原始函数的数量，就直接调用add函数
            return fn.apply(this, _allArgs);
        }
    }
}
// 这里必须明确定义形参个数
function add (a, b) {
    const args = [].slice.apply(arguments);
    args.reduce((prev, next) => prev + next, 0);
}
var increment = currying(add);
increment(1)(2) === 3 // true

```
>NOTE: 关于柯里化，系列文章中有单独讲到[柯里化的应用](https://www.zuimo.me/)

### 4. 使用css实现一个持续的动画效果
```css
div {
    animation: animdemo .5s linear 0 infinite alternate;
}
@keyframes animdemo {
    from {
        top: 0;
        left: 0;
    }
    to {
        top: 100px;
        left: 100px;
    }
}
```
用`css3`实现即可.

### 5. 请阐述一些JS中的基本类型。
原始类型包括：
- number
- string
- boolean
- null
- undefined
- symbol

symbol是在ES6以后新增的原始数据类型，除了以上6中原始类型，其他的类型都是引用类型，一切皆继承于Object.

而原始数据类型的都存放在栈内存中，引用类型都存放在对内存中？

这是因为栈会自动分配内存，并自动释放，且最重要的是分配**占据固定大小的空间**，而这个恰恰和是否用来存放基础数据类型，而其带来的优点就是

* 读取速度快，比CPU寄存器稍逊一筹
* 数据可以共享访问

而堆的特点适用于引用对象，是其对象不会随方法结束而销毁，但因为不用在调用时每次都重新分配内存空间，而提高了其复用性。

对`symbol`如果有比较陌生的同学，建议先去看看阮老师写的[ES6标准入门-Symbol章节](http://es6.ruanyifeng.com/#docs/symbol)，截止到本章时间前，这本开源书籍应该发布到第三版了。建议看最新版本的，ES2015、ES2016、ES2017都是ES6短时间内的大量更新，所以很多存在调整，可能早期的书籍所描述的存在一些过时问题。

### 6. 阐述写for.of与for.in的区别。
其实这个问题，可能是上题中的延伸点之一。二者从表面看都是遍历对象(对象集合)的属性。但我们看一些细节

1. for.in遍历数组(对象集合)时，会遍历所有可枚举属性，包括原型，所以，我们建议用其来遍历对象属性会更适合一些.
2. for.in在遍历数组时，键名实际是数组的索引下标，而for.of是元素值
3. for.of的出现(ES6)其实目标很明确,其中symbol.iterator的设计用来供for.of消费

```javascript
var a = ['a', 'b', 'c'];
a.name = 'test';
for (var v in a) {
    console.log(v);
}
// 输出
// 0
// 1
// 2
// name
for (var j of a) {
    console.log('forof: %o', j);
}
// forof: "a"
// forof: "b"
// forof: "c"
```
### 7. React系列
1. **介绍下JSX是什么**

   JSX是XML的Javascript语法扩展，通过编写xml的方式来组织Js的标签，在React中被用来描述用户界面，她实在Javascript内部实现的。

   它本质上依然是js，可能是一个JS对象，对象成员中各属性的构成了对一个用户界面的描述，在React中，可以通过ReactDOM把这种React元素对象构建成真实的DOM数据内容来呈现。

2. **state和props有什么区别**

    - 组件间数据传递是通过props是来实现的，state是组件内的状态管理
    - props是只读的。用于react的单向数据的流动

3. **什么时候应该选择用class实现一个组件，什么时候应该用一个函数实现一个组件。或者说什么使用应该用StateLess无状态组件(纯函数)**

    - 当组件只用来做纯展示时，无I/O操作、视图切换等复杂交互时，我们建议通过写纯函数的方式来实现一个StateLess组件。即无自身状态(state)，完全通过props来展现，即满足纯函数(相同输入、必然同样的输出)的条件。它不用关心组件的生命周期函数和渲染的钩子，不用继承Component更简洁，也更高效。并且不会有实例化的过程，就不用分配更多的内存，从而性能也有一定的提升

4. **描述一下React组件的各个生命周期。**
v16的还没怎么研究，我们基于v.15来说

- componentWillMount 组件即将被挂载，DOM还未渲染完成
- componentWillUpdate 组件即将更新，props已更新
- componentDidMount 组件完成挂载，DOM已渲染完成
- componentWillReceiveProps: 接受新的prop时，调用该方法。可以更新state
- shouldComponentUpdate: 参考以下
- componentWillUpdate: 不要再此方法里面更新prop时和state
- componentDidUpdate:
- componentWillUnmount: 组件卸载

**当组件在客户端被实例化，以下方法依次被调用**

    1、getDefaultProps 只会调用一次
    2、getInitialState 有且只有一次，用来初始化每个实例的state，可访问Props
    3、componentWillMount
    4、render
    5、componentDidMount

    componentWillMount: 该方法在首次渲染之前调用，也是再 render 方法调用之前修改 state 的最后一次机会。

    componentDidMount*: 该方法不会在服务端被渲染的过程中调用。该方法被调用时，已经渲染出真实的 DOM，可以再该方法中通过 this.getDOMNode() 访问到真实的 DOM(推荐使用 ReactDOM.findDOMNode())。

**当组件已经渲染好并且用户可与之交互。即存在期，应用状态的改变将导致以下方法被依次调用**

    1、componentWillReceiveProps
    2、shouldComponentUpdate
    3、componentWillUpdate
    4、render
    5、componentDidUpdate

    shouldComponentUpdate: 如果你确定组件的 props 或者 state 的改变不需要重新渲染，可以通过在这个方法里通过返回 false 来阻止组件的重新渲染，返回 `false 则不会执行 render 以及后面的 componentWillUpdate，componentDidUpdate 方法。

    componentWillUpdate: 这个方法和 componentWillMount 类似，在组件接收到了新的 props 或者 state 即将进行重新渲染前，componentWillUpdate(object nextProps, object nextState) 会被调用，注意不要在此方面里再去更新 props 或者 state。

    componentDidUpdate: 这个方法和 componentDidMount 类似，在组件重新被渲染之后，componentDidUpdate(object prevProps, object prevState) 会被调用。可以在这里访问并修改 DOM。


5. **当组件的setState函数被调用之后，会发生什么？**

当调用 setState 时，React会做的第一件事情是将传递给 setState 的对象合并到组件的当前状态。这将启动一个称为调和（reconciliation）的过程。调和（reconciliation）的最终目标是以最有效的方式，根据这个新的状态来更新UI。 为此，React将构建一个新的 React 元素树（您可以将其视为 UI 的对象表示）。状态的更新是依赖于batchUpdate的设计，在批量更新中，传入的对象会被存放在一个临时的队列中。

当DOM事件触发后，ReactEventListener.dispatchEvent, dispatchEvent会调用batchedUpdates, 这个方法会执行一个事务，而要被执行的任务被定义在一个handleTopLevelImpl中，这里会对事件触发的节点调用trigger绑定的事件回调函数(onClick), `setState`传入的值只会存在一个临时的更新队列中，只有当一个事务完成后，才通过flushBatchUpdates来将所有临时的state进行合并计算，以得到最新的props和state.

具体的分析可以参考[这边文章](https://github.com/MrErHu/blog/issues/20)

6. 为什么我们利用循环产生的组件中要用上key这个特殊的prop？

因为React中，渲染时是通过虚拟DOM的比较来确定最终的render, 确定一个节点通过唯一且稳定的键值有利于diff时可以快速比较，节点比较时，如果存在key，就可以通过这个key快速比较同层节点的差异，从而达到快速渲染的目的

7. 什么是HoC（Higher-Order Component）？适用于什么场景？
- 如果一个函数 接受一个或多个组件作为参数并且返回一个组件 就可称之为 高阶组件。
- 它是装饰器模式在React中的实现。
- 高阶组件的主要作用是代码复用，那里需要一些代码复用而又涉及组件的代码时，当选择继承的方式更轻量灵活，那么就选用高阶组件。
- 与核心业务无关但又在多个模块需要使用，考虑下高阶组件


8. 什么是Fiber？是为了解决什么问题？
Fiber是Facebook提出的一种异步渲染的概念，主要解决大量计算和比对Virtual DOM时消耗的时间过长导致对浏览器线程的阻塞用户交互响应被占用的情况，通过这种架构，可以更加暂停节点比较的任务，或者我们可以理解为分片，浏览器主线程不会被占用，把分片后的独立小任务进行异步化，从而可以快速的执行一个优先级高的紧急任务，而这个时间跨度会非常小，即在浏览器的刷新频率之内就可以完成。

### 测试