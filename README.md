## Kafka Course

### Intro

*Welcome to this training, and thank you for your enthusiasm. The training is divided in two days, of about four hours each.*

*Here I remark a few decisions I've made for this training. We are going to watch the abridged version of Stephane Maarek's Udemy course `Apache Kafka Series - Learn Apache Kafka for Beginners v3`. I say abridged because we will skip a few sessions that are less relevant for our learning goals. The Github repository for the Udemy course is available at [github.com/conduktor/kafka-beginners-course](https://github.com/conduktor/kafka-beginners-course/) and all materials can be found at [docs.conduktor.io/learn/fundamentals](https://docs.conduktor.io/learn/fundamentals).*

*Unlike Mr. Maarek, I've decided not to ask people run Kafka locally via binaries, but instead via containers (e.g., docker, postman). This should provide a more reproducible learning experience, less installation issues, and more importantly, an experience more closely related to what is used in production. For this reason I'm also providing infrastrucure using Confluent's images.* 

*As the training suggests, we will be using Kafka 4, released on March 2025. Notably, this is the first version of Kafka that runs without zookeeper, instead using KRaft, short for Kafka Raft (see differences [here](https://developer.confluent.io/learn/kraft/) and [here](https://kafka.apache.org/41/documentation/zk2kraft.html)). It's good to read about Zookeeper on your own, it's very likely production clusters are still using it. The training uses a single-node setup, however I've provided and will discuss a 2-node setup, as an opportunity to discuss replication.*

*Lastly, the trainer suggests using his own company 'Konductor' as a visual way to understand cluster changes. However, I've decided not to recommend that, and provided an open-source alternative instead with the deploy. The alternative we'll be using is Kafka UI from Provectus/Kafbat [github.com/provectus/kafka-ui](https://github.com/provectus/kafka-ui).*

*- Lucas Farris - *Wroclaw, November 2025**

---

### Resources

- All `librdkafka` configurations https://github.com/confluentinc/librdkafka/blob/master/CONFIGURATION.md
- Course source: https://github.com/conduktor/kafka-beginners-course/tree/main
- Course docs: https://docs.conduktor.io/learn/fundamentals
- Python client source: https://github.com/confluentinc/confluent-kafka-python
- Python client docs: https://docs.confluent.io/platform/current/clients/confluent-kafka-python
- Kafka 4.1 full documentation https://kafka.apache.org/41/documentation.html
- OpenSearch Python client documentation: https://docs.opensearch.org/latest/clients/python-low-level/
- Kafka UI configs (this is from a fork called Kafbat, I suppose provectus closed) https://ui.docs.kafbat.io/configuration/misc-configuration-properties

### Getting Started

**Step 1.** Start Kafka

```shell
docker compose -f docker/compose.yml up  
```

**Step 2.** Accessing Kafka Via Terminal
```shell
# connecting to the command line
docker exec -it kafka_node_1 bash
```

The UI service should be available at: [localhost:9094](http://localhost:9094)

**Step 3.** Kafka Python Libraries

Connect to Jupyter at [localhost:8888](http://localhost:8888). The password is `kafka`.

**Step 4.** Verify the OpenSearch node 

You can check opening [localhost:9200/](http://localhost:9200/) on your browser.

The UI is available at [localhost:5601](http://localhost:5601).