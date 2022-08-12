# Install 
## Mac
```shell
brew install kafka
```

1. 설치 시 kafka 와 dependencies 가 있는 패키지 목록을 볼수 있다.
Installing dependencies for kafka: openjdk, ca-certificates, openssl@1.1 and zookeeper

# Start 
```shell
brew install kafka
brew services start zookeeper
brew services start kafka
```

## kafka 설치 경로 확인
brew info kafka
```
kafka: stable 3.2.1 (bottled)
Open-source distributed event streaming platform
https://kafka.apache.org/
/usr/local/Cellar/kafka/3.2.1 (207 files, 99.5MB) * <----- 여길 확인해 주세요
  Poured from bottle on 2022-08-07 at 08:23:31
From: https://github.com/Homebrew/homebrew-core/blob/HEAD/Formula/kafka.rb
License: Apache-2.0
==> Dependencies
Required: openjdk ✔, zookeeper ✔
==> Caveats
To restart kafka after an upgrade:
  brew services restart kafka
Or, if you don't want/need a background service you can just run:
  /usr/local/opt/kafka/bin/kafka-server-start /usr/local/etc/kafka/server.properties
==> Analytics
install: 11,139 (30 days), 33,082 (90 days), 101,058 (365 days)
install-on-request: 11,122 (30 days), 33,061 (90 days), 100,996 (365 days)
build-error: 0 (30 days)
```

## kafka script 저장 경로로 이동하기
```
cd /usr/local/Cellar/kafka/3.2.1/bin
```

## kafka broker 생성 및 토픽 생성하기

- 1개 `partition` 생성하기
kafka version > 2.2
```
./kafka-topics --create --bootstrap-server localhost:9092 --replication-factor 1 -partitions 1 --topic tutorial 
```

kafka version < 2.2
```
./kafka-topics --create --zookeeper localhost:2181 --replication-factor 1 -partitions 1 --topic tutorial
```

## Producer 
```
./kafka-console-producer --broker-list localhost:9092 --topic tutorial

# hello kafka 입력 
> hello
> kafka
```
### 생성된 토픽 리스트 보기
```shell
kafka-topics --bootstrap-server localhost:9092 --list
```


## Consumer
```
./kafka-console-consumer --bootstrap-server localhost:9092 -topic tutorial --from-beginning 
```


tutorial test
hell
kafka

