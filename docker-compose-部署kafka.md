### 安装docker-compose
# 安装 Docker Compose 的最新稳定版本
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# 添加可执行权限
sudo chmod +x /usr/local/bin/docker-compose

# 创建软链接到 /usr/bin 目录，以便在任何地方都可以直接执行 docker-compose 命令
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
docker-compose --version

### 创建docker-compose.yml
vim docker-compose.yml

内容：
services:
 kafka:
  image: confluentinc/cp-kafka:latest
  container_name: kafka
  hostname: kafka
  ports:
   - "9092:9092"
  environment:
   KAFKA_BROKER_ID: 1
   KAFKA_ADVERTISED_LISTENERS: INSIDE://kafka:9093,OUTSIDE://localhost:9092
   KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: INSIDE:PLAINTEXT,OUTSIDE:PLAINTEXT
   KAFKA_INTER_BROKER_LISTENER_NAME: INSIDE
   KAFKA_LISTENERS: INSIDE://0.0.0.0:9093,OUTSIDE://0.0.0.0:9092
   KAFKA_ZOOKEEPER_CONNECT: 192.168.46.132:2181,192.168.46.133:2181,192.168.46.135:2181
   KAFKA_HEAP_OPTS: "-Xmx512m -Xms256m"

### 启动
docker-compose up -d