# Kafka Practical Coding Guide — Go, CLI and Configuration

Companion to [Kafka and RabbitMQ 100 concepts](kafka-rabbitmq-100-concepts.md). Learn by creating files, running programs, changing configurations and observing failures. Examples are independent unless explicitly linked. Local examples are not production deployments. Code and commands are study examples, not execution-tested here. Use Kafka 4.x (KRaft), Go and Docker or equivalent Podman commands. Production configuration must be validated for the exact broker/client version.

## Beginner — 1. Create your workspace

```bash
mkdir kafka-lab && cd kafka-lab
go mod init example.com/kafka-lab
go get github.com/twmb/franz-go/pkg/kgo
go get github.com/twmb/franz-go/pkg/kadm
mkdir -p cmd/producer cmd/consumer
go version
```

Project layout:

```text
kafka-lab/
  go.mod
  go.sum
  compose.yaml
  Makefile
  cmd/producer/main.go
  cmd/consumer/main.go
  internal/   # reusable application code later
```

## 2. Start Kafka locally

```yaml
# compose.yaml
services:
  kafka:
    image: apache/kafka:4.0.2
    ports:
      - "127.0.0.1:9092:9092"
    volumes:
      - kafka-data:/tmp/kraft-combined-logs
volumes:
  kafka-data:
```

```bash
docker compose up -d
docker compose logs -f kafka
docker compose exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
```

The official image's default single-node configuration is suitable for this host-based lab. For another container use an appropriately configured internal advertised listener; localhost in a container is that container itself.

## 3. Makefile

A Makefile provides repeatable shortcuts. Recipe lines must begin with a tab.

```makefile
.PHONY: up down topic producer consumer test
up:
	docker compose up -d
down:
	docker compose down
topic:
	docker compose exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --if-not-exists --topic orders --partitions 3 --replication-factor 1
producer:
	go run ./cmd/producer
consumer:
	go run ./cmd/consumer
test:
	go test -race ./...
```

## 4. Create and describe a topic

```bash
make topic
docker compose exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic orders
```

Expect three partitions and one replica each. A production cluster normally has more replicas.

## 5. Publish using the CLI

```bash
docker compose exec kafka /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders --property parse.key=true --property key.separator=:
# Type:
customer-1:order-created
customer-2:order-created
```

## 6. Consume and display keys

```bash
docker compose exec kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic orders --from-beginning --property print.key=true --property print.partition=true --property print.offset=true
```

## 7. First complete Go producer

Save as cmd/producer/main.go. Franz-go enables idempotent writes by default unless incompatible options disable them. This does not make repeated business events unique.

```go
package main

import (
    "context"
    "log"
    "time"
    "github.com/twmb/franz-go/pkg/kgo"
)

func main() {
    cl, err := kgo.NewClient(
        kgo.SeedBrokers("localhost:9092"),
        kgo.RequiredAcks(kgo.AllISRAcks()),
    )
    if err != nil { log.Fatal(err) }
    defer cl.Close()
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()
    err = cl.ProduceSync(ctx, &kgo.Record{
        Topic: "orders",
        Key: []byte("customer-1"),
        Value: []byte("order-created"),
    }).FirstErr()
    if err != nil { log.Fatal(err) }
    log.Println("published")
}
```

Run make producer. Inspect the record using the CLI.

## 8. First complete Go consumer with manual commit

Save as cmd/consumer/main.go.

```go
package main

import (
    "context"
    "log"
    "os"
    "os/signal"
    "syscall"
    "time"
    "github.com/twmb/franz-go/pkg/kgo"
)

func main() {
    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
    defer stop()
    cl, err := kgo.NewClient(
        kgo.SeedBrokers("localhost:9092"),
        kgo.ConsumerGroup("orders-worker"),
        kgo.ConsumeTopics("orders"),
        kgo.ConsumeResetOffset(kgo.NewOffset().AtStart()),
        kgo.DisableAutoCommit(),
        kgo.BlockRebalanceOnPoll(),
    )
    if err != nil { log.Fatal(err) }
    defer cl.CloseAllowingRebalance()
    for ctx.Err() == nil {
        fs := cl.PollRecords(ctx, 20)
        if ctx.Err() != nil { cl.AllowRebalance(); break }
        for _, e := range fs.Errors() { log.Print(e) }
        failed := false
        fs.EachRecord(func(r *kgo.Record) {
            if failed { return }
            // Replace this log with durable, idempotent work.
            log.Printf("partition=%d offset=%d key=%s value=%s", r.Partition,r.Offset,r.Key,r.Value)
            cctx,cancel := context.WithTimeout(ctx,5*time.Second)
            defer cancel()
            if err := cl.CommitRecords(cctx,r); err != nil {
                log.Print(err)
                failed = true
            }
        })
        cl.AllowRebalance()
        if failed { return }
    }
}
```

