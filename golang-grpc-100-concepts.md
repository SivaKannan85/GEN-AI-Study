# Golang gRPC: 100 Concepts from Beginner to Architect

This practical guide teaches gRPC with Go from first principles through production architecture. Every concept contains theory and a concrete protobuf, Go, command, configuration, or architecture example.

> Type and run the examples progressively. Imports and surrounding boilerplate are occasionally omitted so each snippet can focus on one concept.

## How to learn

1. Read the theory.
2. Type the example.
3. Generate, run, and test it.
4. Break one assumption and inspect the failure.
5. Explain the trade-off in your own words.

## Foundations

### 1. gRPC purpose

**Theory:** gRPC is a contract-first RPC framework for typed, efficient service communication. It commonly uses Protocol Buffers and HTTP/2.

**Code example:**

```proto
service Greeter { rpc SayHello(HelloRequest) returns (HelloReply); }
```

### 2. gRPC versus REST

**Theory:** Use gRPC for typed internal APIs, streaming, and polyglot services; REST is often simpler for public browser APIs.

**Code example:**

```go
reply, err := client.SayHello(ctx, &pb.HelloRequest{Name: "Siva"})
```

### 3. RPC lifecycle

**Theory:** A generated client serializes a message, sends it on an HTTP/2 stream, and the generated server dispatches it to your method.

**Code example:**

```text
client -> stub -> protobuf -> HTTP/2 -> handler -> response
```

### 4. Install protoc

**Theory:** The protoc compiler transforms proto contracts into language-specific source code.

**Code example:**

```bash
protoc --version
```

### 5. Install Go plugins

**Theory:** One plugin generates protobuf messages; the other generates gRPC clients and server interfaces.

**Code example:**

```bash
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
```

### 6. Create a module

**Theory:** Go modules define import paths and dependency versions for the service.

**Code example:**

```bash
mkdir grpc-app && cd grpc-app
go mod init example.com/grpc-app
go get google.golang.org/grpc google.golang.org/protobuf
```

### 7. Proto syntax or edition

**Theory:** Proto3 remains common and is used in the gRPC Go quick start; new projects should also evaluate current Protobuf Editions.

**Code example:**

```proto
syntax = "proto3";
```

### 8. Proto package

**Theory:** A proto package prevents contract name collisions across APIs.

**Code example:**

```proto
package user.v1;
```

### 9. Go package option

**Theory:** go_package defines the generated Go import path and package name.

**Code example:**

```proto
option go_package = "example.com/grpc-app/gen/user/v1;userv1";
```

### 10. Generate code

**Theory:** Run both plugins after contract changes; source-relative output keeps generated files near their protos.

**Code example:**

```bash
protoc --go_out=. --go_opt=paths=source_relative --go-grpc_out=. --go-grpc_opt=paths=source_relative api/user/v1/user.proto
```

## Protobuf Design

### 11. Messages

**Theory:** Messages are typed request, response, and domain-transfer structures.

**Code example:**

```proto
message User { string id = 1; string display_name = 2; }
```

### 12. Scalar fields

**Theory:** Choose precise scalar types and meaningful units; avoid ambiguous numeric fields.

**Code example:**

```proto
message Price { int64 amount_micros = 1; string currency = 2; }
```

### 13. Field numbers

**Theory:** Numbers define wire identity. Never reuse a deleted field number with a new meaning.

**Code example:**

```proto
message User { string id = 1; reserved 2; string name = 3; }
```

### 14. Reserved fields

**Theory:** Reserve removed names and numbers so future developers cannot accidentally reuse them.

**Code example:**

```proto
reserved 4, 5; reserved "legacy_email";
```

### 15. Default values

**Theory:** Proto3 scalars have defaults such as empty string and zero, so default does not always mean supplied.

**Code example:**

```go
name := request.GetName() // empty when absent or explicitly empty
```

### 16. Optional presence

**Theory:** Use optional when absent must be distinguished from explicitly set to the default.

