# Kafka and RabbitMQ: 100 Concepts from Beginner to Architect

A practical Go-oriented study guide. Each concept includes theory and an example or experiment. Examples are illustrative unless explicitly presented as full programs. The labs use local single-node brokers, not production configurations. Code has not been executed in this environment.

## Study method

Read the theory, perform the example, deliberately introduce a failure, then explain the trade-off aloud. Learn concepts 1–25 before Lab A and 51–65 before Lab B.

## Contents

- Messaging foundations: 1–10
- Kafka fundamentals: 11–25
- Kafka advanced: 26–40
- Kafka production architecture: 41–50
- RabbitMQ fundamentals: 51–65
- RabbitMQ advanced: 66–80
- RabbitMQ production architecture: 81–90
- Architect design and interview scenarios: 91–100

## Messaging foundations

### 1. Event-driven architecture

**Theory:** Services react to facts instead of synchronously calling every dependent service.

**Example / practice:** OrderCreated -> inventory, billing, analytics; each owns its processing.

### 2. Message broker

**Theory:** A broker accepts messages and makes them available to recipients, decoupling lifetimes.

**Example / practice:** Stop a worker, publish a job, restart the worker and observe delivery.

### 3. Event versus command

**Theory:** An event states a past fact; a command requests an action and usually has an intended handler.

**Example / practice:** OrderPlaced versus SendInvoice; avoid treating an event as a guaranteed command.

### 4. Synchronous versus asynchronous

**Theory:** HTTP/gRPC returns a direct response; asynchronous messaging shifts completion to another time.

**Example / practice:** POST /jobs returns 202 and job ID; GET /jobs/id reports status.

### 5. Producer and consumer

**Theory:** Producers serialize and send; consumers deserialize and execute work.

**Example / practice:** Collector emits flow records; aggregator writes analytics.

### 6. Queue versus retained log

**Theory:** A work queue removes acknowledged work; a retained log lets independent readers replay records.

**Example / practice:** RabbitMQ jobs queue versus Kafka telemetry topic; RabbitMQ Streams are a retained-log exception.

### 7. Publish-subscribe

**Theory:** Multiple independent subscriptions receive the same event; workers within a subscription share work.

**Example / practice:** Kafka groups billing and analytics; RabbitMQ separate queues bound to an exchange.

### 8. Delivery guarantees

**Theory:** At-most-once risks loss; at-least-once risks duplicates; exactly-once has a defined transactional scope.

**Example / practice:** Crash between database commit and acknowledgment; verify duplicate handling.

### 9. Message envelope

**Theory:** Include stable event ID, type, schema version, occurrence time and trace context.

**Example / practice:** {"id":"e1","type":"flow.received","version":1,"data":{"bytes":1000}}

### 10. Backpressure

**Theory:** Limit outstanding work when downstream capacity is lower than incoming traffic.

**Example / practice:** Bound worker concurrency to 20; monitor backlog rather than allocating unlimited goroutines.


## Kafka fundamentals

### 11. Kafka mental model

**Theory:** Kafka stores ordered append-only partition logs; consumers maintain positions independently of retention.

**Example / practice:** Publish A,B,C; two groups can read all three independently.

### 12. KRaft

**Theory:** Kafka 4.x uses a metadata quorum rather than ZooKeeper; brokers serve records and controllers coordinate metadata.

**Example / practice:** Local combined broker/controller is convenient but not high availability; production uses an odd controller quorum.

### 13. Broker

**Theory:** A broker hosts partitions, handles client requests and replicates data.

**Example / practice:** Inspect brokers and partition assignments using kafka-topics.sh --describe.

### 14. Topic

**Theory:** A named logical stream groups related records.

**Example / practice:** Create network.flows rather than a topic for every device.

### 15. Partition

**Theory:** A shard of a topic provides ordering and parallelism.

**Example / practice:** Create three partitions; inspect which receives each keyed record.

### 16. Offset

**Theory:** A monotonically increasing position within a partition, not a global event ID.

**Example / practice:** Partition 0 offset 12 and partition 1 offset 12 identify different records.

