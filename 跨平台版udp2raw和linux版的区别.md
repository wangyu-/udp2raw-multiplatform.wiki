简单来说Linux版有一些Linux专属的功能，跨平台版支持的平台更多。跨平台版udp2raw简称udp2raw_mp (mp=multiplatform)

## 功能区别

udp2raw_mp依赖pcap,在有些平台依赖libnet,需要额外安装。linux版udp2raw不需要安装额外的软件。

udp2raw_mp增加了新的raw-mode `easy-faketcp`，`easy-faketcp`是免iptables/防火墙规则版的`faketcp`,可以与linux服务端的`faketcp`连接。 

udp2raw_mp仍然支持linux版的`faketcp`模式，但是没有自动添加iptables/防火墙的功能，不支持`-a` `--keep-rule` `--clear`选项。 防火墙规则需要自己用`-g`选项生成后手动添加。

udp2raw_mp不支持`--lower-level`和 `--force-sock-buf`等linux平台强相关的选项。

## 其他问题，以后会慢慢解决

udp2raw_mp在电脑休眠并恢复后，会退出。可以用[这篇文章](https://github.com/wangyu-/udp2raw-tunnel/wiki/进程保活)里的方法解决。

udp2raw_mp的更换网络后保持上层连接不掉线的功能目前有问题。 更换wifi热点、重新拨号后需要重启udp2raw才能继续工作。

udp2raw_mp目前不支持`--fifo`选项。

windows版的udp2raw_mp的随机数源目前是伪随机数。