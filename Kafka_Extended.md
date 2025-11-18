

## Kafka Extended

### Resources

- The source for this part is at [github.com/conduktor/kafka-connect-wikimedia](https://github.com/conduktor/kafka-connect-wikimedia)
- Connector library: https://www.confluent.io/hub

### Kafka Connect

To spin up the extended infra, use

```shell
docker compose -f docker/extended.compose.yml up
```

Open [localhost:9094/ui/clusters/kafka-cluster-extended/connectors](http://localhost:9094/ui/clusters/kafka-cluster-extended/connectors) and create a new connector named `wikimedia-source-connector`:

```json
{
    "name": "wikimedia-source-connector",
    "tasks.max": "1",
    "connector.class": "io.conduktor.demos.kafka.connect.wikimedia.WikimediaConnector",
    "topic": "wikimedia.recentchange.connect",
    "url": "https://stream.wikimedia.org/v2/stream/recentchange",
    "errors.tolerance": "all",
    "errors.deadletterqueue.topic.name": "wikimedia.connect.dlq"
}
```

*NB: The custom plugin originally provided by the course creator will **not** work, because the HTTP call to wikimedia will fail with 403 because the author didn't implement a User Agent. I have downloaded his repository, installed Java 11 (using `sdk`) fixed the issue, and rebuilt the jar, which is provided in this repo.*

Make sure you pause the connector after it created a few thousand record, don't let it run forever.


For the Opensearch connector (Elasticsearch sink) you would create one called `elasticsearch-sink`

```json
{
    "name": "elasticsearch-sink",
    "connector.class": "io.confluent.connect.elasticsearch.ElasticsearchSinkConnector",
    "tasks.max": "1",
    "topics": "wikimedia.recentchange.connect",
    "key.ignore": "true",
    "connection.url": "http://opensearch:9200",
    "type.name": "kafka-connect",
    "schema.ignore": "true",
    "behavior.on.malformed.documents": "IGNORE",
    "connection.compression": "true",
    "elastic.http.request.timeout.ms": "30000",
    "elastic.http.connection.timeout.ms": "10000",
    "write.method": "INSERT",
    "elastic.security.protocol": "PLAINTEXT",
    "key.converter": "org.apache.kafka.connect.json.JsonConverter",
    "value.converter": "org.apache.kafka.connect.json.JsonConverter",
    "key.converter.schemas.enable": "false",
    "value.converter.schemas.enable": "false"
}
```

However this will NOT work with Opensearch, since the recent Elasticsearch connector is not compatible with Opensearch. I have therefore replaced the OS service for an ES container.

You can check that it works by querying Elasticsearch directly:

```shell
curl -X GET "localhost:9200/wikimedia.recentchange.connect/_search?"
```


### Schema Registry

Open Kafka UI, and navigate to the Schema Registry tab. Create a new schema called `myrecord` with the following details:

```json
{
    "type": "record",
    "name": "myrecord",
    "fields": [
        {
            "name": "f1",
            "type": "string"
        }
    ]
}
```

Now you can open jupyter and run the cells in `6_schema_registry.ipynb` to produce records conforming to this schema.