### 17. Record key

**Theory:** A stable key helps route related records to the same partition under a consistent partitioner.

**Example / practice:** Use router ID for per-router ordering; adding partitions may change key placement.

### 18. Producer

**Theory:** A producer sends serialized records to partition leaders.

**Example / practice:** Use kafka.Writer with a hash balancer in Lab A.

### 19. Consumer

**Theory:** A consumer fetches records from brokers, rather than receiving destructive queue deliveries.

**Example / practice:** Use FetchMessage in Lab A and print partition and offset.

### 20. Consumer group

**Theory:** A group shares partitions among members; separate groups each read the topic independently.

**Example / practice:** Run two consumers with group analytics, then another with group audit.

### 21. Group assignment

**Theory:** In a conventional consumer group, one partition is assigned to at most one active member at a time.

**Example / practice:** Three partitions and five consumers leave at least two idle.

### 22. Committed offset

**Theory:** A group stores the next position to read after restart.

**Example / practice:** Process successfully, then CommitMessages; never commit past failed work in the same partition.

### 23. Offset reset

**Theory:** Earliest/latest applies when no valid committed offset exists; it does not automatically rewind an established group.

**Example / practice:** Start a new group with earliest to replay retained records.

### 24. Retention

**Theory:** Time and size policies remove old log segments independently of consumption.

**Example / practice:** retention.ms=86400000; do not assume slow consumers can recover after expiry.

### 25. Replication

**Theory:** Partition leaders accept writes and followers replicate; replicas are not extra consumer-group shards.

**Example / practice:** Production starting point: replication factor 3 across failure domains; local lab uses 1.


## Kafka advanced

### 26. ISR

**Theory:** In-sync replicas are followers sufficiently caught up with the leader.

**Example / practice:** Check ISR in topic describe; investigate sustained ISR shrinkage.

### 27. Producer acks

**Theory:** acks=all waits for the current ISR under configured minimum ISR; acks=1 waits for leader; acks=0 has no broker acknowledgment.

**Example / practice:** Use RequireAll in Go and min.insync.replicas=2 with RF=3 in production.

### 28. Minimum ISR

**Theory:** With all acknowledgments, writes fail when ISR is below the threshold, trading availability for durability.

**Example / practice:** Stop two replicas in a three-replica test and observe rejected writes.

### 29. Idempotent producer

**Theory:** Supported clients use producer IDs and sequence numbers to suppress retry duplicates within the protocol scope.

**Example / practice:** Java enable.idempotence=true; verify equivalent support in chosen Go client, e.g. franz-go.

### 30. Transactions

**Theory:** Kafka transactions can atomically publish to multiple partitions and commit consumed offsets within Kafka.

**Example / practice:** Use a transactional client and read_committed consumers for consume-transform-produce; not atomic with external SQL.

### 31. Ordering

**Theory:** Kafka guarantees log order per partition, not across partitions; application concurrency can reorder effects.

**Example / practice:** Key updates by customer ID and process each partition sequentially.

### 32. Rebalancing

**Theory:** Membership or partition changes trigger reassignment; cooperative assignment can reduce disruption.

**Example / practice:** Restart a member and measure lag and rebalance duration; do not assume zero interruption.

### 33. Consumer lag

**Theory:** End offset minus committed position is a backlog indicator, not necessarily exact unprocessed business events.

**Example / practice:** Inspect kafka-consumer-groups.sh --describe and track age as well as count.

### 34. Batching

**Theory:** Batching amortizes request overhead at a latency cost.

**Example / practice:** Go kafka.Writer BatchSize and BatchTimeout; benchmark p99 and throughput.

### 35. Compression

**Theory:** Batch compression saves network and disk at CPU cost.

**Example / practice:** Compare gzip, snappy, lz4 and zstd where supported using representative payloads.

### 36. Log compaction

**Theory:** Kafka can retain the latest value for each key eventually; it is not immediate deduplication.

**Example / practice:** cleanup.policy=compact; publish device1=up then device1=down.

### 37. Tombstone

