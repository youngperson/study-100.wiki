**1、一切都是对象**
函数、数组、对象、null、new Number(10)都是对象。他们都是引用类型。
判断一个变量是不是对象非常简单。值类型的类型判断用typeof，引用类型的类型判断用instanceof。


    var fn = function () { };
    console.log(fn instanceof Object);  // true

javascript就比较随意了——数组是对象，函数是对象，对象还是对象。对象里面的一切都是属性，只有属性，没有方法。那么这样方法如何表示呢？——方法也是一种属性。因为它的属性表示为键值对的形式。**对象就是属性的集合。**

回头看看jQuery源码
jQuery或$，这个变量其实是一个函数(函数是对象)。可以用typeof验证。


    console.log(typeof ($));  // function

那么咱们常用的 $.trim() 也是个函数，经常用，就不用验了吧！
很明显，这就是在$或者jQuery函数上加了一个trim属性，属性值是函数，作用是截取前后空格。



    var $ = function (){}
    $.trim = function (){//实现trim的功能}
    $.其它 = function (){//}

一切（引用类型）都是对象，对象是属性的集合。最需要了解的就是对象的概念，和java/C#完全不一样。