**Code example:**

```proto
optional bool active = 2;
```

### 17. Repeated fields

**Theory:** Repeated fields model ordered collections; bound their size in server validation.

**Code example:**

```proto
repeated User users = 1;
```

### 18. Map fields

**Theory:** Maps suit simple lookup data but not entries that need order or independent evolution.

**Code example:**

```proto
map<string, string> labels = 1;
```

### 19. Enums

**Theory:** Start enums with an unspecified zero value and tolerate unknown future numeric values.

**Code example:**

```proto
enum State { STATE_UNSPECIFIED = 0; STATE_ACTIVE = 1; STATE_DISABLED = 2; }
```

### 20. Nested messages

**Theory:** Nest types owned by one parent; use top-level messages when reuse is likely.

**Code example:**

```proto
message Order { message Line { string sku = 1; int32 quantity = 2; } repeated Line lines = 1; }
```

## Advanced Protobuf

### 21. Oneof

**Theory:** Oneof represents mutually exclusive alternatives and generates typed cases in Go.

**Code example:**

```proto
oneof payment { Card card = 1; BankTransfer bank = 2; }
```

### 22. Timestamp

**Theory:** Use the standard timestamp type rather than strings or ad hoc epoch fields.

**Code example:**

```proto
import "google/protobuf/timestamp.proto";
google.protobuf.Timestamp created_at = 1;
```

### 23. Duration

**Theory:** Use the standard duration type for machine-readable time spans.

**Code example:**

```proto
import "google/protobuf/duration.proto";
google.protobuf.Duration timeout = 1;
```

### 24. Field masks

**Theory:** FieldMask identifies requested update or read fields for partial operations.

**Code example:**

```proto
import "google/protobuf/field_mask.proto";
google.protobuf.FieldMask update_mask = 2;
```

### 25. Wrapper and dynamic types

**Theory:** Prefer normal typed fields; use wrappers or Struct only when presence or truly dynamic data requires them.

**Code example:**

```proto
import "google/protobuf/struct.proto";
google.protobuf.Struct attributes = 1;
```

### 26. Pagination

**Theory:** Use bounded page size and opaque continuation tokens for large collections.

**Code example:**

```proto
message ListRequest { int32 page_size = 1; string page_token = 2; }
```

### 27. Resource names

**Theory:** Use stable, documented identifiers and avoid leaking database implementation details.

**Code example:**

```proto
message GetUserRequest { string name = 1; } // users/{user_id}
```

### 28. Idempotency keys

**Theory:** Mutation requests can carry a key so retries do not duplicate side effects.

**Code example:**

```proto
message CreatePaymentRequest { string idempotency_key = 1; int64 amount_cents = 2; }
```

### 29. Comments and documentation

**Theory:** Document semantics, constraints, units, privacy, and retry behavior in the contract.

**Code example:**

```proto
// Maximum 100 items. page_token is opaque.
rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);
```

### 30. Message boundaries

**Theory:** API messages should model contracts rather than mirror database rows; keep payloads bounded.

**Code example:**

```proto
message UserSummary { string id = 1; string display_name = 2; }
```

## Unary RPC

### 31. Define unary service

**Theory:** Unary calls have one request and one response and fit normal query and command operations.

**Code example:**

```proto
service UserService { rpc GetUser(GetUserRequest) returns (GetUserResponse); }
```

### 32. Generated server interface

**Theory:** Embed the unimplemented server to preserve forward compatibility, then implement its methods.

**Code example:**

```go
type server struct { pb.UnimplementedUserServiceServer }
```

### 33. Unary handler

**Theory:** Handlers accept context and request, then return a response or canonical status error.

**Code example:**

```go
func (s *server) GetUser(ctx context.Context, r *pb.GetUserRequest) (*pb.GetUserResponse, error) { return &pb.GetUserResponse{}, nil }
```

### 34. Start server

**Theory:** Create a listener, register implementations, and serve until shutdown.

