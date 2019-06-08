这里列举一些我能够回答，或者回答的自认还行，或者能找到相关解答比较贴切的答案。


1. **获取一个数字数组中的最大值**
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

2. **驼峰命名字符串转匈牙利命名**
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

3. **函数add(a,b)可以返回a与b之和，请修改add函数，使得add(a)(b)得到相同的结果**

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

4. **使用css实现一个持续的动画效果**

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
用css3实现即可

5. 请阐述写for.of与for.in的区别。