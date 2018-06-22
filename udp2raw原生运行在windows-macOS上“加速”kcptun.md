只需要在[这篇](https://github.com/wangyu-/udp2raw-tunnel/blob/master/doc/kcptun_step_by_step.md)文章基础上做少量调整。

##### 区别1

需要[安装libnet和pcap](https://github.com/wangyu-/udp2raw-multiplatform/wiki/安装libnet和pcap)

##### 区别2

windows和mac上的udp2raw没有 `-a`选项。

原生运行在windows/macOs上，只需要把linux版的如下命令：

```
./udp2raw_amd64 -c -r45.66.77.88:8855 -l0.0.0.0:4000 --raw-mode faketcp -a -k"passwd"
```
换成：

```
Windows：
udp2raw_mp.exe -c -r45.66.77.88:8855 -l0.0.0.0:4000 --raw-mode easy-faketcp -k"passwd"

Mac：
./udp2raw_mp -c -r45.66.77.88:8855 -l0.0.0.0:4000 --raw-mode easy-faketcp -k"passwd"
```

当然你也可以用`-g`选项自己手动添加防火墙规则后使用原来的`faketcp`模式。