Run make consumer in one terminal and make producer in another. Stop and restart the consumer. It should resume from committed offsets. Bound the processing time to stay within group poll limits.

## 9. JSON event and headers

Replace the record construction in the producer; import encoding/json and time. Generate a stable unique ID at business-event creation, not on every retry.

```go
type Order struct {
    ID string `json:"id"`
    Customer string `json:"customer"`
    AmountPaise int64 `json:"amount_paise"`
}
payload, err := json.Marshal(Order{"order-001","customer-1",150000})
if err != nil { return err } // inside a function returning error
record := &kgo.Record{
    Topic:"orders", Key:[]byte("customer-1"), Value:payload,
    Headers:[]kgo.RecordHeader{
        {Key:"event-id",Value:[]byte("evt-001")},
        {Key:"schema-version",Value:[]byte("1")},
    },
    Timestamp:time.Now(),
}
```

## 10. Environment-based configuration

```bash
export KAFKA_BROKERS=localhost:9092
export KAFKA_GROUP=orders-worker
```

```go
// imports: os, strings, fmt
brokers := os.Getenv("KAFKA_BROKERS")
if brokers == "" { return fmt.Errorf("KAFKA_BROKERS required") }
opts := []kgo.Opt{kgo.SeedBrokers(strings.Split(brokers,",")...)}
```

## Intermediate — 11. Consumer group scaling

Run the consumer in four terminals. With three partitions and the same conventional group, at least one member will be idle. Change the group name to audit to obtain an independent subscription.

```bash
docker compose exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group orders-worker
```

## 12. Partition keys and ordering experiment

```go
// cl and ctx are from the producer.
for _, value := range []string{"created","paid","shipped"} {
    if err := cl.ProduceSync(ctx,&kgo.Record{
        Topic:"orders",Key:[]byte("order-001"),Value:[]byte(value),
    }).FirstErr(); err != nil { return err }
}
```

Observe the same partition and increasing offsets. Do not assume global ordering or stable key placement after partition expansion.

## 13. Increase partition count

```bash
docker compose exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic orders --partitions 6
```

Existing records do not move. Kafka does not support decreasing partitions in place.

## 14. Reset offsets and replay

Stop all consumers of the target group first. Preview before applying.

```bash
docker compose exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group orders-worker --topic orders --reset-offsets --to-earliest --dry-run
docker compose exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group orders-worker --topic orders --reset-offsets --to-earliest --execute
```

Replay can duplicate external effects; test with an isolated group first.

## 15. Topic retention

```bash
docker compose exec kafka /opt/kafka/bin/kafka-configs.sh --bootstrap-server localhost:9092 --entity-type topics --entity-name orders --alter --add-config retention.ms=86400000,segment.ms=3600000
```

Deletion operates on segments, not exactly at each record's expiry time.

## 16. Log compaction and tombstones

```bash
docker compose exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --topic device-state --partitions 3 --replication-factor 1 --config cleanup.policy=compact
```

```go
err := cl.ProduceSync(ctx,
    &kgo.Record{Topic:"device-state",Key:[]byte("r1"),Value:[]byte("up")},
    &kgo.Record{Topic:"device-state",Key:[]byte("r1"),Value:[]byte("down")},
).FirstErr()
if err != nil { return err }
// Later delete state with a null value, not an empty byte slice.
return cl.ProduceSync(ctx,&kgo.Record{
    Topic:"device-state",Key:[]byte("r1"),Value:nil,
}).FirstErr()
```

Compaction is asynchronous and tombstones have a retention window.

## 17. Batching and compression

Use these client options on a producer; benchmark before selecting values.

```go
kgo.ProducerLinger(10*time.Millisecond),
kgo.ProducerBatchMaxBytes(128*1024),
kgo.ProducerBatchCompression(kgo.ZstdCompression()),
kgo.MaxBufferedRecords(10000),
```

Linger trades latency for throughput; a full buffer blocks or rejects depending on API.

## 18. Asynchronous publishing with completion handling

