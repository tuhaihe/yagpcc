# yagpcc

**yagpcc** (Yet Another Greenplum Command Center) is a diagnostic and monitoring agent for [Greenplum](https://greenplum.org/) clusters. It collects query and session telemetry from the database (via the **yagp-hooks-collector** extension), aggregates it across Master and Segment hosts, and exposes it over gRPC for real-time and historical use.

## Features

- Collects query and session telemetry from the database (via the **yagp-hooks-collector** extension).
- Aggregates it across Master and Segment hosts.
- Exposes it over gRPC for real-time and historical use.
- Provides an HTTP CSV export API mirroring the gRPC GetGPInfo service for easy scripting and spreadsheet integration.
- **Web UI** — a browser-based Command Center for monitoring sessions, queries, cluster health, and managing resources (terminate sessions/queries, move queries between resource groups).

## Documentation

| Document | Description |
|----------|-------------|
| [**Service architecture**](docs/service-architecture.md) | Services, roles, interfaces (UDS, TCP, libpq, HTTP), data flow, and default listen ports. |
| [Architecture overview](docs/architecture.md) | High-level design and system diagram (with Mermaid). |
| [API description](docs/API.md) | gRPC API reference (GetGPInfo, ActionService), CSV HTTP API, messages, and metrics. |
| [Per-process resource statistics](docs/proc-stats-flow.md) | Procfs (`GetPidProcStat`) data flow per running query and proposed master-only 5/15/30-minute top-style averages (per-session and cluster-wide rollup). |
| [**Performance tuning**](docs/performance-tuning.md) | Memory limits (`GOMEMLIMIT`), config knobs (procfs, segment pull, stored queries, aggregation), Prometheus metrics reference, and pprof profiling guide. |

## Building

**Prerequisites:**
- Go 1.25+ (see `go.mod`).
- protoc compiler (see https://protobuf.dev/installation/ `apt install -y protobuf-compiler`)
- protoc-gen-go, use https://protobuf.dev/reference/go/go-generated/ `go install google.golang.org/protobuf/cmd/protoc-gen-go@latest`
- protoc-gen-go-grpc, use `go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest`
- Node.js 18+ and npm (only needed for building the web UI)

Build the binary (generates protos and outputs to `devbin/yagpcc`):

```bash
make build
```

Build with the web UI embedded:

```bash
make build-all
```

Or build the UI separately and then the Go binary:

```bash
make build-ui    # builds web/ → copies dist to internal/httpui/dist
make build       # compiles Go binary with embedded UI assets
```

Or build without regenerating protos:

```bash
go build -o devbin/yagpcc ./cmd/server
```

The binary is produced at `devbin/yagpcc`.

## Configuration

The application reads **`yagpcc.yaml`** from the current working directory by default. A valid config file is required to run. Use `--config-path` to specify a different directory.

Config files differ by role:

- **Master** — runs on the Greenplum master host: connects to the cluster, pulls data from segments, and exposes the aggregated gRPC API. Requires `role: master` and `master_connection` (and typically `segment_pull_rate_sec`, `segment_pull_threads`).
- **Segment** — runs on each segment host: collects local metrics and serves them to the master. Requires `role: segment` and `listen_port`.

Example configs are in **`cmd/server/`**:

| File | Role | Use as |
|------|------|--------|
| `cmd/server/yagpcc_master.yaml` | master | Template for master node: set `master_connection.addrs`, `master_connection.password`, and optionally `sslrootcert`. |
| `cmd/server/yagpcc_segment.yaml` | segment | Template for segment nodes. |

Copy or adapt the right file to `yagpcc.yaml` in the directory from which you will run the binary, or use `--config-path` to point to its location (see [Running](#running)).

Minimal structure:

**Master** (`yagpcc.yaml`):

```yaml
role: master
listen_port: 1432
segment_pull_rate_sec: 3
segment_pull_threads: 2
master_connection:
  addrs:
    - host1:6432
    - host2:6432
  sslmode: allow
  password: "your_password"
app:
  logging:
    level: debug
```

**Segment** (`yagpcc.yaml`):

```yaml
role: segment
listen_port: 1432
app:
  logging:
    level: debug
```

Adjust `listen_port`, logging, and other options as needed (see `internal/config/config.go` for full options).

### Web UI

To enable the web UI, add `ui_port` to the **master** config:

```yaml
ui_port: 1441
```

The UI is disabled by default (`ui_port: 0`). When enabled, the web UI binds to `[::1]:1441` (loopback). Use an SSH tunnel to access it remotely (see [Deployment](#5-access-the-web-ui)).

## Deployment

A typical deployment runs one **master** instance on the coordinator host and one **segment** instance on each segment host.

### 1. Build the binary

On your build machine:

```bash
make build-all
```

This produces `devbin/yagpcc` with the Web UI embedded.

### 2. Prepare config files

**Master config** — save as `yagpcc.yaml` in your working directory (e.g. `~/gpcc/`):

```yaml
role: master
listen_port: 1432
segment_pull_rate_sec: 3
segment_pull_threads: 2
ui_port: 1441
master_connection:
  addrs:
    - cdw:5432        # coordinator database host:port
    - scdw:5432       # standby coordinator (failover)
  sslmode: allow
  sslrootcert: allCAs.pem
  password: "your_db_password"
app:
  logging:
    level: debug
    file: server.log
```

> **Note:** `master_connection.addrs` lists your **database** endpoints (typically the coordinator and standby).
> The port is usually **5432** (direct) or **6432** (PgBouncer) — verify with:
> ```bash
> psql -h cdw -p 5432 -U gpadmin -d postgres -c "SELECT 1"
> ```

**Segment config** — save as `yagpcc_segment.yaml`:

```yaml
role: segment
listen_port: 1432
app:
  logging:
    level: debug
    file: server.log
```

### 3. Distribute to all hosts

Create the working directory and copy the binary plus configs to every host:

```bash
# Create working directory on all hosts
gpssh -f /path/to/seghosts 'mkdir -p ~/gpcc'

# Copy binary to all hosts
gpscp -f /path/to/seghosts devbin/yagpcc =:/home/gpadmin/gpcc/

# Copy segment config to each segment host (renamed to yagpcc.yaml)
gpscp -f /path/to/seg_hosts_only yagpcc_segment.yaml =:/home/gpadmin/gpcc/yagpcc.yaml

# Copy SSL certificate if used
gpscp -f /path/to/seghosts allCAs.pem =:/home/gpadmin/gpcc/
```

> If `gpscp`/`gpssh` are unavailable, use a plain `scp` loop:
> ```bash
> for host in sdw1 sdw2 sdw3; do
>   ssh $host 'mkdir -p ~/gpcc'
>   scp devbin/yagpcc $host:/home/gpadmin/gpcc/
>   scp yagpcc_segment.yaml $host:/home/gpadmin/gpcc/yagpcc.yaml
> done
> ```

### 4. Start the agents

**Segment hosts first:**

```bash
gpssh -f /path/to/seg_hosts_only 'cd ~/gpcc && nohup ./yagpcc > /dev/null 2>&1 &'
```

**Coordinator last:**

```bash
cd ~/gpcc && nohup ./yagpcc > /dev/null 2>&1 &
```

### 5. Access the Web UI

The Web UI listens on `[::1]:1441` (loopback only). Use an SSH tunnel from your local machine:

```bash
ssh -L '1441:[::1]:1441' gpadmin@<coordinator-ip>
```

Then open your browser:

```
http://localhost:1441
```

## Running (development)

For local development or a single-node test, place `yagpcc.yaml` in your working directory and run:

```bash
./devbin/yagpcc
```

Use `--config-path` to point to a different directory:

```bash
./devbin/yagpcc --config-path /path/to/config
```
