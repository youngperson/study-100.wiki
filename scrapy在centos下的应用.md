**python 2.7.x on Centos with sqlite3 module**


根据文档中跑下示例
- [文档1](https://segmentfault.com/a/1190000000583419#articleHeader6 "文档1")
- [文档2](http://scrapy-chs.readthedocs.io/zh_CN/1.0/intro/tutorial.html "文档2")

遇到如标题的报错
[sqlite3模块找不到](https://stackoverflow.com/questions/11394013/problems-with-python-2-7-3-on-centos-with-sqlite3-module "sqlite3模块找不到")

	#解决方法
	scrapy crawl dmoz
	cp /usr/lib64/python2.6/lib-dynload/_sqlite3.so /usr/local/lib/python2.7/sqlite3/


**推荐另外2个php实现的采集工具**

- [QueryList](https://doc.querylist.cc/site/index/doc/9 "QueryList") 
- [curlmulti](https://github.com/ares333/php-curlmulti "curlmulti")