```go
// imports sync and context
var wg sync.WaitGroup
for _, payload := range payloads {
    wg.Add(1)
    cl.Produce(ctx,&kgo.Record{Topic:"orders",Value:payload},
        func(r *kgo.Record,err error){
            defer wg.Done()
            if err != nil { log.Printf("publish failed: %v",err); return }
            log.Printf("offset=%d",r.Offset)
        })
}
wg.Wait()
```

Use a bounded input batch; production must persist or report failures, not just log them.

## 19. Timeouts

```go
kgo.RecordDeliveryTimeout(30*time.Second),
kgo.RequestTimeoutOverhead(10*time.Second),
```

A timeout can leave the publish outcome uncertain. Retry using the original event ID.

## 20. Admin API with Go

```go
// import github.com/twmb/franz-go/pkg/kadm
admin := kadm.NewClient(cl)
res, err := admin.CreateTopics(ctx,3,1,map[string]*string{},"telemetry")
if err != nil { return err }
for name, detail := range res {
    if detail.Err != nil { log.Printf("%s: %v",name,detail.Err) }
}
```

Inspect both request errors and per-topic errors.

## Advanced — 21. Manual commits and partition concurrency

```text
Poll -> group records by partition -> bounded workers
Each partition: process offsets in ascending order
Only commit highest contiguous successfully processed offset
Wait for workers -> allow rebalance
```

Never commit offset 12 when offset 11 failed. Use bounded batches and cancel work on shutdown.

## 22. Pause and resume

```go
cl.PauseFetchPartitions(map[string][]int32{"orders":{0}})
 // continue polling; handle existing buffered records
cl.ResumeFetchPartitions(map[string][]int32{"orders":{0}})
```

Useful when a partition's downstream dependency is overloaded. Pausing alone is not a full retry or memory-management solution.

## 23. Kafka transaction: atomic publishing

Create a separate client with a unique transactional ID per concurrently active producer. Keep the ID stable for its logical instance across restarts.

```go
tx,err := kgo.NewClient(kgo.SeedBrokers("localhost:9092"),
    kgo.TransactionalID("publisher-instance-1"))
if err != nil { return err }
defer tx.Close()
if err := tx.BeginTransaction(); err != nil { return err }
err = tx.ProduceSync(ctx,&kgo.Record{Topic:"orders",Value:[]byte("created")}).FirstErr()
if err != nil {
    abortCtx,cancel := context.WithTimeout(context.Background(),10*time.Second)
    defer cancel()
    if abortErr := tx.EndTransaction(abortCtx,kgo.TryAbort); abortErr != nil {
        return fmt.Errorf("publish: %v; abort: %w",err,abortErr)
    }
    return err
}
return tx.EndTransaction(ctx,kgo.TryCommit)
```

A failed/ambiguous commit needs client-specific recovery; do not blindly start another transaction. Single-node labs may require transaction-state replication settings of one; never use those settings in production.

## 24. Read committed records

```go
kgo.FetchIsolationLevel(kgo.ReadCommitted()),
```

For Kafka-to-Kafka exactly-once processing use franz-go GroupTransactSession to couple output records and consumed offsets in one transaction. The previous standalone producer transaction is not a consume-transform-produce transaction.

## 25. Retry and dead-letter topics

```bash
for topic in orders.retry orders.dlq; do
  docker compose exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --if-not-exists --topic "$topic" --partitions 3 --replication-factor 1
done
```

```go
// Fragment: r is failed input record; attempt and error are application state.
headers := append([]kgo.RecordHeader(nil),r.Headers...)
headers = append(headers,kgo.RecordHeader{Key:"failure",Value:[]byte(processErr.Error())})
dst := "orders.retry"
if attempt >= 5 { dst = "orders.dlq" }
if err := cl.ProduceSync(ctx,&kgo.Record{
    Topic:dst,Key:r.Key,Value:r.Value,Headers:headers,
}).FirstErr(); err != nil { return err }
return cl.CommitRecords(ctx,r)
```

Persist attempts, next retry time and original identity in headers/envelope. A retry topic does not implement a timer by itself. Nontransactional transfer may duplicate records after crash; a transactional transfer can make Kafka output/offset atomic.

## 26. Idempotent database consumer

```sql
CREATE TABLE processed_events (
  event_id text PRIMARY KEY,
  processed_at timestamptz DEFAULT now()
);
CREATE TABLE order_totals (
  customer_id text PRIMARY KEY,
  total_paise bigint NOT NULL
);
```

