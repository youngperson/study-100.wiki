**深入理解javascript原型和闭包（3）——prototype原型**

javascript默认的给函数一个属性prototype，每个函数都有一个默认的属性叫做prototype。这个**prototype的属性值是一个对象**（属性的集合，再次强调！）
   
    function fn1(){}
    console.log(fn1.prototype)

可以在自己自定义方法的prototype中新增自己的属性。

	function Fn() { }
		Fn.prototype.name = 'phper';
        Fn.prototype.getYear = function () {
            return 1991;
	};