**Theory:** A keyed record with null value signals deletion in a compacted topic.

**Example / practice:** Publish key device1 with nil Value; deletion visibility depends on compaction and retention.

### 38. Schema evolution

**Theory:** Producers and consumers must agree on serialization and compatible changes.

**Example / practice:** Add an optional protobuf field with a new tag; never reuse removed tags.

### 39. Schema registry

**Theory:** A registry manages schema versions and compatibility; it is separate from core Kafka.

**Example / practice:** Enforce backward compatibility in CI before publishing a new event version.

### 40. Kafka Connect

**Theory:** Connect manages source and sink connector tasks and offsets.

**Example / practice:** CDC source -> orders topic -> analytical sink; verify connector delivery semantics.


## Kafka production architecture

### 41. Stream processing

**Theory:** Stateful processing transforms and aggregates continuous events, often with local state and changelogs.

**Example / practice:** Use Kafka Streams (Java) or Flink for per-router rolling traffic totals.

### 42. Event time and windows

**Theory:** Event time reflects occurrence, processing time reflects execution; watermarks or grace rules handle lateness.

**Example / practice:** Aggregate 10-second flow buckets with a 30-second lateness policy.

### 43. Retry and dead-letter topics

**Theory:** Kafka does not automatically provide a generic per-record retry queue; applications define retry and quarantine policies.

**Example / practice:** flows.retry and flows.dlq with original topic, partition, offset, error and event ID.

### 44. Hot partitions

**Theory:** Skewed keys can overload one partition even if total cluster capacity is ample.

**Example / practice:** Measure bytes per partition; shard a hot tenant only if ordering requirements permit.

### 45. Capacity planning

**Theory:** Estimate ingress, retention, replication, compression and headroom before sizing.

**Example / practice:** 10 MB/s * 86400 * 3 days * RF3 = 7.776 TB before compression and overhead.

### 46. Security

**Theory:** Use TLS, SASL or mutual TLS, and ACLs to restrict topic and group operations.

**Example / practice:** Give analytics read on network.flows and its own group only.

### 47. Monitoring

**Theory:** Track lag, oldest event age, under-replicated partitions, disk, request latency, errors and throughput.

**Example / practice:** Alert on sustained lag growth and low disk rather than one noisy sample.

### 48. Disaster recovery

**Theory:** Replicate to another cluster with MirrorMaker 2 or equivalent; failover includes offset and producer fencing decisions.

**Example / practice:** Test regional failure; measure RPO/RTO and duplicate events after cutover.

### 49. Kubernetes deployment

**Theory:** Stateful brokers require persistent volumes, stable identities, placement and safe rolling upgrades.

**Example / practice:** Use a supported operator such as Strimzi; distribute replicas across zones.

### 50. Kafka troubleshooting

**Theory:** Separate producer, broker and consumer bottlenecks with evidence.

**Example / practice:** If lag rises, compare input/output rate, inspect partition skew, downstream latency, group rebalances and ISR.


## RabbitMQ fundamentals

### 51. RabbitMQ mental model

**Theory:** RabbitMQ routes publications through exchanges to queues; consumers receive deliveries and acknowledge work.

**Example / practice:** Publish a job, observe ready count, consume and acknowledge it.

### 52. AMQP 0-9-1

**Theory:** The protocol defines connections, channels, exchanges, queues, bindings and delivery operations.

**Example / practice:** Use github.com/rabbitmq/amqp091-go in Lab B.

### 53. Connection

**Theory:** A TCP connection is relatively expensive; reuse it across multiple logical channels.

**Example / practice:** Open one long-lived connection per service instance, reconnect with backoff.

### 54. Channel

**Theory:** A channel multiplexes AMQP operations on a connection; channel errors may close it independently.

**Example / practice:** Use separate publishing and consuming channels; avoid unsafe concurrent channel use.

### 55. Queue

**Theory:** A queue stores routed messages until acknowledged, expired, or removed by configured policy.

**Example / practice:** Declare jobs as durable and consume with manual acknowledgments.

### 56. Exchange

