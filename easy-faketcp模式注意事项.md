跨平台版udp2raw增加了新的raw-mode easy-faketcp，easy-faketcp是免iptables/防火墙规则版的faketcp,可以与linux服务端的faketcp连接。

#### easy-faketcp模式和防火墙规则

easy-faketcp模式不需要防火墙规则，同时也不兼容faketcp所需的防火墙规则。如果你用`-g`参数添加了faketcp所需的防火墙规则，那么你需要删掉添加的防火墙规则才能重新使用easy-faketcp模式。

#### easy-faketcp模式的性能和稳定性

easy-faketcp的带宽利用率比faketcp模式低一点点, 差距不大。

稳定性(兼容性)可能不如faketcp好。 如果你的easy-faketcp不能稳定使用，建议尝试faketcp模式。

#### easy-faketcp的拼写
`easyfaketcp` `easy_faketcp` `easy-faketcp`都可以