I suggest we use Kafka as the backbone.

To get started setting up a basic instance:

[Kafka Quickstart Guide](https://kafka.apache.org/documentation.html#quickstart): Only the first three steps are really necessary (takes 2 minutes!). Step 5 is helpful for debugging. We will probably send all messages on the same topic, so keeping a terminal with a consumer like in step 5 open will be useful for debugging.

Get the [Kafka Python Module](https://github.com/dpkp/kafka-python). `pip install kafka-python` is all you need.