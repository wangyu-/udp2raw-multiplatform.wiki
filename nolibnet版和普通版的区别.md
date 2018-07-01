跨平台版udp2raw release中的压缩包内可能会有2个udp2raw binary，如图：

![image](https://github.com/wangyu-/udp2raw-multiplatform/blob/portable/images/multiplatform/mp7.PNG)


### 区别
普通版(无后缀的版本)使用libnet或pcap发送数据,pcap接收数据。nolibnet版只支持用pcap发送数据，接收数据跟普通版本一样用pcap。

普通版默认使用libnet发送数据，如果要使用pcap发送数据，只需要加上参数`--pcap-send`，这样普通版就工作在和nolibnet版一样的模式了。

普通版因为有2种模式可选，兼容性(可能)更好。使用普通版需要同时安装libnet和pcap, 使用nolibnet版只需要安装pcap。如果你不愿意安装libnet可以用nolibnet版的。

windows目前只有nolibnet版。

### nolibnet版已知兼容性问题

当本机是openvz虚拟机且使用的是linux系统的时候，nolibnet版不能工作。
