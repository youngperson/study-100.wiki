	涉及到中文的时候在代码第一行加上utf-8编码
	'''xxxxx'''，'''可以做多行注释或者是格式化输出
	导入模块： import 模块名 as 别名、from 模块名1 import 模块名2（import sys、from sys import argv）
	列表就是php中的数组，元组是常量数组(不可修改)，字典是php中的关联数组
	 


------------

	# -*- coding:utf-8 -*-
	#和用户交互示例代码
	for i in range(0,3):
		userName = raw_input("please input userName:")
		passWord = raw_input("please input passWord:")
		if(userName=='root' and passWord=="123456"):
			print "恭喜你,登录成功!"
			break;
		else:
			print "你还有%d次机会" % (2-i)

------------

	# -*- coding:utf-8 -*-
	#从列表(数组)中找某个值(4)的位置
	list = [1,3,4,8,4,53,90,4,22,33,4,87,4,909]
	pos = 0
	searchVal = 4
	for i in range(list.count(searchVal)):
		if pos==0:
			pos = list.index(searchVal)
		else:
			pos = list.index(searchVal,pos+1)
		print "第%d次找到的值%d在列表的第%d个位置" % (i+1,searchVal,pos+1)


------------

	# -*- coding:utf-8 -*-
	#类似send命令的文件替换脚本
	import sys,os

	if len(sys.argv) <=4:
		print "usage:./file_replace.py old_txt new_text filename"

	old_text,new_text = sys.argv[1],sys.argv[2]
	file_name = sys.argv[3]

	f = file(file_name,'rb')
	new_file = file('%s.bak' % file_name,'wb')
	for line in f.xreadlines():
		#print line.replace(old_text,new_text)
		new_file.write(line.replace(old_text,new_text))
	f.close()
	new_file.close()

	if '--bak' not in sys.argv:
		os.rename(file_name,'%s.bak2'%file_name)    #unchange
		os.rename('%s.bak'%file_name,file_name)      #change
	else:
		os.rename('%s.bak'%file_name,file_name)      #replace


------------
