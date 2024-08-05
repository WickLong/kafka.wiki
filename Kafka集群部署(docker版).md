### 1，zookeeper部署
链接：https://github.com/WickLong/zookeeper/wiki/zookeeper%E9%9B%86%E7%BE%A4%E9%83%A8%E7%BD%B2%EF%BC%88docker%E7%89%88%EF%BC%89

### 2，kafka镜像拉取
docker pull wurstmeister/kafka

### 3，创建kafka文件空间
mkdir /usr/docker/kafka/config
mkdir /usr/docker/kafka/data
mkdir /usr/docker/kafka/logs

### 4,启动文件配置
1）创建文件 vim mkdir /usr/docker/kafka/config/server.properties

2)配置内容如下
broker.id=0
log.dirs=/usr/docker/kafka/data
listeners=PLAINTEXT://:9092
log.dir=/usr/docker/kafka/logs
zookeeper.connect=192.168.46.132:2181,192.168.46.133:2181,192.168.46.135:2181
zookeeper.session.timeout.ms=6000

### 5，配置堆大小
创建文件：vim /usr/docker/kafka/config/kafka-jvm-options

配置内容如下：
-Xms256M
-Xmx512M
-XX:+UseG1GC
-XX:MaxGCPauseMillis=20
-XX:InitiatingHeapOccupancyPercent=35


### 6，运行容器
docker run -d \
  --name kafka \
  -p 9092:9092 \
  -v /usr/docker/kafka/config/server.properties:/etc/kafka/server.properties \
  -v /usr/docker/kafka/data:/var/lib/kafka/data \
  -v /usr/docker/kafka/logs:/var/lib/kafka/logs \
  -v /usr/docker/kafka/config/kafka-jvm-options:/opt/kafka/config/kafka-jvm-options \
  -e KAFKA_HEAP_OPTS="$(cat /usr/docker/kafka/config/kafka-jvm-options | xargs)" \
  wurstmeister/kafka

docker run -d \
  --name kafka1 \
  -p 9092:9092 \
  -v /usr/docker/kafka/config/server.properties:/etc/kafka/server.properties \
  -v /usr/docker/kafka/data:/var/lib/kafka/data \
  -v /usr/docker/kafka/logs:/var/lib/kafka/logs \
  -v /usr/docker/kafka/config/kafka-jvm-options:/opt/kafka/config/kafka-jvm-options \
  -e KAFKA_HEAP_OPTS="$(cat /usr/docker/kafka/config/kafka-jvm-options | xargs)" \
  -e KAFKA_ZOOKEEPER_CONNECT="192.168.46.132:2181" \
  wurstmeister/kafka


