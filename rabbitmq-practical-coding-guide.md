# RabbitMQ Practical Coding Guide — Go, CLI and Configuration

Companion to [Kafka and RabbitMQ 100 concepts](kafka-rabbitmq-100-concepts.md). Implementation-first, beginner to architect. Use Go and RabbitMQ 4.x. Full programs are labeled; other snippets belong inside functions with relevant imports and error handling. Examples have not been execution-tested here. Local credentials and single-node settings are not for production.

## 1. Create workspace

Install Go and Docker (or Podman with equivalent commands). Create one main package per executable.

```bash
mkdir rabbit-lab && cd rabbit-lab
go mod init example.com/rabbit-lab
go get github.com/rabbitmq/amqp091-go
mkdir -p cmd/producer cmd/consumer internal
go version
```

## 2. Docker Compose

Save as compose.yaml. Pin a specific image version/digest for reproducible deployment. Ports are bound locally.

```yaml
services:
  rabbit:
    image: rabbitmq:4-management
    hostname: rabbit
    ports:
      - "127.0.0.1:5672:5672"
      - "127.0.0.1:15672:15672"
    environment:
      RABBITMQ_DEFAULT_USER: lab
      RABBITMQ_DEFAULT_PASS: lab-only-password
    volumes:
      - rabbit-data:/var/lib/rabbitmq
      - ./rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf:ro
volumes:
  rabbit-data:
```

## 3. Broker configuration

Save as rabbitmq.conf. These settings are for a local lab.

```ini
listeners.tcp.default = 5672
management.tcp.port = 15672
heartbeat = 30
```

## 4. Start and inspect

Open http://localhost:15672 with lab / lab-only-password. Ready means waiting; unacked means delivered but not yet acknowledged.

```bash
docker compose up -d
docker compose exec rabbit rabbitmq-diagnostics -q ping
export AMQP_URL=amqp://lab:lab-only-password@localhost:5672/
docker compose exec rabbit rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers
```

## 5. Makefile

Save as Makefile. Recipe indentation is a literal tab.

```makefile
.PHONY: up down producer consumer queues test
up:
	docker compose up -d
down:
	docker compose down
producer:
	go run ./cmd/producer
consumer:
	go run ./cmd/consumer
queues:
	docker compose exec rabbit rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers
test:
	go test -race ./...
```

## 6. Complete Go producer

Save as cmd/producer/main.go. Uses durable queue, persistent message and broker confirm. A known queue is declared first; general routing requires mandatory return handling (lesson 20). Fixed ID is for learning; use a unique stable ID per real job.

```go
package main
import (
 "context"
 "fmt"
 "log"
 "os"
 "time"
 amqp "github.com/rabbitmq/amqp091-go"
)
func main() { if err:=run();err!=nil {log.Fatal(err)} }
func run() error {
 conn,err:=amqp.Dial(os.Getenv("AMQP_URL"))
 if err!=nil{return err};defer conn.Close()
 ch,err:=conn.Channel()
 if err!=nil{return err};defer ch.Close()
 q,err:=ch.QueueDeclare("jobs",true,false,false,false,nil)
 if err!=nil{return err}
 if err=ch.Confirm(false);err!=nil{return err}
 ctx,cancel:=context.WithTimeout(context.Background(),5*time.Second)
 defer cancel()
 dc,err:=ch.PublishWithDeferredConfirmWithContext(ctx,"",q.Name,false,false,amqp.Publishing{
  ContentType:"application/json",DeliveryMode:amqp.Persistent,
  MessageId:"job-001",Body:[]byte(`{"task":"report","device":"router-1"}`),
 })
 if err!=nil{return err}
 ok,err:=dc.WaitContext(ctx)
 if err!=nil{return err}
 if !ok{return fmt.Errorf("publish not confirmed")}
 log.Println("broker confirmed")
 return nil
}
```

## 7. Complete Go consumer

Save as cmd/consumer/main.go. Manual ack follows processing. Starter queue has no DLX; invalid JSON is discarded. Replace logging with durable business work before production.

