对于值类型，你可以通过typeof判断，string/number/boolean都很清楚，但是typeof在判断到引用类型的时候，返回值只有object/function，你不知道它到底是一个object对象，还是数组，还是new Number等等。
这个时候就需要用到instanceof。

    function Foo(){}
    var f1 = new Foo();
    console.log(typeof Foo)
    console.log(typeof f1)
    console.log(f1 instanceof Foo)
    console.log(f1 instanceof Object)

Instanceof运算符的第一个变量是一个对象，暂时称为A；第二个变量一般是一个函数，暂时称为B。

Instanceof的判断队则是：沿着对象A的__proto__这条线来找，同时沿着函数B的prototype这条线来找，如果两条线能找到同一个引用，即同一个对象，那么就返回true。如果找到终点还未重合，则返回false。

**instanceof表示的就是一种继承关系，或者原型链的结构**