**Code example:**

```go
lis, _ := net.Listen("tcp", ":50051")
g := grpc.NewServer()
pb.RegisterUserServiceServer(g, &server{})
log.Fatal(g.Serve(lis))
```

### 35. Create client connection

**Theory:** Reuse a long-lived connection; insecure credentials are only for trusted local development.

**Code example:**

```go
conn, err := grpc.NewClient("localhost:50051", grpc.WithTransportCredentials(insecure.NewCredentials()))
```

### 36. Create client stub

**Theory:** Generated clients are lightweight wrappers over the reusable connection.

**Code example:**

```go
client := pb.NewUserServiceClient(conn)
```

### 37. Call unary RPC

**Theory:** Always give calls a deadline that fits the end-to-end latency budget.

**Code example:**

```go
ctx, cancel := context.WithTimeout(context.Background(), time.Second)
defer cancel()
resp, err := client.GetUser(ctx, &pb.GetUserRequest{Id: "u1"})
```

### 38. Validate input

**Theory:** Reject malformed transport input with InvalidArgument before calling business logic.

**Code example:**

```go
if r.GetId() == "" { return nil, status.Error(codes.InvalidArgument, "id is required") }
```

### 39. Thin transport layer

**Theory:** Map protobuf values into domain commands and keep business logic outside generated handlers.

**Code example:**

```go
user, err := s.useCase.Get(ctx, r.GetId())
return toProtoResponse(user), mapError(err)
```

### 40. Graceful stop

**Theory:** Allow active calls to finish, but enforce a maximum wait and fall back to Stop.

**Code example:**

```go
go g.GracefulStop()
select { case <-done: case <-time.After(10*time.Second): g.Stop() }
```

## Streaming

### 41. Server streaming

**Theory:** One request yields multiple ordered responses, useful for events, progress, or large sequential results.

**Code example:**

```proto
rpc WatchOrders(WatchRequest) returns (stream OrderEvent);
```

### 42. Server-stream implementation

**Theory:** Send each message through the generated stream and return on send failure.

**Code example:**

```go
for _, e := range events { if err := stream.Send(e); err != nil { return err } }
return nil
```

### 43. Receive server stream

**Theory:** Receive until io.EOF and handle all other errors.

**Code example:**

```go
for { item, err := stream.Recv(); if errors.Is(err, io.EOF) { break }; if err != nil { return err }; use(item) }
```

### 44. Client streaming

**Theory:** The client sends many messages and receives one final aggregate response.

**Code example:**

```proto
rpc UploadReadings(stream Reading) returns (UploadSummary);
```

### 45. Server receives client stream

**Theory:** Receive until EOF, then send the final response with SendAndClose.

**Code example:**

```go
for { r, err := stream.Recv(); if errors.Is(err, io.EOF) { return stream.SendAndClose(summary) }; if err != nil { return err }; add(r) }
```

### 46. Client sends stream

**Theory:** Send messages and use CloseAndRecv to close the send direction and await the response.

**Code example:**

```go
s, _ := client.UploadReadings(ctx)
for _, r := range readings { _ = s.Send(r) }
summary, err := s.CloseAndRecv()
```

### 47. Bidirectional streaming

**Theory:** Both peers send independently, fitting chat, synchronization, and interactive protocols.

**Code example:**

```proto
rpc Chat(stream ChatMessage) returns (stream ChatMessage);
```

### 48. Coordinate bidirectional loops

**Theory:** Use owned send and receive loops with shared cancellation and a join point.

**Code example:**

```go
group, ctx := errgroup.WithContext(ctx)
group.Go(func() error { return sendLoop(ctx, stream) })
group.Go(func() error { return recvLoop(ctx, stream) })
return group.Wait()
```

### 49. Streaming backpressure

**Theory:** Send and Recv may block. Bound application queues and cancel slow consumers.

**Code example:**

