# DDS Go Client - AI Assistant Guide

## Project Overview

This repository contains a **DDS (Data Distribution Service) Go client** for Juniper network devices. The client connects to Juniper routers/switches using gRPC and the Juniper JET (Junos Extension Toolkit) APIs, subscribes to device telemetry topics, and publishes the data to Apache Kafka for downstream processing.

### Key Purpose
- Connect to Juniper network devices via gRPC
- Authenticate using JET authentication API
- Subscribe to DDS topics for real-time network telemetry
- Transform and publish data to Kafka topics in JSON format

### Technology Stack
- **Language**: Go 1.16
- **Communication**: gRPC with optional TLS
- **Data Format**: Protocol Buffers (protobuf)
- **Message Broker**: Apache Kafka (via Confluent Go client)
- **Target Platform**: Juniper Junos devices with JET support

---

## Repository Structure

```
dds-go-client/
├── bin/                          # Protocol buffer compiler binaries
│   ├── protoc-gen-go             # Go protobuf code generator
│   └── protoc-gen-go-grpc        # Go gRPC code generator
├── pkg/                          # Go module dependencies (vendor/cache)
│   └── mod/                      # Downloaded Go modules
├── src/
│   ├── jet_client/               # Main application
│   │   ├── main.go               # Entry point (166 lines)
│   │   ├── go.mod                # Module definition
│   │   └── go.sum                # Dependency checksums
│   └── proto/                    # Protocol buffer definitions
│       ├── 1/                    # Proto v1 definitions (.proto files)
│       └── 2/                    # Proto v2 generated Go code (.pb.go)
│           ├── auth_service/     # Authentication service
│           │   ├── jnx_authentication_service.pb.go
│           │   ├── jnx_authentication_service_grpc.pb.go
│           │   ├── jnx_common_base_types.pb.go
│           │   └── jnx_common_addr_types.pb.go
│           └── dds_service/      # DDS service
│               ├── jnx_dds_service.pb.go
│               ├── jnx_dds_service_grpc.pb.go
│               └── jnx_dds_types.pb.go
└── CLAUDE.md                     # This file
```

### Important Directories

- **`src/jet_client/`**: Contains the main application code
- **`src/proto/1/`**: Original `.proto` files (source definitions)
- **`src/proto/2/`**: Generated Go code from proto files
- **`bin/`**: Pre-built protobuf compiler binaries for generating Go code

---

## Main Application Architecture

### Entry Point: `src/jet_client/main.go`

The application follows a straightforward flow:

1. **Parse Command-Line Flags**
   - Server address, TLS settings, credentials, topics, Kafka broker

2. **Establish gRPC Connection**
   - Optional TLS with certificate validation
   - Connection blocking until established

3. **Authenticate to Juniper Device**
   - Uses `auth.AuthenticationClient`
   - Calls `Login()` with username/password/clientId

4. **Subscribe to DDS Topics**
   - Creates `dds.DDSClient`
   - Calls `TopicSubscribe()` with continuous sync mode
   - Receives streaming data from device

5. **Publish to Kafka**
   - Asynchronous Kafka producer
   - JSON marshaling of received objects
   - Delivery reports handled in goroutine

### Key Functions

#### `main()` (lines 84-166)
- Initializes gRPC connection with optional TLS
- Authenticates using JET auth API
- Enters infinite loop to maintain DDS subscription
- Handles connection timeout and automatic reconnection

#### `publish_stream()` (lines 34-82)
- Creates Kafka producer with async delivery
- Receives DDS messages from gRPC stream
- Marshals objects to JSON
- Publishes to Kafka topic
- Monitors delivery reports in background goroutine

---

## Configuration & Command-Line Flags

All configuration is done via command-line flags (no config file):