**Theory:** An exchange routes messages using its type and bindings; it is not itself a storage queue.

**Example / practice:** Declare orders exchange, then bind billing.jobs.

### 57. Binding

**Theory:** A binding connects an exchange to a queue using routing criteria.

**Example / practice:** Bind billing.jobs to orders with order.created.

### 58. Direct exchange

**Theory:** Routes using exact routing-key matching.

**Example / practice:** order.created matches order.created, not order.updated.

### 59. Fanout exchange

**Theory:** Copies a publication to every bound queue regardless of routing key.

**Example / practice:** Bind audit and notifications queues to an events fanout exchange.

### 60. Topic exchange

**Theory:** Matches dot-separated words; * matches one word, # matches zero or more words.

**Example / practice:** Bind telemetry.*.critical; matches telemetry.router.critical.

### 61. Headers exchange

**Theory:** Routes using message headers rather than routing-key patterns.

**Example / practice:** Use x-match=all with region=india and severity=high.

### 62. Default exchange

**Theory:** A built-in direct exchange with empty name routes to queues using queue name as key.

**Example / practice:** Publish to exchange empty string, routing key jobs.

### 63. Consumer acknowledgments

**Theory:** Manual acknowledgments confirm processing to the broker; unacknowledged deliveries can be redelivered.

**Example / practice:** Call d.Ack(false) only after durable side effects.

### 64. Publisher confirms

**Theory:** Confirms tell publishers the broker accepted responsibility, not that a consumer processed the work.

**Example / practice:** Enable Confirm mode and wait for positive confirmation in Lab B.

### 65. Durable queues and persistent messages

**Theory:** Both help survival across restart; publisher confirms and appropriate queue replication are still needed.

**Example / practice:** QueueDeclare durable=true; DeliveryMode=amqp.Persistent.


## RabbitMQ advanced

### 66. Prefetch

**Theory:** Limits unacknowledged deliveries to a consumer, controlling fairness and memory.

**Example / practice:** ch.Qos(10,0,false); tune against worker speed.

### 67. Ack versus nack versus reject

**Theory:** Ack completes; nack/reject can requeue or discard/dead-letter; nack supports multiple deliveries.

**Example / practice:** d.Nack(false,false) for an invalid job with configured DLX.

### 68. Redelivery

**Theory:** A disconnected worker's unacknowledged deliveries may return; duplicates are normal.

**Example / practice:** Kill a worker before ack and restart; use message ID for deduplication.

### 69. Dead-letter exchange

**Theory:** A DLX receives messages rejected without requeue, expired or affected by certain queue limits/policies.

**Example / practice:** Configure a policy for jobs to route to jobs.dlx; verify a bound DLQ exists.

### 70. Message TTL

**Theory:** Limits how long a message may remain queued; it is not a precise scheduling timer.

**Example / practice:** x-message-ttl=30000 on a retry queue; expired messages dead-letter if configured.

### 71. Queue TTL

**Theory:** Deletes unused queues after configured inactivity; differs from message TTL.

**Example / practice:** x-expires=600000 on a temporary queue.

### 72. Delayed retries

**Theory:** A retry queue with TTL and DLX can return failed jobs after a delay; cap attempts.

**Example / practice:** Use 5s, 30s, 5m queues, then quarantine; avoid infinite requeue loops.

### 73. Poison messages

**Theory:** Repeatedly failing messages consume capacity; distinguish invalid input from transient errors.

**Example / practice:** Reject malformed JSON; limit transient retries; inspect quorum delivery-limit settings.

### 74. Mandatory publishing

**Theory:** Unroutable mandatory publications are returned to publisher; a confirm alone does not prove routing.

**Example / practice:** Set mandatory=true and handle NotifyReturn; correlate with message ID and confirmation.

### 75. Alternate exchange

**Theory:** An exchange can route otherwise unroutable messages to a fallback exchange.

**Example / practice:** Route unmatched orders to an audit queue via an alternate exchange.

### 76. Quorum queues

**Theory:** Replicated durable queues use Raft and require a majority for progress.

**Example / practice:** Declare x-queue-type=quorum; deploy three replicas across failure domains.

