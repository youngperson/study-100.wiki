**安装**

	GitHub https://github.com/longxinH/xhprof
	参考  http://www.bo56.com/%E9%9D%9E%E4%BE%B5%E5%85%A5%E5%BC%8F%E7%9B%91%E6%8E%A7php%E5%BA%94%E7%94%A8%E6%80%A7%E8%83%BD/
	
	https://www.jianshu.com/p/8ea17a593f20
	
	
	# cd /usr/local/src
	# git clone https://github.com/longxinH/xhprof.git
	# cd xhprof/extension/
	# phpize
	# ./configure
	# make && make install

**修改配置文件**

	# vi /etc/php.ini
	extension=/usr/lib64/php/modules/xhprof.so
	#这个目录是分析性能输出目录
	xhprof.output_dir=/var/log/xhprof

**使用**

	# mkdir -p /var/log/xhprof
	# chmod -R 777 /var/log/xhprof
	重启PHP-fpm
	# php -m | grep xhprof
	# kill -USR2 `cat /var/run/php-fpm/php-fpm.pid`


------------

**xhprof日志的解析**

	git clone https://github.com/longxinH/xhprof.git
	把xhprof相关的程序代码指定到目录
	# mkdir -p /www/sites/xhprof
	# cp -r ./xhprof_master/xhprof_html /www/sites/xhprof
	# cp -r ./xhprof_master/xhprof_lib /www/sites/xhprof
	
	配置个Nginx服务让web能访问到，root指定到/www/sites/xhprof
	xhprof会将收集到的性能数据按文件（一次数据收集存放一个文件）存放在xhprof.output_dir指定的目录（注意添加写权限）下，并通过xhprof/xhprof_html目录下的PHP脚本程序提供网页形式的展示，所以还需配置web服务提供对该脚本程序的访问
	
	浏览器中访问  http://xxxx/xhprof_html/

**非侵入式注入到项目中**

	部署性能数据采集程序,根据自身要求是修改下面代码。
	vim /www/sites/xhprof/collect.php
	<?php
	//自定义的索引数据的目录
	define("XH_LOG_PATH", "/var/log/xhprof");
	$xh_force_disable = false; //设置性能分析是否启用，设置为true表示关闭。
	$max_time = 100; //millisecond

	$xh_enable = false;
	$start_time = microtime(true);

	//这里可以设置需要进行性能分析的url和设置的超时时间。如果指定的url，响应时间超过了设置的超时时间，性能分析数据就会被记录下来。超时时间的单位为毫秒。
	$xh_conf["urls"] = array(
		//url => max_time
		"/i/content/getdetail.json" => 100,
	);

	function xh_save_data(){
		global $start_time, $xh_force_disable, $xh_enable, $max_time;
		$end_time = microtime(true);
		$cost_time = $end_time - $start_time;
		$cost_time *= 1000; 
		if( $cost_time > $max_time && !$xh_force_disable && $xh_enable ){
			include_once "/www/sites/xhprof/xhprof_lib/utils/xhprof_lib.php";
			include_once "/www/sites/xhprof/xhprof_lib/utils/xhprof_runs.php";
			$xhprof_data = xhprof_disable();
			$objXhprofRun = new XHProfRuns_Default();
			$run_id = $objXhprofRun->save_run($xhprof_data, "xhprof");
			$log_data = "cost_time||$cost_time||run_id||$run_id||request_uri||".$_SERVER["REQUEST_URI"]."\n";
			//高并发下 可能会出现错乱情况。建议把 const_time run_id request_uri 写入到数据库
			file_put_contents(XH_LOG_PATH, $log_data, FILE_APPEND);
		}
	}
	$xh_request_uri = isset($_SERVER["REQUEST_URI"]) ? $_SERVER["REQUEST_URI"] : "";
	$arr_xh_cur_url = explode("?", $xh_request_uri);
	$xh_cur_url = $arr_xh_cur_url[0];
	xhprof_enable(XHPROF_FLAGS_CPU + XHPROF_FLAGS_MEMORY);
	register_shutdown_function("xh_save_data"); 
		
	//if( !$xh_force_disable && isset($xh_conf["urls"][$xh_cur_url]) ){
	//	$xh_enable = true;
	//	$max_time = $xh_conf["urls"][$xh_cur_url];
	//	xhprof_enable(XHPROF_FLAGS_CPU + XHPROF_FLAGS_MEMORY);
	//	register_shutdown_function("xh_save_data"); 
	//}else{
	//	$xh_enable = false;
	//}
	?>


------------

	实现针对项目非侵入的方式
	# vi /etc/nginx/conf.d/xxx.conf
	 fastcgi_param PHP_VALUE "auto_prepend_file=/www/sites/xhprof/collect.php";
	# nginx -s reload


------------

**分析数据**

	数据是反序列化后的字符串