| Flag | Default | Description |
|------|---------|-------------|
| `-server_addr` | `b1-re:32767` | gRPC server address (device:port) |
| `-tls` | `false` | Enable TLS for gRPC connection |
| `-ca_file` | `b1-re.pem` | CA certificate file for TLS |
| `-server_host_override` | `b1-re` | Server name in certificate |
| `-user` | `lab` | Juniper device username |
| `-passwordd` | `lab123` | Juniper device password (note: typo in flag name) |
| `-client_id` | `42` | Unique client ID for session |
| `-sub_topic` | `/Root/Type/net::juniper::rtnh::Nexthop` | DDS topic to subscribe to |
| `-kafka_brokers` | `b1-re` | Kafka broker address |
| `-kafka_topic` | `test_topic` | Kafka topic for publishing |

**Note**: There's a typo in the password flag (`-passwordd` instead of `-password`)

---

## Dependencies

### Go Modules (from `src/jet_client/go.mod`)

```go
require (
    github.com/confluentinc/confluent-kafka-go v1.7.0
    google.golang.org/grpc v1.39.0
    gopkg.in/confluentinc/confluent-kafka-go.v1 v1.7.0
    labnet.com/proto v0.0.0-00010101000000-000000000000
)

replace labnet.com/proto => ../proto
```

### Key Dependencies
- **`google.golang.org/grpc`**: gRPC framework
- **`confluent-kafka-go`**: Kafka client (requires librdkafka)
- **`labnet.com/proto`**: Local proto module (replaced path)

### External Requirements
- **librdkafka**: Native C library required by confluent-kafka-go
- **Protocol buffer compiler**: Already provided in `bin/` directory

---

## Protocol Buffers

### Proto Versions

The repository contains two versions of proto definitions:

1. **Version 1** (`src/proto/1/`): Source `.proto` files
   - `authentication_service.proto`
   - Various JET service definitions (BGP, RIB, interfaces, etc.)
   - Includes DDS service definitions

2. **Version 2** (`src/proto/2/`): Generated Go code (`.pb.go`, `_grpc.pb.go`)
   - Auto-generated from proto files
   - Contains both message types and gRPC service stubs

### Key Services Used

1. **Authentication Service** (`auth_service/`)
   - `Login()`: Authenticates user and establishes session
   - Returns status code and session info

2. **DDS Service** (`dds_service/`)
   - `TopicSubscribe()`: Subscribes to telemetry topics
   - `TopicListGet()`: Lists available topics (currently commented out)
   - Returns streaming data with continuous sync

### License
Proto files are licensed under Apache License 2.0 (Copyright 2018-2019, Juniper Networks)

---

## Development Workflows

### Building the Application

```bash
cd src/jet_client
go build -o jet_client main.go
```

The binary will be created as `jet_client` in the current directory.

### Running the Application

Basic run with defaults:
```bash
./jet_client
```

Custom configuration:
```bash
./jet_client \
  -server_addr "router.example.com:32767" \
  -tls=true \
  -ca_file "/path/to/ca.pem" \
  -user "myuser" \
  -passwordd "mypassword" \
  -sub_topic "/Root/Type/net::juniper::rtnh::Nexthop" \
  -kafka_brokers "kafka.example.com:9092" \
  -kafka_topic "network_telemetry"
```

### Regenerating Proto Files

If proto definitions change in `src/proto/1/`:

```bash
cd src/proto/2
../../bin/protoc-gen-go --go_out=. --go_opt=paths=source_relative \
  --go-grpc_out=. --go-grpc_opt=paths=source_relative \
  ../1/*.proto
```

### Installing Dependencies

```bash
cd src/jet_client
go mod download
go mod tidy
```

**Note**: Installing confluent-kafka-go requires librdkafka development libraries:
- Ubuntu/Debian: `apt-get install librdkafka-dev`
- RHEL/CentOS: `yum install librdkafka-devel`
- macOS: `brew install librdkafka`

---

## Code Conventions & Patterns

### Style Guidelines

1. **Go Standard Conventions**
   - Follow standard Go formatting (use `gofmt`)
   - CamelCase for exported identifiers
   - snake_case for unexported identifiers

2. **Error Handling**
   - Fatal errors use `log.Fatalf()` (exits immediately)
   - Connection errors trigger reconnection loop
   - No explicit recovery mechanisms