### 77. Classic queues

**Theory:** Non-replicated classic queues can suit disposable or low-criticality work; classic mirroring was removed in RabbitMQ 4.x.

**Example / practice:** Choose classic for ephemeral work where loss is explicitly tolerated.

### 78. RabbitMQ Streams

**Theory:** Append-only retained messages with independent consumer offsets; use a stream client for replay-oriented workloads.

**Example / practice:** Compare a stream of device events with a destructive jobs queue.

### 79. Single active consumer

**Theory:** Only one consumer is active for a queue while others stand by; supports sequential work when processing is also serial.

**Example / practice:** x-single-active-consumer=true; still handle redeliveries.

### 80. Priority and ordering

**Theory:** Priority, multiple consumers and redelivery can alter processing order; support varies by queue type/version.

**Example / practice:** Use separate urgent and normal queues for predictable isolation; verify priority features in deployed version.


## RabbitMQ production architecture

### 81. Virtual hosts

**Theory:** Vhosts isolate logical broker resources and permissions, not physical capacity.

**Example / practice:** Separate /dev and /prod; use per-service credentials.

### 82. TLS and permissions

**Theory:** Encrypt connections and restrict configure/write/read permissions by resource patterns.

**Example / practice:** Use amqps and narrowly scoped user permissions, not guest credentials.

### 83. Heartbeats

**Theory:** Detect broken connections within negotiated intervals; not a replacement for application timeouts.

**Example / practice:** Configure heartbeat and monitor missed-heartbeat disconnects.

### 84. Automatic recovery

**Theory:** Reconnect, recreate channels, restore topology and resume consumers; uncertain publishes may need retry.

**Example / practice:** Use exponential backoff with jitter; Go amqp091-go requires application-managed recovery.

### 85. Memory and disk alarms

**Theory:** Resource alarms may block publishers to prevent broker exhaustion.

**Example / practice:** Observe blocked connection notifications and avoid infinite buffering in producer.

### 86. Queue sizing

**Theory:** Bound message age, depth and bytes; backlog growth indicates a rate mismatch.

**Example / practice:** At 500 jobs/s in and 400/s out, backlog grows 100/s; choose overflow behavior deliberately.

### 87. Monitoring

**Theory:** Observe ready/unacked counts, oldest job age, ingress/ack rate, confirms, resource alarms and replica health.

**Example / practice:** Use Prometheus plugin and alert on sustained queue-age SLO breach.

### 88. Cluster and federation

**Theory:** Cluster nodes form one logical broker deployment; federation/shovel bridge separate deployments with distinct guarantees.

**Example / practice:** Use independent regional clusters for WAN links; test duplicates and outage behavior.

### 89. Kubernetes deployment

**Theory:** Use persistent storage and supported RabbitMQ Cluster Operator; avoid treating queues as stateless.

**Example / practice:** Three replicas plus anti-affinity and disruption budgets; verify quorum before maintenance.

### 90. RabbitMQ troubleshooting

**Theory:** Check routing, connections, channel errors, consumer speed and broker resource alarms.

**Example / practice:** Ready rising means insufficient processing; unacked rising suggests stuck/slow workers; returned publishes indicate routing failure.


## Architect design and interview scenarios

### 91. Kafka versus RabbitMQ

**Theory:** Choose retained history and independent replay for Kafka; flexible job routing and acknowledgments for RabbitMQ; Streams overlap.

**Example / practice:** Telemetry ingestion vs email task queue; benchmark requirements rather than claiming universal speed winner.

### 92. Transactional outbox

**Theory:** Persist business update and outbox record in one database transaction; a relay publishes later.

**Example / practice:** UPDATE orders and INSERT outbox in one SQL transaction; relay retries with stable event ID.

### 93. Idempotent consumer

**Theory:** Deduplicate with a unique event ID and transactionally apply state changes when possible.

**Example / practice:** INSERT INTO processed_events ... ON CONFLICT DO NOTHING; only apply effect if insert succeeds.

### 94. Saga

