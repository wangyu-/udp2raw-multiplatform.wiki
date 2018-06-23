# 防火墙问题

使用faketcp模式需要自行添加防火墙规则，如果你把windows的防火墙关掉了，那添加的防火墙规则也就没用了。 这样会有性能和稳定性问题，所以不能完全关闭防火墙。如果实在不懂，用easy-faketcp模式

添加防火墙规则需要用管理员权限运行cmd/powershell。

# 网卡检测失败的解决办法

udp2raw会自动检测到网卡，在大多数情况下是不用做特殊处理直接就可以用的。 但是万一自动检测失败了，也不要慌。按照下面步骤，手动指定网卡。

（出现失败主要是win10系统，如果在win10的setting里手动设置了ip地址，而不是在控制面板的network and sharing center里设置的，就会失败）

如果自动检测失败了，会出现如下提示：
![image](https://github.com/wangyu-/udp2raw-multiplatform/blob/portable/images/multiplatform/mp4.PNG)

这时候就需要自己手动指定网卡了。

为了方便查找网卡信息，推荐下载这个小软件：https://github.com/wangyu-/files/files/2120142/networkinterfacesview.zip

打开后如图，找到你上网所用的网卡的GUID：

![image](https://github.com/wangyu-/udp2raw-multiplatform/blob/portable/images/multiplatform/mp5.PNG)

(如果你不想下载这个软件，也可以从注册表里查找到这个GUID，只是比较麻烦)

再回到udp2raw的界面，找到跟GUID相匹配的设备名：

![image](https://github.com/wangyu-/udp2raw-multiplatform/blob/portable/images/multiplatform/mp4.5.PNG)

这里是：`\Device\NPF_{52BA41D8-F673-48D4-81A9-919FF99B0F20}`

在udp2raw命令末尾加上`--dev "\Device\NPF_{52BA41D8-F673-48D4-81A9-919FF99B0F20}"`后就可以正常工作了：
![image](https://github.com/wangyu-/udp2raw-multiplatform/blob/portable/images/multiplatform/mp6.PNG)

（不要忘记打引号）