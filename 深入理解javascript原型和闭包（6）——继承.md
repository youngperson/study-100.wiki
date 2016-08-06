**javascript中的继承是通过原型链来体现的。**

    function Foo(){}
    var f1 = new Foo();
    f1.a = 99
    Foo.prototype.a = 100
    Foo.prototype.b = 200
    console.log(f1.a)
    console.log(f1.b)

因为对象的隐式原型__proto__和函数的原型prototype 是对应的。

访问一个对象的属性时，先在基本属性中查找，如果没有，再沿着__proto__这条链向上找，这就是原型链。

那么我们在实际应用中如何区分一个属性到底是基本的还是从原型中找到的呢？大家可能都知道答案了——hasOwnProperty，特别是在for…in…循环中

	function Foo(){}
	var f1 = new Foo();
	f1.a = 10
	Foo.prototype.a = 100
	Foo.prototype.b = 200
	var item
	for (item in f1){
		if(f1.hasOwnProperty(item)){
			console.log(item)
  		}
	}