**Theory:** Coordinate distributed business steps with events and compensating actions; not a distributed rollback.

**Example / practice:** Reserve stock -> charge -> ship; refund/release if later step fails.

### 95. CQRS

**Theory:** Separate command-side writes from read models maintained by events.

**Example / practice:** Orders service writes PostgreSQL; Kafka consumer maintains dashboard projection.

### 96. Network observability

**Theory:** Use high-volume replayable telemetry with bounded ingestion and analytical storage.

**Example / practice:** Go collector -> Kafka -> batch consumer -> ClickHouse -> dashboard; commit after durable insert and deduplicate.

### 97. GenAI job pipeline

**Theory:** Use job queues for bounded expensive inference and retained events for audit/replay.

**Example / practice:** RabbitMQ embedding jobs -> Python worker -> vector store; Kafka job.completed -> audit/metrics.

### 98. Failure testing

**Theory:** Inject process crashes, broker loss, duplicates and downstream slowness to validate guarantees.

**Example / practice:** Crash after database commit before ack; assert exactly one business effect, not exactly one delivery.

### 99. Contract and load testing

**Theory:** Test compatibility, latency, throughput, recovery and correctness with realistic payloads.

**Example / practice:** Run container integration tests and benchmark peak rate, p99, lag and recovery duration.

### 100. Architecture decision record

**Theory:** Document workload, ordering, durability, replay, routing, RPO/RTO, operational costs and alternatives.

**Example / practice:** Choose Kafka for flows and RabbitMQ for background jobs only if two systems justify their operational overhead.


## Lab A — Kafka with Go

Install Go and Docker (or use Podman with equivalent commands). For this local exercise we use a pinned Kafka version, not a claim that it is the newest. Run the Go programs on the host, not inside another container.

```bash
docker run -d --name kafka -p 127.0.0.1:9092:9092 apache/kafka:4.0.2
docker logs kafka
# Once ready:
docker exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --create --topic network.flows --partitions 3 --replication-factor 1
docker exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic network.flows
mkdir messaging-lab && cd messaging-lab
go mod init example.com/messaging-lab
go get github.com/segmentio/kafka-go github.com/rabbitmq/amqp091-go
mkdir -p cmd/kafka-producer cmd/kafka-consumer cmd/rabbit-producer cmd/rabbit-consumer
```

Save as `cmd/kafka-producer/main.go`:

```go
package main

import (
    "context"
    "log"
    "time"
    "github.com/segmentio/kafka-go"
)

func main() {
    w := &kafka.Writer{
        Addr: kafka.TCP("localhost:9092"),
        Topic: "network.flows",
        Balancer: &kafka.Hash{},
        RequiredAcks: kafka.RequireAll,
        BatchTimeout: 10*time.Millisecond,
    }
    defer w.Close()
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()
    err := w.WriteMessages(ctx, kafka.Message{
        Key: []byte("router-1"),
        Value: []byte(`{"id":"flow-1","bytes":1500}`),
    })
    if err != nil { log.Fatal(err) }
    log.Println("published")
}
```

Save as `cmd/kafka-consumer/main.go`:

```go
package main

import (
    "context"
    "log"
    "os"
    "os/signal"
    "github.com/segmentio/kafka-go"
)

func main() {
    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt)
    defer stop()
    r := kafka.NewReader(kafka.ReaderConfig{
        Brokers: []string{"localhost:9092"},
        Topic: "network.flows", GroupID: "analytics",
        StartOffset: kafka.FirstOffset,
    })
    defer r.Close()
    for {
        m, err := r.FetchMessage(ctx)
        if err != nil { if ctx.Err()==nil { log.Print(err) }; return }
        // Replace logging with a durable, idempotent database operation.
        log.Printf("partition=%d offset=%d payload=%s", m.Partition,m.Offset,m.Value)
        if err := r.CommitMessages(ctx,m); err != nil { log.Print(err); return }
    }
}
```

```bash
go run ./cmd/kafka-consumer
# Another terminal:
go run ./cmd/kafka-producer
docker exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group analytics
docker exec kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic network.flows --from-beginning
```