```go
// db is *sql.DB; use a PostgreSQL driver, e.g. pgx stdlib.
func apply(ctx context.Context,db *sql.DB,id,customer string,amount int64) error {
    tx,err := db.BeginTx(ctx,nil)
    if err != nil { return err }
    defer tx.Rollback()
    res,err := tx.ExecContext(ctx,
        "INSERT INTO processed_events(event_id) VALUES($1) ON CONFLICT DO NOTHING",id)
    if err != nil { return err }
    n,err := res.RowsAffected()
    if err != nil { return err }
    if n == 1 {
        _,err = tx.ExecContext(ctx,`INSERT INTO order_totals VALUES($1,$2)
          ON CONFLICT(customer_id) DO UPDATE SET total_paise=order_totals.total_paise+EXCLUDED.total_paise`,customer,amount)
        if err != nil { return err }
    }
    return tx.Commit()
}
```

Commit Kafka only after apply succeeds. Test the same ID twice.

## 27. Transactional outbox

```sql
CREATE TABLE outbox (
  event_id uuid PRIMARY KEY,
  topic text NOT NULL,
  payload jsonb NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  sent_at timestamptz
);
-- In the business transaction:
BEGIN;
UPDATE orders SET status='PAID' WHERE id='order-1';
INSERT INTO outbox(event_id,topic,payload)
VALUES ('8a000000-0000-4000-8000-000000000001','orders','{"id":"order-1","status":"PAID"}');
COMMIT;
```

Relay via CDC or a polling publisher with row leasing. Mark sent after broker acknowledgment. Crash between publish and marking sent creates duplicates; retain stable IDs.

## 28. Protobuf schema evolution

```proto
syntax = "proto3";
package orders.v1;
option go_package = "example.com/kafka-lab/gen/orders";
message OrderPaid {
  string event_id = 1;
  string order_id = 2;
  int64 amount_paise = 3;
  optional string currency = 4;
}
```

Generate using protoc and protoc-gen-go. Never reuse field numbers. Enforce compatibility in CI; a schema registry is an additional service.

## 29. TLS and SASL SCRAM

```go
// imports crypto/tls, os, github.com/twmb/franz-go/pkg/sasl/scram
kgo.DialTLSConfig(&tls.Config{MinVersion:tls.VersionTLS12}),
kgo.SASL(scram.Auth{
    User:os.Getenv("KAFKA_USER"),
    Pass:os.Getenv("KAFKA_PASSWORD"),
}.AsSha512Mechanism()),
```

Use trusted CA roots, hostname verification and a broker configured for SASL_SSL with SCRAM-SHA-512. Never disable certificate verification.

## 30. Broker ACL commands

```bash
# Run with a configured admin client.properties file
kafka-acls.sh --bootstrap-server broker:9093 --command-config admin.properties --add --allow-principal User:analytics --operation Read --topic orders
kafka-acls.sh --bootstrap-server broker:9093 --command-config admin.properties --add --allow-principal User:analytics --operation Read --group orders-worker
```

Grant producer Write and any required transactional/idempotent authorization separately. Test a denied operation.

## Architect — 31. Three-replica topic configuration

```bash
# Requires at least three brokers
kafka-topics.sh --bootstrap-server broker:9093 --command-config admin.properties --create --topic network.flows --partitions 24 --replication-factor 3 --config min.insync.replicas=2 --config unclean.leader.election.enable=false
```

Use acks=all. Loss of two replicas can make writes unavailable; this is a deliberate durability trade-off.

## 32. KRaft server configuration checklist

```properties
# Illustrative broker-only fragment for a static KRaft quorum deployment.
# Controller nodes need their own separate configuration and storage.
process.roles=broker
node.id=101
controller.quorum.voters=1@controller-1:9093,2@controller-2:9093,3@controller-3:9093
controller.listener.names=CONTROLLER
listeners=INTERNAL://:9092
advertised.listeners=INTERNAL://broker-1:9092
listener.security.protocol.map=CONTROLLER:SSL,INTERNAL:SSL
inter.broker.listener.name=INTERNAL
log.dirs=/var/lib/kafka/data
default.replication.factor=3
min.insync.replicas=2
```

Not a complete server.properties: configure TLS keys/trust, authorizer, storage formatting and controller quorum according to the exact Kafka release. Do not mix dynamic quorum and static voter instructions.

## 33. Kafka Connect CDC configuration

