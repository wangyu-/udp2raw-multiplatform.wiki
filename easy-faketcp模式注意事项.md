跨平台版udp2raw增加了新的raw-mode easy-faketcp，easy-faketcp是免iptables/防火墙规则版的faketcp,可以与linux服务端的faketcp连接。

### easy-faketcp模式和防火墙规则

easy-faketcp模式不需要防火墙规则，同时也不兼容faketcp所需的防火墙规则。如果你用`-g`参数添加了faketcp所需的防火墙规则，那么你需要删掉添加的防火墙规则才能重新使用easy-faketcp模式。

###### 防火墙规则的持续有效性
在windows平台上，防火墙规则一旦添加，只要不删除就一直有效，重启后仍然有效。

在linux/mac/bsd平台上，(用`-g`生成的命令直接添加的)防火墙规则，重启前一直有效，重启后失效。如果想要重启后不失效，可以通过开机自启脚本或者修改系统配置文件来实现，需要自己用google了解。

### easy-faketcp模式的性能和稳定性

easy-faketcp的带宽利用率比faketcp模式低一点点, 差距不大。

稳定性(兼容性)可能不如faketcp好。 如果你的easy-faketcp不能稳定使用，建议尝试faketcp模式。

### easy-faketcp的拼写
`easyfaketcp` `easy_faketcp` `easy-faketcp`都可以