Expected: the consumer prints the payload and its partition/offset; after committing, lag should settle to zero in a quiet topic. Change group ID to audit and observe replay. Do not commit a later offset while earlier work in that partition has failed. RequireAll alone does not configure producer idempotence or cross-system exactly-once.

## Lab B — RabbitMQ with Go

```bash
docker run -d --name rabbit -p 127.0.0.1:5672:5672 -p 127.0.0.1:15672:15672 rabbitmq:4-management
docker exec rabbit rabbitmq-diagnostics -q ping
```

Open http://localhost:15672 (guest/guest for local development only). Pin an exact image version or digest for reproducible deployments.

Save as `cmd/rabbit-producer/main.go`:

```go
package main

import (
    "context"
    "log"
    "time"
    amqp "github.com/rabbitmq/amqp091-go"
)

func check(err error) { if err != nil { log.Fatal(err) } }
func main() {
    conn, err := amqp.Dial("amqp://guest:guest@localhost:5672/")
    check(err); defer conn.Close()
    ch, err := conn.Channel()
    check(err); defer ch.Close()
    q, err := ch.QueueDeclare("jobs",true,false,false,false,nil)
    check(err)
    check(ch.Confirm(false))
    confirms := ch.NotifyPublish(make(chan amqp.Confirmation,1))
    returns := ch.NotifyReturn(make(chan amqp.Return,1))
    ctx,cancel := context.WithTimeout(context.Background(),5*time.Second)
    defer cancel()
    check(ch.PublishWithContext(ctx,"",q.Name,true,false,amqp.Publishing{
        ContentType:"application/json", DeliveryMode:amqp.Persistent,
        MessageId:"job-1", Body:[]byte(`{"task":"embed","document":"doc-1"}`),
    }))
    select {
    case ret := <-returns:
        log.Fatalf("unroutable: %s",ret.ReplyText)
    case c,ok := <-confirms:
        if !ok || !c.Ack { log.Fatal("publish not confirmed") }
        // For a single in-flight message, check returns already dispatched.
        // Production publishers must track returns and confirms per message.
        select {
        case ret := <-returns: log.Fatalf("unroutable: %s",ret.ReplyText)
        default: log.Println("broker confirmed")
        }
    case <-ctx.Done(): log.Fatal("publish outcome uncertain")
    }
}
```

Save as `cmd/rabbit-consumer/main.go`:

```go
package main

import (
    "encoding/json"
    "log"
    amqp "github.com/rabbitmq/amqp091-go"
)

func check(err error) { if err != nil { log.Fatal(err) } }
func main() {
    conn,err := amqp.Dial("amqp://guest:guest@localhost:5672/")
    check(err); defer conn.Close()
    ch,err := conn.Channel()
    check(err); defer ch.Close()
    q,err := ch.QueueDeclare("jobs",true,false,false,false,nil)
    check(err)
    check(ch.Qos(10,0,false))
    deliveries,err := ch.Consume(q.Name,"",false,false,false,false,nil)
    check(err)
    for d := range deliveries {
        if !json.Valid(d.Body) {
            // Without a DLX, this discards invalid input.
            check(d.Nack(false,false))
            continue
        }
        // Replace logging with durable, idempotent processing.
        log.Printf("job=%s body=%s",d.MessageId,d.Body)
        check(d.Ack(false))
    }
}
```

```bash
go run ./cmd/rabbit-consumer
# Another terminal:
go run ./cmd/rabbit-producer
docker exec rabbit rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers
```

Expected: one job is delivered, and ready/unacknowledged counts settle at zero. Stop the consumer, publish a job, check ready count, then restart. To exercise redelivery, temporarily sleep before Ack and stop the worker during the sleep. Production needs graceful shutdown, reconnect, retry budgets and idempotent side effects. The one-shot confirm example is not a general-purpose concurrent return/confirm tracker.

### Retry topology experiment

