# Consumer
```python
from kafka import KafkaProducer
producer = KafkaProducer(bootstrap_servers='localhost:9092')
for _ in range(100):
    # foobar topic 에 메시지를 전송 합니다.
    producer.send('foobar', b'some_message_bytes')

future = producer.send('foobar', b'another_message')
result = future.get(timeout=60)
producer.flush()

producer.send('foobar', key=b'foo', value=b'bar')

# message을 json 형태로 송부 합니다.
import json
producer = KafkaProducer(value_serializer=lambda v: json.dumps(v).encode('utf-8'))
producer.send('fizzbuzz', {'foo': 'bar'})

# record의 key 형태를 string 형태로 보냅니다.
producer = KafkaProducer(key_serializer=str.encode)
producer.send('flipflap', key='ping', value=b'1234') # b'ping' -> 'pring'

# messages 을 압축해 전송합니다.
producer = KafkaProducer(compression_type='gzip')
for i in range(1000):
    producer.send('foobar', b'msg %d' % i)
```

메시지 전송후 terminal 에서 아래 코드 확인 
```shell 
./kafka-console-consumer --bootstrap-server localhost:9092 -topic foobar --from-beginning 
```


## result debug 시 attribute 목록
```
result = {RecordMetadata: 10} RecordMetadata(topic='foobar', partition=0, topic_partition=TopicPartition(topic='foobar', partition=0), offset=403, timestamp=1659831215429, log_start_offset=0, checksum=None, serialized_key_size=-1, serialized_value_size=15, serialized_header_size=-1)
 checksum = {NoneType} None
log_start_offset = {int} 0
offset = {int} 403
partition = {int} 0
serialized_header_size = {int} -1
serialized_key_size = {int} -1
serialized_value_size = {int} 15
timestamp = {int} 1659831215429
topic = {str} 'foobar'
topic_partition = {TopicPartition: 2} TopicPartition(topic='foobar', partition=0)
00 = {str} 'foobar'
01 = {int} 0
02 = {TopicPartition: 2} TopicPartition(topic='foobar', partition=0)
03 = {int} 403
04 = {int} 1659831215429
05 = {int} 0
06 = {NoneType} None
07 = {int} -1
08 = {int} 15
09 = {int} -1
```

# Producer