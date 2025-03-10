> Note: You can refer to the [[distributed cluster](https://github.com/apache/incubator-hugegraph/blob/master/docker/docker-compose-3pd-3store-3server.yml)](https://github.com/apache/incubator-hugegraph/blob/master/docker/docker-compose-3pd-3store-3server.yml) configuration in the Docker-Compose repository for similar setup.

# Prerequisites

- Linux, macOS (Windows environment has not been tested yet)
- Java version ≥ 11
- Maven version ≥ 3.5.0

# Build and Start from Source

1. Clone the master branch of the source code

```Bash
git clone https://github.com/apache/hugegraph.git
```

2. Build in the project root directory

```Bash
cd hugegraph
mvn clean install -DskipTests=true
```

If the build is successful, the build artifacts for PD, Store, and Server modules will be stored in:

- PD: `hugegraph-pd/apache-hugegraph-pd-incubating-1.5.0`
- Store: `hugegraph-store/apache-hugegraph-store-incubating-1.5.0`
- Server: `hugegraph-server/apache-hugegraph-server-incubating-1.5.0`

```Bash
.
├── hugegraph-pd
│  ├── apache-hugegraph-pd-incubating-1.5.0
│  └── apache-hugegraph-pd-incubating-1.5.0.tar.gz
├── hugegraph-server
│  ├── apache-hugegraph-server-incubating-1.5.0
│  └── apache-hugegraph-server-incubating-1.5.0.tar.gz
└─── hugegraph-store
   ├── apache-hugegraph-store-incubating-1.5.0
   └── apache-hugegraph-store-incubating-1.5.0.tar.gz
```

These paths will be used as the working directories when running PD, Store, and Server.

3. Start PD

```Bash
cd hugegraph-pd/apache-hugegraph-pd-incubating-1.5.0
./bin/start-hugegraph-pd.sh
```

If the startup is successful, you can find the following log in `hugegraph-pd/apache-hugegraph-pd-incubating-1.5.0/logs/hugegraph-pd-stdout.log`:

```Plain
2024-04-08 15:15:45 [main] [INFO] o.a.h.p.b.HugePDServer - Started HugePDServer in 3.879 seconds (JVM running for 5.149)
```

4. Start Store

```Bash
cd hugegraph-store/apache-hugegraph-store-incubating-1.5.0
./bin/start-hugegraph-store.sh
```

If the startup is successful, you can find the following log in `hugegraph-store/apache-hugegraph-store-incubating-1.5.0/logs/hugegraph-store-server.log`:

```Plain
2024-04-08 15:16:29 [main] [INFO] o.a.h.s.n.StoreNodeApplication - Started StoreNodeApplication in 4.794 seconds (JVM running for 6.21)
```

5. Start Server

```Bash
cd hugegraph-server/apache-hugegraph-server-incubating-1.5.0
./bin/start-hugegraph.sh -p true
```

Passing `-p true` imports the example graph, as described in:

https://hugegraph.apache.org/docs/quickstart/hugegraph-server/#517-create-an-example-graph-when-startup

Simple verification:

```Bash
> curl http://localhost:8080/graphs
{"graphs":["hugegraph"]}
```

6. Stop Server, Store, and PD

**In order**, execute the following commands in the respective directories:

```Bash
./bin/stop-hugegraph.sh
./bin/stop-hugegraph-store.sh
./bin/stop-hugegraph-pd.sh
```

# Start Using Downloaded tar Packages

Download the PD, Store, and Server tar packages from [[this page](https://github.com/hugegraph/hugegraph/releases/tag/pd-store-tmp)](https://github.com/hugegraph/hugegraph/releases/tag/pd-store-tmp) and extract them. After extraction, you will get the following folders:

- `apache-hugegraph-pd-incubating-1.5.0`
- `apache-hugegraph-store-incubating-1.5.0`
- `apache-hugegraph-server-incubating-1.5.0`

The subsequent process is the same as described above.

# Multi-Node Configuration Reference

- 3 PD nodes
  - Raft ports: 8610, 8611, 8612
  - RPC ports: 8686, 8687, 8688
  - REST ports: 8620, 8621, 8622
- 3 Store nodes
  - Raft ports: 8510, 8511, 8512
  - RPC ports: 8500, 8501, 8502
  - REST ports: 8520, 8521, 8522
- 3 Server nodes (disable auth + use distributed scheduler)
  - REST ports: 8081, 8082, 8083
  - RPC ports: 8091, 8092, 8093
  - Gremlin ports: 8181, 8182, 8183

## Server Configuration

### `hugegraph.properties`

```Properties
backend=hstore
serializer=binary
task.scheduler_type=distributed

# PD service addresses, multiple addresses separated by commas ⚠️ Use the PD RPC ports
pd.peers=127.0.0.1:8686,127.0.0.1:8687,127.0.0.1:8688
```

### `rest-server.properties`

Each server has its own configuration:

```Properties
restserver.url=http://127.0.0.1:8081
gremlinserver.url=http://127.0.0.1:8181
rpc.server_host=127.0.0.1
rpc.server_port=8091
server.id=server-1
server.role=master
...
```

### `gremlin-server.yaml`

```Properties
host: 127.0.0.1
port: 8181
host: 127.0.0.1
port: 8182
host: 127.0.0.1
port: 8183
```

[[Download multi-server.zip](https://github.com/hugegraph/hugegraph/releases/download/pd-store-tmp/multi-server.zip)](https://github.com/hugegraph/hugegraph/releases/download/pd-store-tmp/multi-server.zip) for complete Server node configuration files.

## PD Configuration

Modify `application.yml` for each PD node. Example:

```YAML
pd:
  data-path: ./pd_data
  initial-store-list: 127.0.0.1:8500,127.0.0.1:8501,127.0.0.1:8502
raft:
  address: 127.0.0.1:8610
  peers-list: 127.0.0.1:8610,127.0.0.1:8611,127.0.0.1:8612
```

[[Download multi-pd.zip](https://github.com/hugegraph/hugegraph/releases/download/pd-store-tmp/multi-pd.zip)](https://github.com/hugegraph/hugegraph/releases/download/pd-store-tmp/multi-pd.zip) for full PD node configuration files.

## Store Configuration

Modify `application.yml` for each Store node. Example:

```YAML
pdserver:
  address: 127.0.0.1:8686,127.0.0.1:8687,127.0.0.1:8688
server:
  port: 8520
```

[[Download multi-store.zip](https://github.com/hugegraph/hugegraph/releases/download/pd-store-tmp/multi-store.zip)](https://github.com/hugegraph/hugegraph/releases/download/pd-store-tmp/multi-store.zip) for full Store node configuration files.