```go
select { case queue <- msg: case <-ctx.Done(): return ctx.Err(); default: return status.Error(codes.ResourceExhausted, "slow consumer") }
```

### 50. Streaming versus pagination

**Theory:** Streaming is efficient for continuous sequences; pagination gives independent retries and simpler resource control.

**Code example:**

```go
resp, err := client.ListUsers(ctx, &pb.ListUsersRequest{PageSize: 100, PageToken: token})
```

## Context Metadata Errors

### 51. Deadlines

**Theory:** A deadline bounds client, network, server, and dependency work; never allow accidental infinite RPCs.

**Code example:**

```go
ctx, cancel := context.WithTimeout(parent, 750*time.Millisecond)
defer cancel()
```

### 52. Cancellation propagation

**Theory:** Pass the RPC context to every downstream operation and stop when Done closes.

**Code example:**

```go
select { case result := <-ch: return result, nil; case <-ctx.Done(): return nil, status.FromContextError(ctx.Err()).Err() }
```

### 53. Outgoing metadata

**Theory:** Attach cross-cutting data such as auth, request IDs, locale, and trace context.

**Code example:**

```go
ctx := metadata.NewOutgoingContext(ctx, metadata.Pairs("authorization", "Bearer "+token))
```

### 54. Incoming metadata

**Theory:** Read and validate metadata at a boundary, usually in an interceptor.

**Code example:**

```go
md, ok := metadata.FromIncomingContext(ctx)
values := md.Get("authorization")
```

### 55. Response headers

**Theory:** Servers can return early metadata such as request IDs using headers.

**Code example:**

```go
_ = grpc.SetHeader(ctx, metadata.Pairs("x-request-id", requestID))
```

### 56. Response trailers

**Theory:** Trailers carry metadata known only after processing, such as diagnostic summaries.

**Code example:**

```go
grpc.SetTrailer(ctx, metadata.Pairs("x-query-cost", "12"))
```

### 57. Canonical codes

**Theory:** Map domain failures to stable codes such as NotFound, InvalidArgument, AlreadyExists, PermissionDenied, or Unavailable.

**Code example:**

```go
return nil, status.Error(codes.NotFound, "user not found")
```

### 58. Client error inspection

**Theory:** Inspect codes with status.FromError instead of matching strings.

**Code example:**

```go
st, ok := status.FromError(err)
if ok && st.Code() == codes.Unavailable { retry() }
```

### 59. Structured details

**Theory:** Attach BadRequest, RetryInfo, or custom protobuf details for machine-readable errors.

**Code example:**

```go
st := status.New(codes.InvalidArgument, "validation failed")
st, _ = st.WithDetails(&errdetails.BadRequest{})
return nil, st.Err()
```

### 60. Domain error mapping

**Theory:** Centralize translation so transport codes remain consistent and internal details stay private.

**Code example:**

```go
func mapError(err error) error { if errors.Is(err, domain.ErrMissing) { return status.Error(codes.NotFound, "not found") }; return status.Error(codes.Internal, "internal error") }
```

## Interceptors and Security

### 61. Unary interceptor

**Theory:** Unary interceptors wrap handlers for recovery, auth, policy, logs, metrics, and traces.

**Code example:**

```go
func logging(ctx context.Context, req any, info *grpc.UnaryServerInfo, h grpc.UnaryHandler) (any, error) { start := time.Now(); resp, err := h(ctx, req); slog.Info("rpc", "method", info.FullMethod, "duration", time.Since(start)); return resp, err }
```

### 62. Stream interceptor

**Theory:** Stream interceptors wrap streaming calls; wrap ServerStream when replacing context.

**Code example:**

```go
func streamAuth(srv any, ss grpc.ServerStream, info *grpc.StreamServerInfo, h grpc.StreamHandler) error { if err := authorize(ss.Context()); err != nil { return err }; return h(srv, ss) }
```

### 63. Interceptor order

**Theory:** Order is behavior: recovery should contain panics, tracing should cover later work, and auth should precede handlers.

