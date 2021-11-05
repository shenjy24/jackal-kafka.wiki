#### listeners配置

kafka监听的网卡的ip，假设你机器上有两张网卡，内网`192.168.0.213`和外网`101.89.163.1`
如下配置
```
listeners=PLAINTEXT://192.168.0.213:9092
```
那么kafka只监听内网网卡，即只接收内网网卡的数据，如果如下配置：
```
listeners=PLAINTEXT://101.89.163.1:9092
```
那么kafka只监听外网网卡，即只接收外网网卡的数据。

当然ip可以配置成`0.0.0.0`，监听所有网卡。

总结：`listeners` 解决的是 `kafka` 监听来自于哪个网卡的请求。

#### advertised.listeners配置

一般配置成这样：
```
listeners=PLAINTEXT://192.168.0.213:9092
advertised.listeners=PLAINTEXT://101.89.163.1:9092
```