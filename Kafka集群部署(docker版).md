### 1，zookeeper部署
链接：https://github.com/WickLong/zookeeper/wiki/zookeeper%E9%9B%86%E7%BE%A4%E9%83%A8%E7%BD%B2%EF%BC%88docker%E7%89%88%EF%BC%89

### 2，kafka镜像拉取
docker pull confluentinc/cp-kafka:latest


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
  -v /usr/docker/kafka/config/kafka-jvm-options:/opt/kafka/config/kafka-jvm-options \
  -e KAFKA_HEAP_OPTS="$(cat /usr/docker/kafka/config/kafka-jvm-options | xargs)" \
  -e KAFKA_BROKER_ID=1 \
  -e KAFKA_ZOOKEEPER_CONNECT=192.168.46.132:2181,192.168.46.133:2181,192.168.46.135:2181 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://192.168.46.132:9092 \
  -e KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092 \
  -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=3 \
  confluentinc/cp-kafka:latest