3. **Concurrency**
   - Kafka delivery reports handled in background goroutine
   - Stream reading is blocking
   - Context with timeout for gRPC calls (60 seconds)

4. **Naming Conventions**
   - Proto files: `jnx_<service>_service.proto`
   - Generated Go files: `jnx_<service>_service.pb.go`
   - gRPC stubs: `jnx_<service>_service_grpc.pb.go`

### Code Patterns

#### gRPC Connection Pattern
```go
var opts []grpc.DialOption
if *tls {
    creds, err := credentials.NewClientTLSFromFile(*caFile, *serverHostOverride)
    if err != nil {
        log.Fatalf("Failed to create TLS credentials %v", err)
    }
    opts = append(opts, grpc.WithTransportCredentials(creds))
} else {
    opts = append(opts, grpc.WithInsecure())
}
opts = append(opts, grpc.WithBlock())
conn, err := grpc.Dial(*serverAddr, opts...)
```

#### Streaming Data Reception
```go
for {
    msg, err := topic_stream.Recv()
    if err != nil {
        log.Fatalf("Something bad happened %v", err)
    }
    entry := msg.Objects
    for _, e := range entry {
        out_entry, _ := json.Marshal(e)
        // Process entry
    }
}
```

#### Kafka Publishing Pattern
```go
p, err := kafka.NewProducer(&kafka.ConfigMap{"bootstrap.servers": *kafkaBrokers})
go func() {
    for e := range p.Events() {
        switch ev := e.(type) {
        case *kafka.Message:
            if ev.TopicPartition.Error != nil {
                fmt.Printf("Delivery failed: %v\n", ev.TopicPartition)
            }
        }
    }
}()
p.Produce(&kafka.Message{
    TopicPartition: kafka.TopicPartition{Topic: &topic, Partition: kafka.PartitionAny},
    Value:          []byte(data),
}, nil)
```

---

## Common Issues & Solutions

### Issue 1: Password Flag Typo
**Problem**: Password flag is `-passwordd` (with double 'd')
**Solution**: Either use `-passwordd` or fix the typo in line 27 of main.go

### Issue 2: librdkafka Not Found
**Problem**: `confluent-kafka-go` requires native librdkafka library
**Solution**: Install librdkafka development packages (see "Installing Dependencies")

### Issue 3: Connection Timeout
**Problem**: Infinite loop doesn't handle connection failures gracefully
**Solution**: The code already has timeout handling (60s) and automatic reconnection

### Issue 4: Proto Module Path
**Problem**: `labnet.com/proto` doesn't exist as a real module
**Solution**: The `replace` directive in go.mod points to `../proto` (local path)

### Issue 5: TLS Certificate Issues
**Problem**: Certificate validation failures
**Solution**: Ensure `-server_host_override` matches certificate CN/SAN

---

## Testing & Debugging

### Manual Testing

1. **Test Authentication Only**
   - Comment out the infinite loop (lines 127-140)
   - Run to verify authentication succeeds

2. **Test Topic Subscription**
   - Add debug prints in `publish_stream()` before line 72
   - Verify messages are received from DDS

3. **Test Kafka Publishing**
   - Monitor Kafka consumer: `kafka-console-consumer --topic test_topic`
   - Verify JSON messages appear

### Debug Logging

Add debug output at key points:
```go
log.Printf("Received %d objects", len(msg.Objects))
log.Printf("Publishing to Kafka: %s", string(out_entry))
```

### Common Debug Points
- Line 119: Authentication status
- Line 66: DDS stream errors
- Line 48: Kafka delivery failures
- Line 136: Topic subscription errors

---

## Security Considerations

### Credentials
- Passwords are passed as command-line flags (visible in process list)
- **Recommendation**: Use environment variables or config files for sensitive data
- Consider using Juniper's token-based authentication

### TLS Configuration
- TLS is optional (defaults to insecure)
- Certificate validation is performed when TLS is enabled
- **Recommendation**: Always use TLS in production

### Network Security
- gRPC port 32767 is the default JET API port
- Kafka communication is unencrypted by default
- **Recommendation**: Use Kafka TLS and SASL for production

