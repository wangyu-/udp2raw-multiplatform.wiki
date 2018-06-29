#### Windows用户
下载并安装winpcap, 地址：https://www.winpcap.org/install/default.htm 。

也可使用npcap，据说性能更好一些，但是安装时一定要把"开启winpcap的兼容模式"打勾。地址：https://nmap.org/npcap/

windows用户不需要安装libnet。

#### MAC用户
```
brew install libpcap
brew install libnet #可选
```
#### freeBSD用户
```
pkg install libpcap
pkg install libnet #可选
```

#### Linux用户 (debian)
```
apt install libpcap
apt install libnet1 #可选
```

#### 注
对于Mac、linux或bsd用户，如果你下载/自行编译的版本是nolibnet版的，只需要安装libpcap即可，不需要安装libnet。

关于nolibnet版和普通版的区别，可以看 [这里](https://github.com/wangyu-/udp2raw-multiplatform/wiki/nolibnet版和普通版的区别)。