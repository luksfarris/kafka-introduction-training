
### Kafka Command-Line Interface (CLI) Examples

Kafka Topics

```shell
# List topics 
kafka-topics --bootstrap-server localhost:9092 --list 
# Create topics
kafka-topics --bootstrap-server localhost:9092 --topic first_topic --create
# Create a topic with specific number of partitions
kafka-topics --bootstrap-server localhost:9092 --topic second_topic --create --partitions 3
# Create a topic with specific replication factor (not working in single-node setup)
kafka-topics --bootstrap-server localhost:9092 --topic third_topic --create --partitions 3 --replication-factor 3
# Create a topic (working)
kafka-topics --bootstrap-server localhost:9092 --topic third_topic --create --partitions 3 --replication-factor 2
# List topics
kafka-topics --bootstrap-server localhost:9092 --list 
# Describe a topic
kafka-topics --bootstrap-server localhost:9092 --topic first_topic --describe
# Delete a topic 
kafka-topics --bootstrap-server localhost:9092 --topic first_topic --delete
# (only works if delete.topic.enable=true)
```
Kafka Producer

```shell
# Create first topic again
kafka-topics --bootstrap-server localhost:9092 --topic first_topic --create --partitions 1
# producing
kafka-console-producer --bootstrap-server localhost:9092 --topic first_topic 
>  Hello World
# ^C  -> Ctrl + C is used to exit the producer
# producing with properties
kafka-console-producer --bootstrap-server localhost:9092 --topic first_topic --producer-property acks=all
> Acked hello world
# producing to a non existing topic
kafka-console-producer --bootstrap-server localhost:9092 --topic new_topic
# our new topic only has 1 partition
kafka-topics --bootstrap-server localhost:9092 --topic new_topic --describe
# produce with keys
kafka-console-producer --bootstrap-server localhost:9092 --topic first_topic --property parse.key=true --property key.separator=:
>example key:example value
>name:Łukaszek
```

Kafka Consumer

```shell
# consuming
kafka-console-consumer --bootstrap-server localhost:9092 --topic second_topic
# (!) on a new  terminal
kafka-console-producer --bootstrap-server localhost:9092 --producer-property partitioner.class=org.apache.kafka.clients.producer.RoundRobinPartitioner --topic second_topic
# consuming from beginning
kafka-console-consumer --bootstrap-server localhost:9092 --topic second_topic --from-beginning
# display key, values and timestamp in consumer
kafka-console-consumer --bootstrap-server localhost:9092 --topic second_topic --formatter org.apache.kafka.tools.consumer.DefaultMessageFormatter --property print.timestamp=true --property print.key=true --property print.value=true --property print.partition=true --from-beginning
```

Kafka Consuming with Groups

```shell
# start one consumer
kafka-console-consumer --bootstrap-server localhost:9092 --topic third_topic --group my-first-application
# start one producer and start producing
kafka-console-producer --bootstrap-server localhost:9092 --producer-property partitioner.class=org.apache.kafka.clients.producer.RoundRobinPartitioner --topic third_topic
# start another consumer part of the same group. See messages being spread
kafka-console-consumer --bootstrap-server localhost:9092 --topic third_topic --group my-first-application
# start another consumer part of a different group from beginning
kafka-console-consumer --bootstrap-server localhost:9092 --topic third_topic --group my-second-application --from-beginning
```

Kafka Managing Consumer Groups

```shell
# list consumer groups
kafka-consumer-groups --bootstrap-server localhost:9092 --list
# describe one specific group
kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group my-second-application
# describe another group
kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group my-first-application
# start a consumer
kafka-console-consumer --bootstrap-server localhost:9092 --topic first_topic --group my-first-application
# describe the group now
kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group my-first-application
# describe a console consumer group (change the end number)
kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group console-consumer-10[...]92
# start a console consumer
kafka-console-consumer --bootstrap-server localhost:9092 --topic first_topic --group my-first-application
# describe the group again
kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group my-first-application
```