```go
package main
import (
 "encoding/json"
 "fmt"
 "log"
 "os"
 amqp "github.com/rabbitmq/amqp091-go"
)
func main(){if err:=run();err!=nil{log.Fatal(err)}}
func run() error {
 conn,err:=amqp.Dial(os.Getenv("AMQP_URL"))
 if err!=nil{return err};defer conn.Close()
 ch,err:=conn.Channel()
 if err!=nil{return err};defer ch.Close()
 q,err:=ch.QueueDeclare("jobs",true,false,false,false,nil)
 if err!=nil{return err}
 if err=ch.Qos(10,0,false);err!=nil{return err}
 ds,err:=ch.Consume(q.Name,"worker-1",false,false,false,false,nil)
 if err!=nil{return err}
 for d:=range ds {
  if !json.Valid(d.Body){
   if err=d.Nack(false,false);err!=nil{return err};continue
  }
  log.Printf("id=%s redelivered=%t body=%s",d.MessageId,d.Redelivered,d.Body)
  if err=d.Ack(false);err!=nil{return err}
 }
 return fmt.Errorf("delivery stream closed")
}
```

## 8. Run and compile

Export AMQP_URL in both terminals. Run consumer first, producer second. Expected: job logged and queue counts eventually zero. Stop consumer and publish to see Ready increase.

```bash
make consumer
# Another terminal:
make producer
make queues
go build -o producer ./cmd/producer
go build -o consumer ./cmd/consumer
```

## 9. Queue declaration

Durable survives broker restart with persistent messages, appropriate storage and confirms. Redeclaring with incompatible properties closes channel.

```go
q,err:=ch.QueueDeclare("reports",true,false,false,false,nil)
if err!=nil{return err}
log.Println(q.Name)
```

## 10. Message metadata

Use unique job ID for deduplication and correlation ID for tracing.

```go
msg:=amqp.Publishing{
 MessageId:"report-001",CorrelationId:"request-001",
 ContentType:"application/json",DeliveryMode:amqp.Persistent,
 Timestamp:time.Now(),
 Headers:amqp.Table{"schema-version":int32(1),"trace-id":"trace-001"},
 Body:[]byte(`{"device":"router-1"}`),
}
```

## Intermediate routing and processing

## 11. Direct exchange

Exact routing key matches. Publish to orders with order.paid.

```go
if err:=ch.ExchangeDeclare("orders","direct",true,false,false,false,nil);err!=nil{return err}
q,err:=ch.QueueDeclare("billing",true,false,false,false,nil)
if err!=nil{return err}
return ch.QueueBind(q.Name,"order.paid","orders",false,nil)
```

## 12. Fanout exchange

Each bound queue receives a copy. Consumers in the same queue share jobs.

```go
if err:=ch.ExchangeDeclare("events","fanout",true,false,false,false,nil);err!=nil{return err}
for _,name:=range []string{"audit","notifications"}{
 q,err:=ch.QueueDeclare(name,true,false,false,false,nil)
 if err!=nil{return err}
 if err=ch.QueueBind(q.Name,"","events",false,nil);err!=nil{return err}
}
```

## 13. Topic exchange

* matches one word; # zero or more. device.router.critical matches the binding below.

```go
if err:=ch.ExchangeDeclare("telemetry","topic",true,false,false,false,nil);err!=nil{return err}
q,err:=ch.QueueDeclare("critical-alerts",true,false,false,false,nil)
if err!=nil{return err}
return ch.QueueBind(q.Name,"device.*.critical","telemetry",false,nil)
```

## 14. Headers exchange

Route using headers instead of key.

```go
if err:=ch.ExchangeDeclare("rules","headers",true,false,false,false,nil);err!=nil{return err}
q,err:=ch.QueueDeclare("india-alerts",true,false,false,false,nil)
if err!=nil{return err}
return ch.QueueBind(q.Name,"","rules",false,amqp.Table{
 "x-match":"all","region":"india","severity":"high",
})
```

## 15. Prefetch and workers

Run several worker processes; compare prefetch 1, 5, 50 with slow jobs. Separate channel ownership and use bounded concurrency.

```go
if err:=ch.Qos(5,0,false);err!=nil{return err}
```

## 16. Ack, nack, reject

