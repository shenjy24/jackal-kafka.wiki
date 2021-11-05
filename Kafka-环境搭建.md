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
**注意事项**

（1） `log.dirs`默认配置为`/tmp/kafka-logs`，为避免权限问题最好修改该配置：
```
log.dirs=/home/jonas/resources/kafka_2.13-3.0.0/logs
```

（2） 如果出现`cannot allocate memory`异常，则修改`kafka-server-start.sh`里面的配置：
```
export KAFKA_HEAP_OPTS="-Xmx256M -Xms256M"
```

（3）如果需要外部访问，`server.properties`需要修改配置，示例如下
```
listeners=PLAINTEXT://192.168.157.128:9092
//客户端通过 advertised.listeners 访问 Kafka
advertised.listeners=PLAINTEXT://192.168.157.128:9092
```
这两配置细节参考：[listeners 配置](https://github.com/shenjy24/jackal-kafka/wiki/listeners-%E9%85%8D%E7%BD%AE)

#### 4.创建topic
```
$ bin/kafka-topics.sh --create --bootstrap-server 192.168.157.128:9092 --replication-factor 1 --partitions 1 --topic topicA
```