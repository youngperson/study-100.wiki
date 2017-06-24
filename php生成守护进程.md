**什么是守护进程**

	守护进程是脱离终端并且在后台运行的进程(父进程是init了)。守护进程脱离了终端是为了避免进程在执行过程中的信息在任何终端上显示，进程也不会被终端所产生的终端信息打断。
	例如Apache、Nginx、MySQL都是守护进程

**PHP实现代码**

```php
<?php
function daemonize() {
    $pid = pcntl_fork();

    if ($pid == -1) {
        die("fork(1) failed!\n");
    } elseif ($pid != 0) {
        //让由用户启动的进程退出
        exit();
    }

    //建立一个有别于终端的新session以脱离终端
    posix_setsid();

    $pid = pcntl_fork();
    if ($pid == -1) {
        die("fork(2) failed!\n");
    } elseif ($pid != 0) {
        //父进程退出, 剩下子进程成为最终的独立进程
        exit();
    }
}
daemonize();

//执行操作的代码
//记录好日志,日志量大的话抽取记录
$logPath = "/tmp/xxxx.log";
mt_rand(0, 100) == 0 && file_put_contents($logPath, json_encode([
    'xxx' => 'zzz',
    'aaa' => 'vvv',
    ])."\n", 8);

```

- 写数据迁移的脚本会用到守护进程方式

