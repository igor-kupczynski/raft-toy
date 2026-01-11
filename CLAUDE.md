# Claude Code Instructions for Raft Toy

## Project Overview

This is a pedagogical Raft consensus implementation in Go. The primary goal is **teaching**, not production use. Prioritize clarity and correctness over performance.

## Key Documents

- `docs/001-raft-toy-spec.md` — The authoritative specification. All implementation decisions should follow this document.

## Development Workflow

### Installment Structure

The project is built incrementally:

| Branch | Content |
|--------|---------|
| `main` | Installment 0: Harness, TCP transport, event logging, visualization |
| `installment/1-election` | Leader election and heartbeats |
| `installment/2-replication` | Log replication and KV state machine |
| `installment/3-snapshots` | Log compaction and snapshot transfer |

When working on a specific installment, always check you're on the correct branch.

### Build and Test Commands

```bash
# Build both binaries
make build

# Run all unit tests
make test

# Run integration tests (requires build first)
make integration-test

# Run a 3-node cluster locally
make run-cluster

# Clean build artifacts and test data
make clean
```

### Verifying Implementation

Each installment has **Acceptance Criteria** in the spec. After implementing, verify:

1. `go build ./...` — compiles without errors
2. `go vet ./...` — no warnings
3. `make test` — unit tests pass
4. `make integration-test` — integration tests pass

## Code Conventions

### Package Structure

```
cmd/           → Binary entry points (minimal code, just wire things up)
internal/raft/ → Core Raft logic
internal/kv/   → KV state machine (Installment 2+)
internal/viz/  → Visualization server
internal/eventlog/ → Event logging utility
test/          → Integration tests
```

### Error Handling

- **Network errors**: Log and continue (Raft tolerates message loss)
- **Persistence errors**: Fatal (cannot guarantee correctness)
- **Invalid messages**: Log warning, ignore

### Concurrency Model

Use a single main goroutine with `select` for all state changes. Avoid mutexes for Raft state. The pattern:

```go
for {
    select {
    case msg := <-transport.Receive():
        handleMessage(msg)
    case <-electionTimer.C:
        startElection()
    // ...
    }
}
```

### Logging

Use Go's standard `log` package with node ID prefix:

```
[node0] starting, term=0
[node0] election timeout, starting election for term=1
```

### Testing

- Unit tests: Table-driven, test serialization and logic
- Integration tests: Use `//go:build integration` tag, use the test harness from `test/harness.go`
- Always check invariants after integration tests (single leader per term, etc.)

## Message Types Reference

### Installment 0
- `ping` / `pong` — Connectivity check

### Installment 1
- `request_vote` / `request_vote_response` — Leader election
- `append_entries` / `append_entries_response` — Heartbeats (empty entries)

### Installment 2
- `append_entries` with entries — Log replication

### Installment 3
- `install_snapshot` / `install_snapshot_response` — Snapshot transfer

## Event Types Reference

Events are written to `events.jsonl` for visualization. Key events per installment:

### Installment 0
`node_started`, `peer_connected`, `peer_disconnected`, `message_sent`, `message_received`, `node_stopped`

### Installment 1
`state_change`, `election_started`, `vote_granted`, `vote_denied`, `vote_received`, `became_leader`, `heartbeat_sent`, `heartbeat_received`, `term_updated`

### Installment 2
`log_append`, `log_replicate`, `log_accept`, `log_reject`, `log_truncate`, `commit`, `apply`, `client_request`, `client_response`, `client_redirect`

### Installment 3
`snapshot_created`, `snapshot_sent`, `snapshot_received`, `snapshot_applied`, `log_compacted`

## Persistence Files

Located in `<data_dir>/data/`:

| File | Format | Purpose |
|------|--------|---------|
| `meta.json` | JSON | currentTerm, votedFor, commitIndex |
| `log.jsonl` | JSON Lines | Raft log entries |
| `snapshot.json` | JSON | State machine snapshot (Installment 3) |

**Critical**: `meta.json` must be written atomically (temp file + rename). `log.jsonl` must fsync after each write.

## Common Tasks

### Adding a New Message Type

1. Define struct in `internal/raft/messages.go`
2. Add type constant
3. Handle in message dispatch (main select loop)
4. Add corresponding event type
5. Update visualizer if needed

### Adding a New Event Type

1. Define in event types documentation
2. Emit using `eventlog.Emit()`
3. Update visualizer frontend to render it

### Running Manual Tests

```bash
# Terminal 1: Start node 0
./bin/raft-toy --id=0 --data=./node0 --listen=:9000 --peers=localhost:9001,localhost:9002

# Terminal 2: Start node 1
./bin/raft-toy --id=1 --data=./node1 --listen=:9001 --peers=localhost:9000,localhost:9002

# Terminal 3: Start node 2
./bin/raft-toy --id=2 --data=./node2 --listen=:9002 --peers=localhost:9000,localhost:9001

# Terminal 4: Start visualizer
./bin/raft-viz --web=:8080 ./node0 ./node1 ./node2

# Open http://localhost:8080 in browser
```

### Testing Leader Election (Installment 1)

1. Start 3-node cluster
2. Wait for leader election (watch logs or visualizer)
3. Kill leader with Ctrl+C
4. Verify new leader elected
5. Check `meta.json` files for persisted state

### Testing KV Operations (Installment 2)

```bash
# Set a key (send to leader)
curl -X POST localhost:8000/set -d '{"key":"x","value":"1"}'

# Get a key
curl localhost:8000/get?key=x

# Check node status
curl localhost:8000/status
```

## Raft Paper Reference

Key sections from the Raft paper (Ongaro & Ousterhout, 2014):

- §5.1: Leader election
- §5.2: Log replication
- §5.3: Safety
- §5.4: Follower and candidate crashes
- §5.4.1: Log up-to-date check
- §7: Log compaction

Figure 2 is the canonical reference for state and RPC definitions.

## Timing Constants

```go
HeartbeatInterval   = 100ms
ElectionTimeoutMin  = 300ms
ElectionTimeoutMax  = 500ms
```

These are hardcoded (not configurable). The `--seed` flag controls election timeout randomization for deterministic testing.

## Do NOT

- Add features beyond the spec (no pre-vote, no membership changes, no learners)
- Optimize for performance
- Add external dependencies beyond the Go standard library and D3.js (CDN)
- Create abstractions "for the future" — keep it simple
- Skip fsync on persistence writes
- Use complex locking — use the single-goroutine pattern instead