Never acknowledge before durable work. Immediate requeue can cause tight loops; use delayed retry in production.

```go
switch {
case processErr==nil:return d.Ack(false)
case invalidInput:return d.Reject(false)
default:return d.Nack(false,true) // lab only
}
```

## 17. Dead-letter topology

Use fresh queue names. Reject without requeue to send to jobs.dead. Policies are preferable for changeable production DLX settings.

```go
if err:=ch.ExchangeDeclare("jobs.dlx","direct",true,false,false,false,nil);err!=nil{return err}
if _,err:=ch.QueueDeclare("jobs.dead",true,false,false,false,nil);err!=nil{return err}
if err:=ch.QueueBind("jobs.dead","dead","jobs.dlx",false,nil);err!=nil{return err}
_,err:=ch.QueueDeclare("jobs.safe",true,false,false,false,amqp.Table{
 "x-dead-letter-exchange":"jobs.dlx","x-dead-letter-routing-key":"dead",
})
return err
```

## 18. TTL and queue limits

TTL is not a precise timer. Reject-publish requires handling negative confirms.

```go
_,err:=ch.QueueDeclare("temporary-jobs",true,false,false,false,amqp.Table{
 "x-message-ttl":int32(60000),
 "x-max-length":int32(10000),
 "x-overflow":"reject-publish",
})
return err
```

## 19. Delayed retry queue

Assume jobs.safe exists. On transient failure republish with incremented attempt header and stable ID; confirm successful routing before acknowledging original. Cap attempts. Default dead-lettering can lose messages; evaluate quorum at-least-once dead-lettering.

```go
_,err:=ch.QueueDeclare("jobs.retry.30s",true,false,false,false,amqp.Table{
 "x-message-ttl":int32(30000),
 "x-dead-letter-exchange":"",
 "x-dead-letter-routing-key":"jobs.safe",
})
return err
```

## 20. Mandatory publishing and returns

One-shot channel, one in-flight message, buffered notifications. The broker sends return before confirm for unroutable mandatory messages. Close this channel after outcome; production concurrent publishers need correlation and recovery.

```go
if err:=ch.Confirm(false);err!=nil{return err}
returns:=ch.NotifyReturn(make(chan amqp.Return,1))
confirms:=ch.NotifyPublish(make(chan amqp.Confirmation,1))
if err:=ch.PublishWithContext(ctx,"orders","unknown.key",true,false,msg);err!=nil{return err}
select{
case r,ok:=<-returns:
 if !ok{return fmt.Errorf("channel closed")}
 return fmt.Errorf("unroutable: %s",r.ReplyText)
case c,ok:=<-confirms:
 if !ok||!c.Ack{return fmt.Errorf("not confirmed")}
 select{
 case r,ok:=<-returns:
  if !ok{return fmt.Errorf("channel closed")}
  return fmt.Errorf("unroutable: %s",r.ReplyText)
 default:return nil
 }
case <-ctx.Done():return ctx.Err()
}
```

## Advanced reliability and production patterns

## 21. Bounded asynchronous confirms

Use a single channel owner, GetNextPublishSeqNo, NotifyPublish, NotifyReturn and unique MessageId to correlate outcomes. Channel close leaves outstanding outcomes uncertain. Bound memory and test notification ordering.

```text
Input -> pending map (max 100 delivery tags)
      -> publish -> confirm + return tracker
      -> success / unroutable / uncertain
      -> retry same message ID when appropriate
```

## 22. Quorum queue

Replicated queue using majority consensus. Verify replica placement and membership. Single node cannot demonstrate failover.

```go
_,err:=ch.QueueDeclare("critical-jobs",true,false,false,false,amqp.Table{"x-queue-type":"quorum"})
return err
```

## 23. Quorum delivery limit and dead-letter policy

Requires critical-jobs and the DLX topology from lesson 17. Verify supported policy keys for installed version; at-least-once dead-letter transfer may duplicate.

```bash
docker compose exec rabbit rabbitmqctl set_policy --apply-to quorum_queues --priority 10 critical-policy '^critical-jobs$' '{"delivery-limit":5,"dead-letter-exchange":"jobs.dlx","dead-letter-routing-key":"dead","dead-letter-strategy":"at-least-once","overflow":"reject-publish"}'
```