**Code example:**

```go
g := grpc.NewServer(grpc.ChainUnaryInterceptor(recovery, tracing, authentication, authorization, logging))
```

### 64. TLS client

**Theory:** TLS encrypts traffic and authenticates the server certificate.

**Code example:**

```go
creds, _ := credentials.NewClientTLSFromFile("ca.pem", "api.example.com")
conn, _ := grpc.NewClient(target, grpc.WithTransportCredentials(creds))
```

### 65. TLS server

**Theory:** Load server certificate and key and install credentials on the server.

**Code example:**

```go
creds, _ := credentials.NewServerTLSFromFile("server.crt", "server.key")
g := grpc.NewServer(grpc.Creds(creds))
```

### 66. Mutual TLS

**Theory:** mTLS also validates client certificates, providing workload identity at transport level.

**Code example:**

```go
cfg := &tls.Config{Certificates: []tls.Certificate{cert}, ClientCAs: pool, ClientAuth: tls.RequireAndVerifyClientCert}
g := grpc.NewServer(grpc.Creds(credentials.NewTLS(cfg)))
```

### 67. Per-RPC credentials

**Theory:** Call credentials attach tokens and should require secure transport.

**Code example:**

```go
conn, _ := grpc.NewClient(target, grpc.WithTransportCredentials(tlsCreds), grpc.WithPerRPCCredentials(tokenCreds))
```

### 68. Authentication

**Theory:** Verify credentials in an interceptor and place a safe principal in context.

**Code example:**

```go
claims, err := verifier.Verify(token)
if err != nil { return nil, status.Error(codes.Unauthenticated, "invalid credentials") }
```

### 69. Authorization

**Theory:** Check whether the authenticated principal may invoke the method on the resource.

**Code example:**

```go
if !policy.Allowed(principal, info.FullMethod, resource) { return nil, status.Error(codes.PermissionDenied, "denied") }
```

### 70. Limits and rate control

**Theory:** Bound message size, concurrent work, streams, and tenant request rate to resist overload.

**Code example:**

```go
g := grpc.NewServer(grpc.MaxRecvMsgSize(4<<20), grpc.MaxConcurrentStreams(1024))
```

## Testing and Tooling

### 71. Direct handler test

**Theory:** Call a unary method with fake dependencies for fast domain and mapping tests.

**Code example:**

```go
got, err := srv.GetUser(context.Background(), &pb.GetUserRequest{Id: "1"})
if err != nil || got.GetUser().GetId() != "1" { t.Fatal(got, err) }
```

### 72. Bufconn test

**Theory:** bufconn exercises real serialization and interceptors without opening a network port.

**Code example:**

```go
lis := bufconn.Listen(1<<20)
g := grpc.NewServer()
go g.Serve(lis)
```

### 73. Status assertions

**Theory:** Assert canonical codes and details rather than fragile messages.

**Code example:**

```go
st := status.Convert(err)
if st.Code() != codes.InvalidArgument { t.Fatalf("code=%v", st.Code()) }
```

### 74. Streaming tests

**Theory:** Test sequences, EOF, cancellation, slow readers, and partial failure through an in-memory server.

**Code example:**

```go
stream, _ := client.WatchOrders(ctx, req)
first, err := stream.Recv()
if err != nil { t.Fatal(err) }
```

### 75. Small mock seams

**Theory:** Mock application-owned interfaces, not the entire generated surface unless interaction itself matters.

**Code example:**

```go
type UserReader interface { GetUser(context.Context, *pb.GetUserRequest, ...grpc.CallOption) (*pb.GetUserResponse, error) }
```

### 76. Reflection

**Theory:** Reflection supports grpcurl and discovery; restrict it on public or sensitive production endpoints.

**Code example:**

```go
reflection.Register(g)
```

### 77. grpcurl

**Theory:** grpcurl lists reflected services and invokes methods from the command line.

**Code example:**

