**安装**

    # wget http://nodejs.org/dist/v0.10.25/node-v0.10.25.tar.gz
    # yum install gcc openssl-devel gcc-c++ compat-gcc-34 compat-gcc-34-c++
    # tar -xf node-v0.10.25.tar.gz
    # cd node-v0.10.25
    # ./configure --prefix=/usr/local/node
    # make && make install
    # ln -s /usr/local/node/bin/* /usr/sbin/
	
安装完成之后，npm也被自动安装完成。

**测试**

	# node -v