## 24. Single active consumer

Standby consumers take over. Use serial processing, prefetch 1 and deduplication.

```go
_,err:=ch.QueueDeclare("ordered-jobs",true,false,false,false,amqp.Table{"x-single-active-consumer":true})
return err
```

## 25. Request-reply

Client consumes exclusive reply queue and matches correlation ID; server publishes to ReplyTo via default exchange. Timeout does not prove server work failed.

```go
q,err:=ch.QueueDeclare("",false,true,true,false,nil)
if err!=nil{return err}
msg.ReplyTo=q.Name
msg.CorrelationId="request-123"
```

## 26. Reconnect loop

runOnce recreates connection, channels, topology and consumers and returns on connection loss. Add jitter, reset delay after healthy session, classify permanent failures.

```go
delay:=time.Second
for ctx.Err()==nil{
 err:=runOnce(ctx)
 if ctx.Err()!=nil{break}
 log.Printf("session ended: %v",err)
 select{case <-ctx.Done():return ctx.Err();case <-time.After(delay):}
 delay*=2
 if delay>30*time.Second{delay=30*time.Second}
}
return ctx.Err()
```

## 27. Graceful shutdown

On SIGTERM cancel consumption while continuing to drain deliveries; ack only completed work. Set deadline and close channel to requeue unfinished work.

```go
// Call while delivery loop is still draining.
if err:=ch.Cancel("worker-1",false);err!=nil{return err}
// Wait for delivery stream and bounded in-flight work.
// Close channel and connection after deadline.
```

## 28. Transactional deduplication

Create processed_jobs(job_id text PRIMARY KEY) and reports(job_id text PRIMARY KEY, device text). With database/sql and PostgreSQL driver, insert ID and business effect atomically; ack after commit.

```go
func saveReport(ctx context.Context,db *sql.DB,id,device string)error{
 tx,err:=db.BeginTx(ctx,nil)
 if err!=nil{return err};defer tx.Rollback()
 res,err:=tx.ExecContext(ctx,"INSERT INTO processed_jobs(job_id) VALUES($1) ON CONFLICT DO NOTHING",id)
 if err!=nil{return err}
 n,err:=res.RowsAffected()
 if err!=nil{return err}
 if n==1{
  if _,err=tx.ExecContext(ctx,"INSERT INTO reports VALUES($1,$2)",id,device);err!=nil{return err}
 }
 return tx.Commit()
}
```

## 29. Transactional outbox

Write job row and outbox in same transaction. Relay claims rows using bounded lease; confirms and routing success precede marking sent. Crash may duplicate, so preserve IDs.

```sql
CREATE TABLE job_outbox(
 job_id uuid PRIMARY KEY,
 payload jsonb NOT NULL,
 created_at timestamptz NOT NULL DEFAULT now(),
 sent_at timestamptz
);
```

## 30. TLS client

Use amqps URL, trusted CA and hostname verification. Add client cert/key for mutual TLS.

```go
pem,err:=os.ReadFile("ca.pem")
if err!=nil{return err}
roots:=x509.NewCertPool()
if !roots.AppendCertsFromPEM(pem){return fmt.Errorf("invalid CA")}
conn,err:=amqp.DialTLS(os.Getenv("AMQP_URL"),&tls.Config{
 RootCAs:roots,MinVersion:tls.VersionTLS12,
})
if err!=nil{return err}
defer conn.Close()
```

## Architect configuration and operations

## 31. Broker mutual TLS

Provision certificate files and permissions first. Clients must present a certificate. Configure authentication and management/inter-node security separately.

```ini
listeners.tcp = none
listeners.ssl.default = 5671
ssl_options.cacertfile = /etc/rabbitmq/certs/ca.pem
ssl_options.certfile = /etc/rabbitmq/certs/server.pem
ssl_options.keyfile = /etc/rabbitmq/certs/server-key.pem
ssl_options.verify = verify_peer
ssl_options.fail_if_no_peer_cert = true
```

## 32. Vhosts and least privilege

Permissions are configure/write/read. Provision topology separately or grant necessary scoped permissions. Avoid real secrets in shell history.

