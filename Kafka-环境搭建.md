### 一.安装Kafka
#### 1.下载Kafka
官网下载：[https://www.apache.org/dyn/closer.cgi?path=/kafka/3.0.0/kafka_2.13-3.0.0.tgz](https://www.apache.org/dyn/closer.cgi?path=/kafka/3.0.0/kafka_2.13-3.0.0.tgz)

#### 2.解压安装包
```
$ tar -zxvf kafka_2.13-3.0.0.tgz
```

### 二.启动Kafka
#### 1.进入安装目录
```
$ cd /home/jonas/resources/kafka_2.13-3.0.0
```

#### 2.启动Zookeeper
```
$ nohup bin/zookeeper-server-start.sh config/zookeeper.properties &
```

#### 3.启动kafka
```
$ nohup bin/kafka-server-start.sh config/server.properties &
```
如果出现`cannot allocate memory`异常，则修改`kafka-server-start.sh`里面的配置：
```
export KAFKA_HEAP_OPTS="-Xmx256M -Xms256M"
```