```json
{
  "name": "orders-cdc",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres",
    "database.port": "5432",
    "database.user": "cdc",
    "database.password": "${file:/secrets/cdc.properties:password}",
    "database.dbname": "orders",
    "topic.prefix": "shop",
    "plugin.name": "pgoutput",
    "table.include.list": "public.outbox",
    "slot.name": "orders_cdc"
  }
}
```

Install compatible Debezium plugin, enable PostgreSQL logical replication, provision permissions/publication and configure the Connect FileConfigProvider before POST to /connectors. Monitor WAL growth and replication slot lag. This captures raw outbox changes; add the outbox event router transform if desired.

## 34. ClickHouse telemetry sink

```sql
CREATE TABLE flows (
 event_id UUID,
 ts DateTime64(3,'UTC'),
 device LowCardinality(String),
 bytes UInt64
) ENGINE=MergeTree
PARTITION BY toYYYYMM(ts)
ORDER BY (device,ts,event_id);
```

```go
// conn is clickhouse-go/v2 driver.Conn, rows is a bounded slice.
batch,err := conn.PrepareBatch(ctx,"INSERT INTO flows")
if err != nil { return err }
defer batch.Abort()
for _,r := range rows {
    if err := batch.Append(r.ID,r.Timestamp,r.Device,r.Bytes); err != nil { return err }
}
return batch.Send()
```

Commit offsets only after durable success. MergeTree does not enforce unique event IDs. For retries explicitly design deduplication, for example stable insert deduplication tokens with applicable table/settings or a deduplicated serving model. Test crash after insert and before commit.

## 35. Capacity calculation

```text
Ingress: 100,000 records/s * 500 bytes = 50 MB/s
Retention: 3 days
Replication: 3
Raw storage: 50 * 86400 * 3 * 3 MB = 38.88 TB
At 2:1 measured compression: 19.44 TB before overhead/headroom
```

Benchmark partitions per broker and consumer throughput; do not derive partition count solely from record rate.

## 36. Monitoring and troubleshooting

```bash
docker compose exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --under-replicated-partitions
docker compose exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group orders-worker
docker compose logs --tail=100 kafka
```

Illustrative PromQL for an exporter exposing these metrics (verify actual names/labels):

```promql
sum(kafka_consumergroup_lag) by (consumergroup,topic)
```

Alert on backlog age, sustained lag growth, ISR shrinkage, disk saturation and publish latency.

## 37. Kubernetes with Strimzi

Use the operator and CRDs that explicitly support the selected Kafka version and KRaft. Example KafkaNodePool fragment (verify API version against installed CRD):

```yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaNodePool
metadata:
  name: brokers
  labels:
    strimzi.io/cluster: telemetry
spec:
  replicas: 3
  roles: [broker]
  storage:
    type: persistent-claim
    size: 200Gi
    deleteClaim: false
```

Also provision a Kafka resource, controller pool, TLS/authentication, zone-aware placement, resource limits and monitoring. This fragment alone is not a deployable cluster.

## 38. Integration and failure tests

```bash
go test -race ./...
docker compose stop kafka
# Attempt publish; check bounded failure and preserved event ID.
docker compose start kafka
# Restart producer/consumer and verify recovery.
```

Write tests for invalid JSON, duplicate event ID, crash after DB commit, group rebalance, slow storage and broker outage. Single-node tests do not prove replicated availability.

## 39. Regional disaster recovery

```properties
# MirrorMaker 2 dedicated configuration fragment
clusters=primary,secondary
primary.bootstrap.servers=primary:9092
secondary.bootstrap.servers=secondary:9092
primary->secondary.enabled=true
primary->secondary.topics=orders,network.flows
primary->secondary.sync.group.offsets.enabled=true
primary->secondary.emit.checkpoints.enabled=true
```

Supply authentication and internal topic replication settings. Test failover, offset translation, duplicate handling and fencing of old writers. Replication is asynchronous.

## 40. Capstone: network telemetry ingestion

```text
Go collector -> Kafka network.flows -> batch consumer -> ClickHouse
                        |
                        +-> independent audit group
```

Implement 10-second aggregation by event time, stable event IDs, bounded batches, retry/DLQ and monitoring. Measure p95/p99 ingest delay, backlog age, throughput and replay correctness. Simulate a five-minute traffic spike and stop/restart the consumer.

## Cleanup and references

```bash
docker compose down
# Only if you intend to DELETE the local volume:
docker compose down -v
```

- https://kafka.apache.org/quickstart/
- https://kafka.apache.org/documentation/
- https://github.com/twmb/franz-go
- https://strimzi.io/documentation/
- https://debezium.io/documentation/