```bash
docker compose exec rabbit rabbitmqctl add_vhost reports
docker compose exec rabbit rabbitmqctl add_user report-worker 'REPLACE_WITH_SECRET'
docker compose exec rabbit rabbitmqctl set_permissions -p reports report-worker '^jobs[.]safe$' '^$' '^jobs[.]safe$'
```

## 33. Alternate exchange

Unmatched messages route to fallback queue. Alert on fallback traffic.

```go
if err:=ch.ExchangeDeclare("unrouted","fanout",true,false,false,false,nil);err!=nil{return err}
if _,err:=ch.QueueDeclare("unrouted.audit",true,false,false,false,nil);err!=nil{return err}
if err:=ch.QueueBind("unrouted.audit","","unrouted",false,nil);err!=nil{return err}
return ch.ExchangeDeclare("orders.v2","direct",true,false,false,false,amqp.Table{"alternate-exchange":"unrouted"})
```

## 34. Memory and disk alarms

Illustrative settings; size based on memory limits and disk headroom. Use conn.NotifyBlocked with buffered channel and pause intake.

```ini
vm_memory_high_watermark.relative = 0.4
disk_free_limit.absolute = 2GB
```

## 35. Monitoring

Expose Prometheus port 15692 only to trusted monitoring network. Track queue age, ready/unacked, confirms, alarms, redeliveries and missing consumers.

```bash
docker compose exec rabbit rabbitmq-plugins enable rabbitmq_prometheus
docker compose exec rabbit rabbitmq-diagnostics alarms
docker compose exec rabbit rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers
docker compose exec rabbit rabbitmqctl list_connections name state channels
```

## 36. Capacity and backpressure

Bound concurrency and rate-limit intake when dependencies cannot handle traffic.

```text
500 jobs/s * 0.2 seconds/job = 100 concurrent jobs
At 70% utilization: ceil(100 / 0.7) = 143 workers
Benchmark actual service time and resource usage.
```

## 37. Kubernetes operator

Requires compatible RabbitMQ Cluster Operator and CRDs. Add zone placement, TLS, network policy and monitoring. Three pods do not automatically replicate classic queues.

```yaml
apiVersion: rabbitmq.com/v1beta1
kind: RabbitmqCluster
metadata:
  name: jobs
spec:
  replicas: 3
  persistence:
    storage: 100Gi
  resources:
    requests:
      cpu: "1"
      memory: 2Gi
    limits:
      cpu: "2"
      memory: 2Gi
```

## 38. Failure tests

Test unroutable messages, malformed JSON, duplicate IDs, retry exhaustion, crash before ack and broker outage. Multi-node failure requires a multi-node cluster.

```bash
go test -race ./...
docker compose stop rabbit
# Attempt publish; expect failure, never false success.
docker compose start rabbit
# Restart starter programs or test reconnection loop.
make queues
```

## 39. Regional design

Use Federation or Shovel between independent regional clusters. Define transfer guarantees, ownership, fencing, RPO/RTO and duplicate handling; avoid loops.

```text
Primary exchange -> Federation/Shovel -> Secondary exchange/queue
```

## 40. Capstone: GenAI and report worker

Return HTTP 202 + job ID. Separate resource-intensive queues. Implement mandatory confirms, bounded retries, deduplication, status endpoint, graceful shutdown and metrics. Test duplicates and measure p99 completion latency.

```text
HTTP API -> PostgreSQL job + outbox -> RabbitMQ exchange
                                     -> reports queue -> Go report worker
                                     -> embeddings queue -> Python worker
                                     -> retry queues -> DLQ
Workers -> durable results -> API job status
```

## Cleanup

```bash
docker compose down
# Destructive: only when you intend to delete data
docker compose down -v
```

## Official references

- https://www.rabbitmq.com/tutorials
- https://www.rabbitmq.com/docs/confirms
- https://www.rabbitmq.com/docs/dlx
- https://www.rabbitmq.com/docs/quorum-queues
- https://www.rabbitmq.com/docs/monitoring
- https://www.rabbitmq.com/kubernetes/operator/operator-overview
- https://github.com/rabbitmq/amqp091-go
