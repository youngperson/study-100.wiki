1、业务日志，写入redis中收集到ES进行分析

```php
/**
 * 在需要的地方记录API的日志
 * @param $uid      用户的id
 * @param $msg      json串或者普通字符串
 * @param $cate     用来区分不同的日志
 */
function logstash($uid, $msg, $cate) {
    //日志设置个开关(如果日志系统出现问题及时关掉)


    if (is_array($msg)) {   //不小心写错数组强转字符串
        $msg = json_encode($msg);
    }

    $logArr = array(
        'time' => date('Y/m/d H:i:s', time()),
        'host' => php_uname('n'),
        'uid' => empty($uid) ? '00001' : (string)$uid,
        'uagent' => isset($_SERVER['HTTP_USER_AGENT']) ? $_SERVER['HTTP_USER_AGENT'] : '',
        'category' => (string)$cate,
        'url' => isset($_SERVER['REQUEST_URI']) ? $_SERVER['REQUEST_URI'] : '',
        'ip'  => isset($_SERVER['REMOTE_ADDR']) ? $_SERVER['REMOTE_ADDR'] : '',
        'msg' => strlen($msg) > 20000 ? substr($msg, 0, 20000) : (string)$msg,      //限制长度
    );

    $this->logstashRedis->rPush('api_logstash_log_list', json_encode($logArr, JSON_UNESCAPED_UNICODE));
}


```

2、配置logstash写入到ES中

	cd /etc/logstash/conf.d
	vi api_log.conf

	input {
		redis {
			type => "api_logstash"
			host => "192.168.44.13"
			port => 6379
			data_type => "list"
			key => "api_logstash_log_list"
			}
	}
	
	output {
		 elasticsearch {
			hosts => ["192.168.44.10:9200","192.168.44.11:9200", "192.168.44.12:9200"]
			index => "api_logstash_log_%{+YYYY.MM.dd}"
			}
	}

3、运行

	 # /opt/logstash/bin/logstash -f /etc/logstash/conf.d/api_log.conf &

4、测试

	用代码写一些数据，然后查看kibana