---

## AI Assistant Guidelines

### When Modifying Code

1. **Maintain Compatibility**
   - Don't break existing proto definitions
   - Preserve command-line flag interface
   - Keep backward compatibility with Go 1.16+

2. **Follow Existing Patterns**
   - Use `log.Fatalf()` for fatal errors
   - Use flag package for configuration
   - Keep stream processing in `publish_stream()`

3. **Testing Requirements**
   - Test with actual Juniper device when possible
   - Verify Kafka connectivity
   - Check TLS certificate handling

### When Adding Features

1. **New DDS Topics**
   - Add new subscription topics to flag or config
   - Consider topic filtering/routing
   - Document topic format in this file

2. **Additional Services**
   - Explore other proto services (BGP, RIB, interfaces)
   - Follow same pattern: authenticate → connect → stream → publish

3. **Enhanced Error Handling**
   - Implement exponential backoff for reconnection
   - Add metrics/monitoring
   - Consider circuit breaker pattern

### When Debugging

1. **Check Connection Issues**
   - Verify device is reachable on port 32767
   - Check firewall rules
   - Validate TLS certificates

2. **Verify Data Flow**
   - Enable verbose logging
   - Check Kafka consumer group offsets
   - Monitor memory usage (streaming data can accumulate)

3. **Proto Issues**
   - Ensure proto files match device version
   - Regenerate Go code if proto files updated
   - Check for version mismatches

---

## Future Enhancements

### Potential Improvements

1. **Configuration Management**
   - Add YAML/JSON config file support
   - Environment variable support
   - Multiple topic subscriptions

2. **Reliability**
   - Implement exponential backoff
   - Add health check endpoint
   - Graceful shutdown handling

3. **Observability**
   - Add Prometheus metrics
   - Structured logging (JSON logs)
   - Distributed tracing support

4. **Security**
   - OAuth/OIDC authentication
   - Secrets management integration
   - mTLS support

5. **Performance**
   - Batch Kafka publishing
   - Compression for Kafka messages
   - Connection pooling

---

## References

### Juniper Documentation
- [Junos Extension Toolkit (JET)](https://www.juniper.net/documentation/us/en/software/junos/jet/index.html)
- [JET DDS Overview](https://www.juniper.net/documentation/us/en/software/junos/jet/topics/concept/jet-dds-overview.html)

### Technology Documentation
- [gRPC Go Quick Start](https://grpc.io/docs/languages/go/quickstart/)
- [Protocol Buffers Go Tutorial](https://developers.google.com/protocol-buffers/docs/gotutorial)
- [Confluent Kafka Go Client](https://docs.confluent.io/kafka-clients/go/current/overview.html)

### Repository Information
- **Last Updated**: 2025-11-25
- **Git Branch**: `claude/claude-md-mif3g4r1gvg0bg3z-01Edqxnf21oL8xnAUmy85PVD`
- **Recent Commits**: "Updated for labs", "initial commit"

---

## Quick Reference

### File Locations
- Main application: `src/jet_client/main.go:1`
- Authentication: `src/jet_client/main.go:109`
- DDS subscription: `src/jet_client/main.go:134`
- Kafka publishing: `src/jet_client/main.go:73`
- Proto definitions: `src/proto/1/`
- Generated Go code: `src/proto/2/`

### Important Line Numbers
- Flag definitions: `main.go:21-32`
- gRPC connection: `main.go:86-103`
- Authentication: `main.go:106-121`
- DDS client setup: `main.go:122-140`
- Kafka producer: `main.go:35-40`
- Stream processing: `main.go:64-78`

### Command Examples
```bash
# Build
cd src/jet_client && go build

# Run with defaults (lab environment)
./jet_client

# Run with production settings
./jet_client -server_addr prod-router:32767 -tls=true \
  -ca_file /etc/ssl/ca.pem -user admin -passwordd <secret> \
  -kafka_brokers kafka-prod:9092 -kafka_topic telemetry

# Check dependencies
go mod verify && go mod tidy
```
