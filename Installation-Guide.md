#### Postgres OSM Database
How to add the db:

Create a database with user postgres
import the edmonton metro extract osm data with osmosis
create a materialized view with the geohash data

	CREATE MATERIALIZED VIEW public.geohashed_nodes AS 
	 SELECT *, st_x(nodes.geom) AS lon, st_y(nodes.geom) AS lat, st_geohash(st_setsrid(st_makepoint(st_x(nodes.geom), st_y(nodes.geom)), 4326)) AS geohash
	   FROM nodes

add index to the geohashes

	CREATE INDEX geo_idx ON geohashed_nodes (geohash text_pattern_ops);

add nodes idx for ways table with the following command:

    CREATE INDEX nodes_idx on ways USING GIN ("nodes");

add a cost column to the ways table
	
	ALTER TABLE ways ADD COLUMN cost integer;


#### Kafka Installation and Configuration Instructions
1) Start zookeeper:  

```bin/zookeeper-server-start.sh config/zookeeper.properties```

2) Start kafka server:  

```bin/kafka-server-start.sh config/server.properties```

3) List the topics just to check:  

```bin/kafka-topics.sh --list --zookeeper localhost:2181```

Create a topic if it isnt there:

```bin/kafka-console-producer.sh --broker-list localhost:9092 --topic segments```

4) Start the spark stream on a topic

```bin/spark-submit --jars external/kafka-assembly/target/spark-streaming-kafka-assembly_2.11-2.0.0-SNAPSHOT.jar examples/src/main/python/streaming/distributed_route_streaming.py localhost:9092 segments```

5) Go to the kafka-producer folder and run the java code 

To list all messages in a topic called 'test':

```target/kafka-producer producer```

```bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic test --from-beginning```

