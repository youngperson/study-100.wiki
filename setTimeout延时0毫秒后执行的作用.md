使用setTimeout延时0毫秒后执行一些功能函数。这一点令人疑惑，延时0毫秒再执行，不是应该和直接执行代码是同样的效果吗？为什么我们还要使用setTimeout，并设置0毫秒的延时呢？这难道不是多此一举吗？

JavaScript的执行是单线程的，而且是按照顺序一条条执行的，除非遇到异步操作，比如Ajax。但是，有种情况比较特殊，就是被setTimeout包裹的代码，它们的执行实际上是异步的。

	alert('第一次弹出');
	setTimeout(function(){
	  alert('第三次弹出');
	}, 0);
	alert('第二次弹出');

setTimeout包裹的代码，总是最后执行的，通俗地理解，就是setTimeout实现了异步的操作。


------------

	<input type="text" name="domain" value="">
	<button id="btn">填写域名</button>

我希望触发#btn按钮的mousedown事件的时候，给input[name=domain]填入fellowplus.com，同时要获取焦点，并且选中，那么，我可能会这样实现(为了方便演示，假设已经引入jquery)

	// 代码段1
	$('#btn').on('mousedown', function(e){
	  $('input[name=domain]').val('fellowplus.com').focus().select();
	})


	// 代码段2
	$('#btn').on('mousedown', function(e){
	  setTimeout(function(){
		$('input[name=domain]').val('fellowplus.com').focus().select();
	  }, 0);
	})
	
在mousedown鼠标按下的时候，代码的执行顺序如下

1. 给input[name=domain ]赋值
2. input[name=domain ]获得焦点
3. input[name=domain ]内容被选中
4. '#btn'按钮获得焦点

最关键的一步：#btn按钮获得焦点(mousedown事件之后，其实会立刻触发focus事件)。
也就是说，第4步的获取焦点，使得前面2，3两步的执行都无效了。

**setTimeout包裹的代码会延迟执行，可以看成是异步操作**。这就是使用setTimeout解决这一问题的原因了，其实就是利用它的特性来**重新安排代码的执行顺序**。

setTimeout()只是将事件插入了"任务队列"，必须等到当前代码（执行栈）执行完，主线程才会去执行它指定的回调函数。要是当前代码耗时很长，有可能要等很久，所以并没有办法保证，回调函数一定会在setTimeout()指定的时间执行。