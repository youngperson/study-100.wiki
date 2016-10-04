	涉及到中文的时候在代码第一行加上utf-8编码
	'''xxxxx'''，'''可以做多行注释或者是格式化输出
	导入模块： import 模块名 as 别名、from 模块名1 import 模块名2（import sys、from sys import argv）
	 


------------

	# -*- coding:utf-8 -*-
	#登录的示例代码
	for i in range(0,3):
		userName = raw_input("please input userName:")
		passWord = raw_input("please input passWord:")
		if(userName=='root' and passWord=="123456"):
			print "恭喜你,登录成功!"
			break;
		else:
			print "你还有%d次机会" % (2-i)