```bash
grpcurl -plaintext localhost:50051 list
grpcurl -plaintext -d '{"id":"u1"}' localhost:50051 user.v1.UserService/GetUser
```

### 78. Proto linting

**Theory:** Buf lint enforces naming, packaging, and style before generation.

**Code example:**

```yaml
version: v2
lint:
  use: [STANDARD]
```

### 79. Breaking checks

**Theory:** Compare contracts against main so incompatible wire and API changes fail CI.

**Code example:**

```bash
buf breaking --against '.git#branch=main'
```

### 80. Reproducible generation

**Theory:** Pin plugin versions and provide one Makefile target for local and CI generation.

**Code example:**

```makefile
.PHONY: generate
generate:
	protoc --go_out=. --go_opt=paths=source_relative --go-grpc_out=. --go-grpc_opt=paths=source_relative $$(find api -name '*.proto')
```

## Reliability and Discovery

### 81. Connection reuse

**Theory:** One ClientConn multiplexes calls over HTTP/2 and manages connectivity; do not dial per request.

**Code example:**

```go
type Clients struct { User pb.UserServiceClient; conn *grpc.ClientConn }
```

### 82. DNS resolver

**Theory:** Use a resolver target so gRPC can discover multiple backend addresses.

**Code example:**

```go
conn, _ := grpc.NewClient("dns:///user-service:50051", grpc.WithTransportCredentials(creds))
```

### 83. Round-robin balancing

**Theory:** Configure round_robin to distribute calls across ready resolved endpoints.

**Code example:**

```go
cfg := `{"loadBalancingConfig":[{"round_robin":{}}]}`
conn, _ := grpc.NewClient(target, grpc.WithDefaultServiceConfig(cfg), grpc.WithTransportCredentials(creds))
```

### 84. Retry policy

**Theory:** Retry idempotent calls only on transient codes, with bounded attempts and backoff inside the deadline.

**Code example:**

```go
cfg := `{"methodConfig":[{"name":[{"service":"user.v1.UserService"}],"retryPolicy":{"MaxAttempts":3,"InitialBackoff":"0.1s","MaxBackoff":"1s","BackoffMultiplier":2,"RetryableStatusCodes":["UNAVAILABLE"]}}]}`
```

### 85. Wait for ready

**Theory:** WaitForReady queues until a backend is ready or the deadline expires; fail fast when immediate feedback is preferable.

**Code example:**

```go
resp, err := client.GetUser(ctx, req, grpc.WaitForReady(true))
```

### 86. Keepalive

**Theory:** HTTP/2 PING detects broken connections, but aggressive settings waste resources and may be rejected.

**Code example:**

```go
p := keepalive.ClientParameters{Time: 30*time.Second, Timeout: 10*time.Second, PermitWithoutStream: false}
```

### 87. Health service

**Theory:** Register the standard health API and update status during startup, dependency failure, and shutdown.

**Code example:**

```go
hs := health.NewServer()
healthpb.RegisterHealthServer(g, hs)
hs.SetServingStatus("user.v1.UserService", healthpb.HealthCheckResponse_SERVING)
```

### 88. Client health checking

**Theory:** Service config can make supported clients watch health and avoid unhealthy endpoints.

**Code example:**

```go
cfg := `{"healthCheckConfig":{"serviceName":"user.v1.UserService"},"loadBalancingConfig":[{"round_robin":{}}]}`
```

### 89. Idempotent mutations

**Theory:** Store an idempotency key and result atomically so duplicate attempts return the original outcome.

**Code example:**

```go
result, existed := repository.GetOrCreate(ctx, request.GetIdempotencyKey(), createPayment)
```

### 90. Overload protection

**Theory:** Combine deadlines, concurrency limits, bounded queues, shedding, retry budgets, and circuit breaking.

**Code example:**

```go
if !limit.TryAcquire(1) { return nil, status.Error(codes.ResourceExhausted, "overloaded") }
defer limit.Release(1)
```

## Observability Performance Architecture