```go
// Fragment: ch is an open AMQP channel; check handles errors.
// Use fresh names, since queue declaration arguments must match existing ones.
check(ch.ExchangeDeclare("jobs.dlx","direct",true,false,false,false,nil))
_,err := ch.QueueDeclare("jobs.dead",true,false,false,false,nil)
check(err)
check(ch.QueueBind("jobs.dead","dead","jobs.dlx",false,nil))
_,err = ch.QueueDeclare("jobs.safe",true,false,false,false,amqp.Table{
    "x-dead-letter-exchange":"jobs.dlx",
    "x-dead-letter-routing-key":"dead",
})
check(err)
```

Publish to jobs.safe and reject without requeue. Inspect jobs.dead. For production use broker policies where possible and evaluate quorum at-least-once dead-lettering if transfer durability is required.

## Production pattern: transactional consumer

```sql
CREATE TABLE processed_events (
    event_id text PRIMARY KEY,
    processed_at timestamptz NOT NULL DEFAULT now()
);
```

```text
BEGIN
INSERT event_id ON CONFLICT DO NOTHING
if row inserted:
    apply business database changes in same transaction
COMMIT
ack RabbitMQ delivery / commit Kafka offset
```

A failed commit must not be acknowledged. External effects such as sending email require their own idempotency keys or an outbox; a SQL transaction cannot undo an external API call.

## Quick comparison

| Dimension | Kafka | RabbitMQ (ordinary queues) |
|---|---|---|
| Storage | Retained partition log | Pending/unacknowledged messages |
| Replay | Offset reset while retained | Not after acknowledgment by default |
| Routing | Topic and partition key | Exchanges and bindings |
| Parallelism | Partitions per group | Competing consumers per queue |
| Completion | Offset commit | Delivery acknowledgment |
| HA | Replication, ISR and controllers | Quorum queues and Raft |
| Best starting use | Telemetry, CDC, event history | Background jobs, flexible routing |
| Retry | Application retry topics or policies | DLX, TTL, application retry policies |

## Architect interview drill

1. How do you prevent double billing after a consumer crash? Use stable IDs, transactional deduplication and an outbox or provider idempotency for external payments.
2. Why is Kafka lag increasing despite idle consumers? Check partition count, skew, assignment and downstream blocking before scaling.
3. Can a publisher confirm guarantee processing? No; it confirms broker-side acceptance, not consumer business success. Also handle unroutable returns.
4. How do you guarantee ordering for one customer? Route consistently by key, serialize processing for that key, account for retries and repartitioning.
5. How do you recover after a region fails? Define RPO/RTO, replication, failover ownership, replay checkpoints, fencing and deduplication.
6. Why not use both brokers everywhere? Operational overhead, monitoring, security and on-call expertise are costs; choose based on workload.
7. How do you handle poison messages? Bound retries, quarantine with context, alert and provide a controlled replay process.
8. How do you design for 100k events/sec? Measure bytes/sec, partition distribution, downstream write capacity, retention, replication and headroom; load-test failure conditions too.

## Suggested capstone

Build a Go telemetry producer, Kafka ingestion consumer and ClickHouse batch sink; add RabbitMQ jobs for report generation or embedding. Use a stable event ID, separate groups for analytics and audit, bounded queues, retry/DLQ policy, metrics and graceful shutdown. Test duplicate delivery, consumer termination, broker interruption, slow storage and replay. Record p95/p99 processing latency, backlog age, recovery duration and any data loss.

## Cleanup

```bash
docker rm -f kafka rabbit
```

This destroys the lab containers and their container-local data. Do not run against production containers.

## Official references

- [Apache Kafka quickstart](https://kafka.apache.org/quickstart/)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [kafka-go](https://github.com/segmentio/kafka-go)
- [RabbitMQ Go tutorials](https://www.rabbitmq.com/tutorials)
- [RabbitMQ publisher confirms](https://www.rabbitmq.com/tutorials/tutorial-seven-go)
- [RabbitMQ quorum queues](https://www.rabbitmq.com/docs/quorum-queues)
- [RabbitMQ publishers](https://www.rabbitmq.com/docs/publishers)
- [amqp091-go](https://github.com/rabbitmq/amqp091-go)
