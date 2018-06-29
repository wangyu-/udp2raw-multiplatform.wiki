## 安装pcap
#### Windows用户
下载并安装winpcap, 地址：https://www.winpcap.org/install/default.htm 。

也可使用npcap，据说性能更好一些，但是安装时一定要把"开启winpcap的兼容模式"打勾。地址：https://nmap.org/npcap/

#### MAC用户
```
brew install libpcap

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

## 安装libnet (可选)

如果你是Mac、linux或bsd用户，可以额外安装libnet。这样就可以使用支持libnet的版本了。

#### MAC用户
```
brew install libnet
```
#### freeBSD用户
```
pkg install libnet
```

#### Linux用户 (debian)
```
apt install libnet1
```

#### 注

关于nolibnet版和普通版的区别，可以看 [这里](https://github.com/wangyu-/udp2raw-multiplatform/wiki/nolibnet版和普通版的区别)。