### 91. Structured RPC logs

**Theory:** Log method, code, duration, request ID, and safe identity fields; never log credentials or sensitive payloads.

**Code example:**

```go
slog.Info("rpc", "method", info.FullMethod, "code", status.Code(err), "duration_ms", time.Since(start).Milliseconds())
```

### 92. Metrics

**Theory:** Measure rate, status, latency, active streams, payload size, and saturation with bounded label cardinality.

**Code example:**

```go
latency.WithLabelValues(info.FullMethod, status.Code(err).String()).Observe(time.Since(start).Seconds())
```

### 93. Tracing

**Theory:** OpenTelemetry gRPC stats handlers propagate trace context and create client/server spans.

**Code example:**

```go
g := grpc.NewServer(grpc.StatsHandler(otelgrpc.NewServerHandler()))
```

### 94. Correlation IDs

**Theory:** Create or accept a request ID, return it in headers, and include it in logs.

**Code example:**

```go
_ = grpc.SetHeader(ctx, metadata.Pairs("x-request-id", requestID))
```

### 95. Channelz

**Theory:** Channelz exposes channels, subchannels, sockets, and connectivity for transport debugging.

**Code example:**

```go
channelzservice.RegisterChannelzServiceToServer(g)
```

### 96. Profiling

**Theory:** Use pprof to investigate CPU, heap, goroutines, mutex, and blocking under representative load.

**Code example:**

```go
go http.ListenAndServe("127.0.0.1:6060", nil) // import net/http/pprof
```

### 97. Benchmarking

**Theory:** Measure realistic payloads, concurrency, latency percentiles, throughput, allocations, and saturation.

**Code example:**

```go
func BenchmarkGetUser(b *testing.B) { for i := 0; i < b.N; i++ { _, _ = client.GetUser(context.Background(), req) } }
```

### 98. Layered architecture

**Theory:** Keep protobuf at transport boundaries and map to domain/use-case models to control coupling.

**Code example:**

```go
command := fromProto(req)
result, err := useCase.Execute(ctx, command)
return toProto(result), mapError(err)
```

### 99. Kubernetes deployment

**Theory:** Expose an HTTP/2 port, integrate health, drain before termination, and verify ingress supports gRPC.

**Code example:**

```yaml
ports:
  - name: grpc
    containerPort: 50051
terminationGracePeriodSeconds: 30
```

### 100. Production architecture checklist

**Theory:** An expert design covers contracts, compatibility, identity, authorization, deadlines, limits, retries, health, telemetry, capacity, rollout, and recovery.

**Code example:**

```go
type Readiness struct { Compatibility, Security, Deadlines, Limits, Health, Telemetry, LoadTest, Rollback bool }
```

## Capstone project

Build an order platform with unary and streaming APIs, mTLS and token authentication, validation, structured errors, interceptors, standard health, reflection in development, Buf compatibility checks, bufconn integration tests, retries for safe reads, idempotent writes, OpenTelemetry, metrics, Channelz, graceful shutdown, and Kubernetes canary deployment.

## Recommended structure

```text
grpc-platform/
├── api/order/v1/order.proto
├── gen/order/v1/*.pb.go
├── cmd/server/main.go
├── cmd/client/main.go
├── internal/transport/grpc/
├── internal/service/
├── internal/domain/
├── internal/auth/
├── internal/observability/
├── deploy/kubernetes/
├── buf.yaml
├── go.mod
└── Makefile
```

## Official references

- https://grpc.io/docs/languages/go/quickstart/
- https://grpc.io/docs/languages/go/basics/
- https://grpc.io/docs/guides/
- https://grpc.io/docs/languages/go/generated-code/
- https://protobuf.dev/programming-guides/
- https://protobuf.dev/reference/go/

The official Protocol Buffers documentation encourages new projects to evaluate Editions, while the official gRPC Go quick start and many existing systems use proto3. Learn proto3 thoroughly, then choose based on toolchain and compatibility policy.
