普通版(无后缀的版本)使用libnet或pcap发送数据,pcap接收数据。nolibnet版只支持用pcap发送数据，接收数据跟普通版本一样用pcap。

普通版默认使用libnet发送数据，如果要使用pcap发送数据，只需要加上参数`--pcap-send`，这样普通版就工作在和nolibnet版一样的模式了。

使用普通版需要同时安装libnet和pcap, 使用nolibnet版只需要安装pcap。  nolibnet版适合于libnet不好安装的环境。

普通版因为有2种模式可选，兼容性(可能)更好。

windows目前只有nolibnet版。

