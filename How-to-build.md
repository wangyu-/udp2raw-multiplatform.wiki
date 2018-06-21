# install pcap ,and libnet(if necessary)

##### for linux (debian)
```
apt install libpcap-dev
apt install libnet1-dev
```

##### for mac
```
brew install libpcap
brew install libnet
```

##### for freebsd
```
pkg install libpcap
pkg install libnet
```

##### for windows

You dont need libnet at all(to run/to build). And you dont need to install pcap/winpcap to build.

# build 

check this article, its almost same. https://github.com/wangyu-/tinyPortMapper/wiki/How-to-build

##### a few differences

for linux use `make linux` or `make linux_nolibnet`

for mac use `make mac` or `make mac_nolibnet`

for freebsd use `make freebsd` or `make freebsd_nolibnet`