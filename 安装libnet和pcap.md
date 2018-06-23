#### MAC用户
```
brew install libnet
brew install libpcap
```

#### Windows用户
下载并安装winpcap, 地址：https://www.winpcap.org/install/default.htm 。

也可使用npcap，据说性能更好一些，但是安装时一定要把"开启winpcap的兼容模式"打勾。地址：https://nmap.org/npcap/

windows用户不需要安装libnet。

#### freeBSD用户
```
pkg install libpcap
pkg install libnet
```

#### Linux用户 (debian)
```
apt install libnet1
apt install libpcap
```

#### 注
对于Mac、linux或bsd用户，如果你下载/自行编译的版本是nolibnet版的，也不需要安装libnet。