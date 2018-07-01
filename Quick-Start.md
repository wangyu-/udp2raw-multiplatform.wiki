In this article, we assume you are familiar with original udp2raw, if you are not,  check https://github.com/wangyu-/udp2raw-tunnel and come back later.

# Basic Usage

### Background
假设你有一个服务监听在VPS(linux系统)的udp 7777端口上，但是你的运营商对udp有限制，你想用udp2raw来把udp流量伪装成tcp，绕过限制。你的本地电脑是Windows或MacOS系统。

Assume you have a servce listen on the udp port 777 of your linux server , but a firewall restricts the udp connection in the middle.  Now you want to use udp2raw to bypass the restriction. The system of your local computer is Windows/Mac.

### Server Setup

Download an run udp2raw server on VPS，address：https://github.com/wangyu-/udp2raw-tunnel/releases

Use following commands：

```bash
# Run at server side:
./udp2raw_amd64 -s -l0.0.0.0:4096 -r 127.0.0.1:7777  -a -k "passwd" --raw-mode faketcp
```
(if you want to keep udp2raw running after ssh exited，goole for the usage of either of nohup/screen/tmux)

### Client Setup

Install pcap, for details check [this link](https://github.com/wangyu-/udp2raw-multiplatform/wiki/Install-pcap-and-libnet)。

Download udp2raw clients，from [this link](https://github.com/wangyu-/udp2raw-multiplatform/releases) .(For some platforms, there might be two files in the tar ball, use the one with `_nolibnet` suffix. For easier typing, you can delete the suffix of `_nolibnet` manullay. In the following article, we will assume you have already removed the `_nolibnet` suffix).

```
# Run at client side
udp2raw_mp.exe -c -l0.0.0.0:3333  -r44.55.66.77:4096 -k "passwd" --raw-mode easy-faketcp
```
##### Note
easy-faketcp is a new mode of udp2raw_mp，its able to commuicate with a server of `faketcp`，without the need of adding iptables/firewalls rules .

### How it looks like now
##### Server Output
![image](https://github.com/wangyu-/udp2raw-multiplatform/blob/portable/images/multiplatform/mp1.PNG)

##### Client Output 
![image](https://github.com/wangyu-/udp2raw-multiplatform/blob/portable/images/multiplatform/mp2.PNG)

(There is color on my side, because I am using msys2 shell and added the option of `--enable-color`. If you are using cmd/powershell in windows, there is no color)

### Finish

Everthing is done.  Now, connecting to 127.0.0.1:3333 (udp) is equivalent to connecting to udp port 7777 on VPS, every udp traffic will be "faked" to tcp, no udp traffic will be exposed.

# Advanced Usage

`easy-faketcp` mode is easy but not optimal in performance. With a few addition steps, you can use the `faketcp` mode with better performance, its suggested to use `faketcp` mode.

First , use `-g` options to generate the needed firwall rules.
```
udp2raw_mp.exe -c -l0.0.0.0:3333  -r44.55.66.77:4096 -k "passwd" --raw-mode faketcp -g
```

Expected Outputs：

![image](https://github.com/wangyu-/udp2raw-multiplatform/blob/portable/images/multiplatform/mp3.PNG)

For example , on windows上，usage：
```
netsh advfirewall firewall add rule name=udp2raw protocol=TCP dir=in remoteip=44.55.66.77/32 remoteport=4096 action=block
netsh advfirewall firewall add rule name=udp2raw protocol=TCP dir=out remoteip=44.55.66.77/32 remoteport=4096 action=block
```

Just copy and paste and run。

Delete `-g` optional ，run udp2raw again：

```
udp2raw_mp.exe -c -l0.0.0.0:3333  -r44.55.66.77:4096 -k "passwd" --raw-mode faketcp
```

Done, so you can use the more performanced `faketcp` mode. In this way, you can also use `icmp mode`(which turns udp traffic into `icmp` of course).