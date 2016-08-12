this的取值，分四种情况，**在函数中this到底取何值，是在函数真正被调用执行的时候确定的，函数定义的时候确定不了**。因为this的取值是执行上下文环境的一部分，每次调用函数，都会产生一个新的执行上下文环境。

**情况1：构造函数**

所谓构造函数就是用来new对象的函数，构造函数的函数名第一个字母大写（规则约定）。

    function Foo2(){
        this.name = "phper1021";
        this.year = 1991;
    
        console.log(this)  
    }
    
    var f2 = new Foo2();
    
    console.log(f2.name)
    console.log(f2.year)

以上代码中，如果函数作为构造函数用，那么其中的this就代表它即将new出来的对象。

**情况2：函数作为对象的一个属性**

    var obj = {
       x: 10,
       fn: function() {
          console.log(this);
          console.log(this.x);
       }
    }
    
    obj.fn();

如果函数作为对象的一个属性时，并且作为对象的一个属性被调用时，函数中的this指向该对象。

    var obj = {
       x: 10,
       fn: function() {
          console.log(this);
          console.log(this.x);
       }
    }
    
    var fn1 = obj.fn;
    fn1();
	
如果fn函数被赋值到了另一个变量中，并没有作为obj的一个属性被调用，那么this的值就是window，this.x为undefined。

**情况3：函数用call或者apply调用**

    var obj = {
       x: 10,
    }
    
    var fn = function() {      
        console.log(this);
        console.log(this.x);
    }
    
    fn.call(obj);

当一个函数被call和apply调用时，this的值就取传入的对象的值。

**情况4：全局 & 调用普通函数**

	console.log(this===window)
	
在全局环境下，this永远是window，这个应该没有非议。


    var x = 10;
    
    var fn = function() {
       console.log(this)
       console.log(this.x) 
    }
    fn();
	
普通函数在调用时，其中的this也都是window。
