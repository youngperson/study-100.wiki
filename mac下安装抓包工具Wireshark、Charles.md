Wireshark已经用Qt重写，如果你有Homebrew，那么只需要

	sudo brew install wireshark --with-qt
	
然后跟着指令来，直到装好。

使用方法
GUI界面的Wireshark：

	wireshark
	
如果需要命令行版本：
	
	tshark 

如果运行错误，加上sudo试试。
说明：以上安装完，只能抓取http的数据，抓取https的需要设置。（客户端起来后，直接找设置的地方，如果在捕获数据的时候就没有了设置的地方）