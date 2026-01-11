# Raft Toy Implementation Specification

A pedagogical implementation of the Raft consensus algorithm in Go, designed for teaching distributed systems concepts.

## Project Goals

1. **Teach Raft** — The implementation prioritizes clarity over performance or completeness
2. **Visualize behavior** — A browser-based visualizer shows cluster state, elections, and log replication in real-time
3. **Feel real** — Nodes run as separate OS processes communicating over TCP
4. **Be tactile** — Kill processes, observe elections, restart nodes, watch recovery

## Non-Goals

- Production readiness
- Performance optimization
- Complete Raft feature set (no membership changes, no pre-vote, no learners)
- Deterministic simulation testing

---

## Architecture Overview

### Binaries

| Binary | Purpose |
|--------|---------|
| `raft-toy` | The Raft node. One process per node. |
| `raft-viz` | Visualization tool. Reads event logs, serves web UI. |

### Directory Structure (per node)

```
node0/
├── data/
│   ├── meta.json       # Persistent: currentTerm, votedFor
│   └── log.jsonl       # Persistent: Raft log entries (append-only)
└── events.jsonl        # Event log for visualization (append-only)
```

### Process Model

Nodes are separate OS processes communicating over TCP:

```bash
# Terminal 1
$ raft-toy --id=0 --data=./node0 --listen=:9000 --peers=localhost:9001,localhost:9002

# Terminal 2
$ raft-toy --id=1 --data=./node1 --listen=:9001 --peers=localhost:9000,localhost:9002

# Terminal 3
$ raft-toy --id=2 --data=./node2 --listen=:9002 --peers=localhost:9000,localhost:9001
```

Works across machines — just use real IPs instead of localhost.

---

## Git Branching Strategy

The main branch contains the complete Installment 0 (harness, visualization, and project setup). Later installments branch from main:

```
main (Installment 0: Harness + project setup)
 │
 └── installment/1-election
      │
      └── installment/2-replication
           │
           └── installment/3-snapshots
```

### Branch Naming Convention

```
installment/<number>-<short-name>
```

| Branch | Description |
|--------|-------------|
| `main` | Harness + visualization + project setup (Installment 0) |
| `installment/1-election` | Leader election + heartbeats |
| `installment/2-replication` | Log replication + KV state machine |
| `installment/3-snapshots` | Log compaction + snapshots |

### Workflow

**Making changes to main (Installment 0):**
```bash
git checkout main
# ... make changes ...
git commit -m "fix: correct event timestamp format"

# Rebase later installments
git checkout installment/1-election
git rebase main

git checkout installment/2-replication
git rebase installment/1-election

git checkout installment/3-snapshots
git rebase installment/2-replication
```

### GitHub Setup

- Default branch: `main`
- Branch protection: none (teaching repo, keep it simple)
- README should include links to all installment branches

---

## Installment 0: Harness and Visualization

**Goal:** Build the scaffolding that all Raft logic will plug into. No consensus yet.

### Project Setup

#### Files to Create

| File | Purpose |
|------|---------|
| `README.md` | Project overview, quick start, installment links |
| `LICENSE` | MIT license |
| `go.mod` | Go module definition |
| `.gitignore` | Ignore build artifacts and test data |
| `Makefile` | Build, test, and run targets |
| `.github/workflows/ci.yml` | CI pipeline |

#### README.md Template

```markdown
# Raft Toy

A pedagogical implementation of the Raft consensus algorithm in Go.

## Quick Start

```bash
# Build
make build

# Run a 3-node cluster
make run-cluster

# In another terminal, start the visualizer
./bin/raft-viz --web=:8080 ./node0 ./node1 ./node2

# Open http://localhost:8080 in your browser
```

## Installments

This project is built incrementally across multiple installments:

- **main** — Harness and visualization (no Raft logic yet)
- [Installment 1: Election](../../tree/installment/1-election) — Leader election
- [Installment 2: Replication](../../tree/installment/2-replication) — Log replication + KV store
- [Installment 3: Snapshots](../../tree/installment/3-snapshots) — Log compaction

## License

MIT
```

#### .gitignore

```
# Binaries
/bin/
raft-toy
raft-viz

# Test/runtime data
node*/
*.jsonl

# Go
*.exe
*.test
*.out
go.work
go.work.sum

# IDE
.idea/
.vscode/
*.swp
```

#### go.mod

```
module github.com/igor-kupczynski/toy-raft

go 1.22
```

#### Makefile

```makefile
.PHONY: build test vet integration-test run-cluster clean

GO := go
BINDIR := bin

build:
	@mkdir -p $(BINDIR)
	$(GO) build -o $(BINDIR)/raft-toy ./cmd/raft-toy
	$(GO) build -o $(BINDIR)/raft-viz ./cmd/raft-viz

vet:
	$(GO) vet ./...

test:
	$(GO) test -v -race ./...

integration-test: build
	$(GO) test -v -race -tags=integration -timeout=120s ./test/...

run-cluster: build
	@echo "Starting 3-node cluster..."
	@mkdir -p node0 node1 node2
	@trap 'kill 0' EXIT; \
	$(BINDIR)/raft-toy --id=0 --data=./node0 --listen=:9000 --peers=localhost:9001,localhost:9002 & \
	$(BINDIR)/raft-toy --id=1 --data=./node1 --listen=:9001 --peers=localhost:9000,localhost:9002 & \
	$(BINDIR)/raft-toy --id=2 --data=./node2 --listen=:9002 --peers=localhost:9000,localhost:9001 & \
	wait

clean:
	rm -rf $(BINDIR) node0 node1 node2
```

#### CI/CD Configuration

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main, 'installment/*']
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.22'

      - name: Build
        run: make build

      - name: Vet
        run: make vet

      - name: Unit Tests
        run: make test

      - name: Integration Tests
        run: make integration-test
        timeout-minutes: 5
```

### Node Binary (`raft-toy`)

#### Command Line Interface

```
raft-toy --id=<node_id> --data=<data_dir> --listen=<addr> --peers=<addr1,addr2,...> [--seed=<int>]

Flags:
  --id        Required. Integer node ID (0, 1, 2, ...)
  --data      Required. Directory for persistent state and event log
  --listen    Required. Address to listen on (e.g., :9000 or 0.0.0.0:9000)
  --peers     Required. Comma-separated list of peer addresses
  --seed      Optional. Random seed for deterministic election timeouts. Defaults to current time.
```

#### Startup Behavior

1. Parse and validate flags
2. Create data directory if it doesn't exist
3. Load persistent state from `data/meta.json` and `data/log.jsonl` (if they exist)
4. Initialize random source with seed
5. Open `events.jsonl` for append
6. Start TCP listener
7. Connect to all peers (retry with backoff on failure)
8. Emit `node_started` event
9. Begin main loop

#### TCP Transport

Direct TCP connections between all nodes. No transport interface abstraction.

**Connection Management:**
- On startup, connect to all peers
- If connection fails, retry with exponential backoff (100ms, 200ms, 400ms, ... up to 5s)
- If connection drops, attempt reconnection
- Accept incoming connections from peers

**Message Framing:**
- Length-prefixed JSON messages
- Format: `[4-byte big-endian length][JSON payload]`

**Message Envelope:**
```go
type Envelope struct {
    From    int             `json:"from"`
    To      int             `json:"to"`
    Type    string          `json:"type"`
    Payload json.RawMessage `json:"payload"`
}
```

For Installment 0, only one message type exists:

```go
// Type: "ping"
type Ping struct {
    Timestamp int64 `json:"timestamp"`
}

// Type: "pong"
type Pong struct {
    Timestamp int64 `json:"timestamp"`
}
```

Nodes should respond to Ping with Pong to verify connectivity.

#### Event Logging

Nodes write structured events to `events.jsonl` for visualization.

**Event Format:**
```go
type Event struct {
    Ts    int64       `json:"ts"`    // Unix microseconds
    Node  int         `json:"node"`  // Node ID
    Event string      `json:"event"` // Event type
    Data  interface{} `json:"data"`  // Event-specific payload
}
```

**Installment 0 Event Types:**

| Event | Data | When |
|-------|------|------|
| `node_started` | `{"listen": ":9000", "peers": ["...", "..."]}` | Node begins running |
| `peer_connected` | `{"peer": 1}` | TCP connection established to peer |
| `peer_disconnected` | `{"peer": 1, "error": "..."}` | TCP connection lost |
| `message_sent` | `{"to": 1, "type": "ping"}` | Any message sent |
| `message_received` | `{"from": 1, "type": "pong"}` | Any message received |
| `node_stopped` | `{"reason": "signal"}` | Node shutting down |

**Implementation Requirements:**
- Open file with `O_APPEND | O_CREATE | O_WRONLY`
- Write one JSON object per line (no pretty printing)
- Flush after each event (no explicit fsync needed for events — they're diagnostic, not for correctness)
- Use `time.Now().UnixMicro()` for timestamps

#### Persistence (Structure Only)

Installment 0 defines the persistence format but nodes don't persist meaningful Raft state yet.

**meta.json:**
```json
{
  "currentTerm": 0,
  "votedFor": null
}
```

**log.jsonl:**
```json
{"index": 1, "term": 1, "command": "..."}
{"index": 2, "term": 1, "command": "..."}
```

**Implementation Requirements:**
- `meta.json`: Write atomically via temp file + rename
- `log.jsonl`: Append-only, fsync after each write
- On startup, if files don't exist, initialize with defaults
- `votedFor` of `null` means "hasn't voted this term"

#### Graceful Shutdown

- Catch SIGINT and SIGTERM
- Emit `node_stopped` event
- Close all TCP connections
- Exit cleanly

### Visualization Binary (`raft-viz`)

#### Command Line Interface

```
raft-viz --web=<addr> <data_dir1> [data_dir2] [data_dir3] ...

Arguments:
  data_dir    One or more node data directories containing events.jsonl

Flags:
  --web       Required. Address to serve web UI (e.g., :8080)
```

Example:
```bash
$ raft-viz --web=:8080 ./node0 ./node1 ./node2
Serving visualization at http://localhost:8080
```

#### Backend

**HTTP Endpoints:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Serves the single-page HTML/JS application |
| `/events` | GET | Returns merged, sorted events as JSON array |
| `/events?since=<timestamp>` | GET | Returns events after given timestamp (for polling) |

**Event Merging:**
- Read `events.jsonl` from all provided directories
- Merge into single list
- Sort by timestamp (stable sort, preserve order for same timestamp)
- Return as JSON array

**Live Updates:**
- The frontend polls `/events?since=<last_ts>` periodically
- Backend re-reads files on each request (simple, no caching)
- This is intentionally simple; WebSocket would be overkill

#### Frontend

Single HTML file with embedded CSS and JavaScript. Use D3.js for visualization (loaded from CDN).

**Layout:**
```
┌─────────────────────────────────────────────────────────────────┐
│  Raft Visualizer                                    [▶ Follow]  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Swimlane View                                                  │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  node0  ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│                                                                 │
│  node1  ━━━━━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│                                                                 │
│  node2  ━━━━━━━━━━━━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│                                                                 │
│         │              │                                        │
│         └──────────────┴─── messages shown as arrows            │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  Event Log                                                      │
│  ─────────────────────────────────────────────────────────────  │
│  00.000.000  [node0] node_started                               │
│  00.001.234  [node0] peer_connected peer=1                      │
│  00.001.456  [node1] peer_connected peer=0                      │
│  00.002.000  [node0] message_sent to=1 type=ping                │
│  ...                                                            │
└─────────────────────────────────────────────────────────────────┘
```

**Features for Installment 0:**
- Swimlane per node (horizontal timeline)
- Event markers (dots) on each node's lane
- Arrows between lanes for message_sent/message_received pairs
- Scrollable event log at bottom
- "Follow" toggle: when on, auto-scroll to latest events
- Timestamps displayed relative to first event (00.000.000 format = seconds.milliseconds.microseconds)

**D3.js Usage:**
- Time scale for x-axis
- SVG for swimlanes, markers, arrows
- Fetch `/events` on load, then poll `/events?since=...` every 500ms when Follow is active

**Embed in Binary:**
- Use Go 1.16+ `embed` package
- Single `index.html` file with inline `<style>` and `<script>`

### Test Infrastructure

#### Unit Test Patterns

```go
// Table-driven tests for message serialization
func TestEnvelopeSerialization(t *testing.T) {
    tests := []struct {
        name     string
        envelope Envelope
        wantJSON string
    }{
        // ...
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // ...
        })
    }
}
```

#### Integration Test Harness

Create `test/harness.go`:

```go
//go:build integration

package test

type TestCluster struct {
    Nodes   []*TestNode
    DataDir string
}

// NewTestCluster creates a new test cluster with n nodes
func NewTestCluster(t *testing.T, n int) *TestCluster

// Start starts all nodes in the cluster
func (c *TestCluster) Start() error

// Stop stops all nodes and cleans up
func (c *TestCluster) Stop()

// WaitForAllConnected waits until all nodes are connected to each other
func (c *TestCluster) WaitForAllConnected(timeout time.Duration) error

// KillNode kills the node with the given ID
func (c *TestCluster) KillNode(id int)

// RestartNode restarts the node with the given ID
func (c *TestCluster) RestartNode(id int) error

// Events returns all events from all nodes, merged and sorted
func (c *TestCluster) Events() []Event

// NodeEvents returns events from a specific node
func (c *TestCluster) NodeEvents(id int) []Event
```

#### Event Assertions

```go
// AssertEventually retries pred until it returns true or timeout
func AssertEventually(t *testing.T, pred func() bool, timeout time.Duration, msg string)

// AssertEventExists checks that an event matching the predicate exists
func AssertEventExists(t *testing.T, events []Event, pred func(Event) bool, msg string)

// CountEvents counts events matching the predicate
func CountEvents(events []Event, pred func(Event) bool) int
```

### Acceptance Criteria (Automated)

These criteria must pass for Installment 0 to be considered complete:

#### Build Verification

| Criterion | Verification Command | Expected Result |
|-----------|---------------------|-----------------|
| Code compiles | `go build ./...` | Exit code 0 |
| No vet warnings | `go vet ./...` | Exit code 0 |
| Binaries produced | `ls bin/raft-toy bin/raft-viz` | Both files exist |

#### Unit Tests

| Criterion | What to Test |
|-----------|--------------|
| Envelope serialization | Round-trip JSON encoding/decoding of Envelope |
| Ping/Pong messages | Correct JSON format for Ping and Pong |
| Event format | Event struct serializes to expected JSON |
| TCP framing | Length-prefix encoding/decoding works correctly |
| Meta.json format | Atomic write with temp file + rename |
| Log.jsonl format | Append-only writes |

#### Integration Tests

| Test Name | Steps | Success Criteria |
|-----------|-------|------------------|
| `TestSingleNodeStarts` | Start one node | Node creates data dir, emits `node_started` event, exits cleanly on SIGINT |
| `TestTwoNodesConnect` | Start two nodes | Both emit `peer_connected` within 5s |
| `TestPingPong` | Start two nodes, node0 sends ping | Node1 receives ping, sends pong, node0 receives pong (verify via events) |
| `TestNodeDisconnect` | Start two nodes, kill node1 | Node0 emits `peer_disconnected` within 5s |
| `TestNodeReconnect` | Start two nodes, kill node1, restart node1 | Both emit `peer_connected` again |
| `TestGracefulShutdown` | Start node, send SIGINT | Node emits `node_stopped`, process exits 0 |
| `TestVisualizerServes` | Start raft-viz with test data | GET `/` returns 200 with HTML, GET `/events` returns valid JSON array |
| `TestVisualizerSince` | Start raft-viz, call `/events?since=X` | Returns only events after timestamp X |

### Manual Testing Checklist

In addition to automated tests, manually verify:

1. **Single node starts:**
   ```bash
   $ raft-toy --id=0 --data=./node0 --listen=:9000 --peers=localhost:9001
   ```
   - Creates `node0/` directory
   - Creates `node0/events.jsonl` with `node_started` event
   - Logs connection retry attempts to peer

2. **Two nodes connect:**
   ```bash
   # Terminal 1
   $ raft-toy --id=0 --data=./node0 --listen=:9000 --peers=localhost:9001
   # Terminal 2
   $ raft-toy --id=1 --data=./node1 --listen=:9001 --peers=localhost:9000
   ```
   - Both emit `peer_connected` events
   - Ping/pong messages visible in event logs

3. **Visualizer shows events:**
   ```bash
   $ raft-viz --web=:8080 ./node0 ./node1
   ```
   - Browser shows swimlanes for both nodes
   - Connection events visible
   - Message arrows drawn between nodes

4. **Node disconnection:**
   - Kill one node with Ctrl+C
   - Other node emits `peer_disconnected`
   - Visualizer shows the event

5. **Node reconnection:**
   - Restart killed node
   - Both nodes emit `peer_connected`
   - Visualizer shows recovery

---

## Installment 1: Leader Election

**Goal:** Implement leader election and heartbeats. Cluster elects a leader. If leader dies, new election occurs.

### Raft State

Add to node:

```go
type RaftState string

const (
    Follower  RaftState = "follower"
    Candidate RaftState = "candidate"
    Leader    RaftState = "leader"
)

type Node struct {
    // Persistent state (in meta.json)
    currentTerm int
    votedFor    *int  // nil means "none"

    // Volatile state
    state       RaftState
    leaderId    *int  // nil means "unknown"

    // Election
    electionTimer  *time.Timer
    votesReceived  map[int]bool

    // Leader state (only valid if state == Leader)
    // (empty for Installment 1, populated in Installment 2)
}
```

### Timing Configuration

```go
const (
    HeartbeatInterval   = 100 * time.Millisecond
    ElectionTimeoutMin  = 300 * time.Millisecond
    ElectionTimeoutMax  = 500 * time.Millisecond
)
```

Election timeout is randomized in [Min, Max) range using the seeded random source.

### Messages

Add to the envelope types:

```go
// Type: "request_vote"
type RequestVote struct {
    Term         int `json:"term"`
    CandidateId  int `json:"candidateId"`
    LastLogIndex int `json:"lastLogIndex"`
    LastLogTerm  int `json:"lastLogTerm"`
}

// Type: "request_vote_response"
type RequestVoteResponse struct {
    Term        int  `json:"term"`
    VoteGranted bool `json:"voteGranted"`
}

// Type: "append_entries"
type AppendEntries struct {
    Term         int        `json:"term"`
    LeaderId     int        `json:"leaderId"`
    PrevLogIndex int        `json:"prevLogIndex"`
    PrevLogTerm  int        `json:"prevLogTerm"`
    Entries      []LogEntry `json:"entries"`      // Empty for heartbeat
    LeaderCommit int        `json:"leaderCommit"`
}

// Type: "append_entries_response"
type AppendEntriesResponse struct {
    Term    int  `json:"term"`
    Success bool `json:"success"`
}

type LogEntry struct {
    Index   int    `json:"index"`
    Term    int    `json:"term"`
    Command []byte `json:"command"`
}
```

### Election Logic

**On startup:**
- Set state to Follower
- Reset election timer

**Election timer fires:**
1. Increment currentTerm
2. Transition to Candidate
3. Vote for self
4. Persist currentTerm and votedFor
5. Reset election timer (new random timeout)
6. Send RequestVote to all peers
7. Emit `election_started` event

**On receiving RequestVote:**
1. If request term > currentTerm: update term, become Follower
2. Grant vote if:
   - (votedFor is null OR votedFor == candidateId) AND
   - Candidate's log is at least as up-to-date as ours
3. If vote granted: persist votedFor
4. Reset election timer if vote granted
5. Respond with current term and vote decision
6. Emit `vote_granted` or `vote_denied` event

**Log comparison (§5.4.1):**
- Compare last log term first; higher term wins
- If terms equal, longer log wins

**On receiving RequestVoteResponse:**
1. If response term > currentTerm: update term, become Follower
2. If still Candidate and vote granted:
   - Record vote
   - If have majority: become Leader
3. Emit `vote_received` event

**Becoming Leader:**
1. Set state to Leader
2. Cancel election timer
3. Initialize leader state (nextIndex, matchIndex — for Installment 2)
4. Send immediate heartbeat (empty AppendEntries) to all peers
5. Start heartbeat timer
6. Emit `became_leader` event

**Heartbeat timer fires (Leader only):**
1. Send AppendEntries (empty entries) to all peers
2. Reset heartbeat timer

**On receiving AppendEntries:**
1. If request term < currentTerm: reject
2. If request term > currentTerm: update term
3. Become/stay Follower
4. Set leaderId to request's leaderId
5. Reset election timer
6. (Log matching logic — Installment 2)
7. Respond with success
8. Emit `heartbeat_received` event (if entries empty)

**On receiving AppendEntriesResponse:**
1. If response term > currentTerm: update term, become Follower
2. (Handle success/failure — Installment 2)

### State Transitions

```
                    ┌──────────────────────────────┐
                    │                              │
                    ▼                              │
┌─────────────┐  timeout  ┌─────────────┐  majority  ┌─────────────┐
│  Follower   │─────────▶│  Candidate  │──────────▶│   Leader    │
└─────────────┘           └─────────────┘           └─────────────┘
       ▲                         │                        │
       │                         │                        │
       │         higher term discovered                   │
       └─────────────────────────┴────────────────────────┘
```

### Persistence

Update `meta.json` (atomic write with fsync) whenever:
- currentTerm changes
- votedFor changes

### New Events

| Event | Data | When |
|-------|------|------|
| `state_change` | `{"from": "follower", "to": "candidate", "term": 2}` | State transition |
| `election_started` | `{"term": 2}` | Node starts election |
| `vote_granted` | `{"to": 0, "term": 2}` | Node grants vote |
| `vote_denied` | `{"to": 0, "term": 2, "reason": "already_voted"}` | Node denies vote |
| `vote_received` | `{"from": 1, "term": 2, "granted": true}` | Candidate receives vote |
| `became_leader` | `{"term": 2}` | Node wins election |
| `heartbeat_sent` | `{"term": 2}` | Leader sends heartbeats |
| `heartbeat_received` | `{"from": 0, "term": 2}` | Follower receives heartbeat |
| `term_updated` | `{"old": 1, "new": 2, "reason": "received_higher_term"}` | Term increases |

### Visualization Updates

Enhance the visualizer for Installment 1:

**Swimlane enhancements:**
- Color-code state: gray (Follower), yellow (Candidate), green (Leader)
- Show term number on each node's lane
- State transition markers

**New arrow types:**
- RequestVote arrows (dashed)
- Vote response arrows (dotted)
- Heartbeat arrows (thin solid)

**Legend:**
- Add color/line-style legend to UI

### Acceptance Criteria (Automated)

#### Unit Tests

| Criterion | What to Test |
|-----------|--------------|
| RequestVote serialization | Round-trip JSON encoding/decoding |
| AppendEntries serialization | Round-trip JSON encoding/decoding |
| Vote granting logic | Various term/votedFor scenarios |
| Log comparison | Up-to-date checks per §5.4.1 |
| Election timeout randomization | Values fall within [Min, Max) |

#### Integration Tests

| Test Name | Steps | Success Criteria |
|-----------|-------|------------------|
| `TestLeaderElection` | Start 3 nodes | Within 2s: exactly 1 Leader, 2 Followers; all agree on leaderId |
| `TestLeaderFailover` | Start 3 nodes, wait for leader, kill leader | Within 2s: new leader elected among survivors; new term > old term |
| `TestSplitVoteResolves` | Start 3 nodes with seeds causing simultaneous timeouts | Eventually one leader elected (may take multiple terms, but must complete within 10s) |
| `TestPersistenceAcrossRestart` | Node votes in term N, restart node | meta.json shows correct votedFor; node rejects different candidate in same term |
| `TestHeartbeatsPreventsElection` | 3-node cluster, leader alive | No new elections for 5s while leader alive (verify via events: no `election_started` after initial) |
| `TestStepDownOnHigherTerm` | Leader receives message with higher term | Leader becomes Follower, updates term |

### Invariants to Verify

These invariants can be checked by analyzing the event log after any test:

| Invariant | How to Verify |
|-----------|---------------|
| At most one leader per term | Count `became_leader` events per term; max 1 |
| Term only increases | For each node, term in events is monotonically non-decreasing |
| votedFor set once per term | No node grants votes to different candidates in same term |
| Leader sends heartbeats | After `became_leader`, `heartbeat_sent` events occur at ~100ms intervals |

```go
// Example invariant checker
func AssertSingleLeaderPerTerm(t *testing.T, events []Event) {
    leaders := make(map[int]int) // term -> nodeId
    for _, e := range events {
        if e.Event == "became_leader" {
            term := e.Data["term"].(int)
            if existing, ok := leaders[term]; ok {
                t.Fatalf("Multiple leaders in term %d: node %d and node %d", term, existing, e.Node)
            }
            leaders[term] = e.Node
        }
    }
}
```

### Manual Testing Checklist

1. **Leader election (3 nodes):**
   - Start 3 nodes
   - Wait for election timeout
   - One node becomes Leader
   - Others remain Followers
   - Visualizer shows election process

2. **Leader failure:**
   - Kill the Leader (Ctrl+C)
   - Remaining nodes elect new Leader
   - Visualizer shows election

3. **Network partition (simulated by kill):**
   - With 3 nodes, kill 2
   - Remaining node cannot elect (no majority)
   - Stays Candidate, keeps timing out
   - Restart nodes, election succeeds

4. **Persistence:**
   - Start cluster, wait for Leader
   - Kill and restart a Follower
   - Should not cause new election (Leader still alive)
   - Restarted node's votedFor should persist

---

## Installment 2: Log Replication and State Machine

**Goal:** Full log replication. Commits applied to a KV state machine. Working distributed KV store.

### State Machine Interface

```go
type StateMachine interface {
    Apply(command []byte) (result []byte, err error)
}
```

### KV State Machine

```go
type KVStateMachine struct {
    data map[string]string
}

// Command format (JSON):
// {"op": "set", "key": "x", "value": "123"}
// {"op": "get", "key": "x"}
// {"op": "delete", "key": "x"}

// Result format (JSON):
// {"value": "123"}           // for get
// {"ok": true}               // for set/delete
// {"error": "key not found"} // for errors
```

### Client Interface

Add HTTP API to the node binary:

```
raft-toy ... --client=:8000
```

**Endpoints:**

| Endpoint | Method | Body | Description |
|----------|--------|------|-------------|
| `/get?key=<key>` | GET | — | Read a key |
| `/set` | POST | `{"key": "x", "value": "v"}` | Write a key |
| `/delete` | POST | `{"key": "x"}` | Delete a key |
| `/status` | GET | — | Node status (state, term, leader) |

**Behavior:**
- Writes (set, delete) must go to Leader
- If not Leader: return redirect response with leader address (if known)
- Leader appends command to log, waits for commit, applies, returns result
- Reads can be served by Leader directly (note: this is not linearizable; acceptable for toy)

### Log Replication

**Leader state:**
```go
type LeaderState struct {
    nextIndex  map[int]int  // For each peer: next log index to send
    matchIndex map[int]int  // For each peer: highest known replicated index
}
```

**On becoming Leader:**
- Initialize nextIndex[peer] = len(log) + 1 for all peers
- Initialize matchIndex[peer] = 0 for all peers

**On client write request (Leader):**
1. Append entry to local log with current term
2. Persist log entry (fsync)
3. Entry starts uncommitted
4. Respond to client after commit (see below)

**Sending AppendEntries (Leader):**
For each peer:
1. Get entries from nextIndex[peer] onward
2. Set prevLogIndex = nextIndex[peer] - 1
3. Set prevLogTerm = term of log[prevLogIndex] (or 0 if index is 0)
4. Send AppendEntries

**On AppendEntriesResponse success:**
1. Update matchIndex[peer] = prevLogIndex + len(entries)
2. Update nextIndex[peer] = matchIndex[peer] + 1
3. Check for new commits (see below)

**On AppendEntriesResponse failure:**
1. Decrement nextIndex[peer]
2. Retry (will happen on next heartbeat)

**Commit check (Leader):**
For N from commitIndex+1 to lastLogIndex:
- If log[N].term == currentTerm AND majority have matchIndex >= N:
  - Set commitIndex = N

**On receiving AppendEntries (Follower):**
1. Reject if term < currentTerm
2. Reject if log doesn't contain entry at prevLogIndex with prevLogTerm
3. Delete conflicting entries (if any)
4. Append new entries
5. Persist log (fsync)
6. Update commitIndex to min(leaderCommit, index of last new entry)
7. Respond success

**Applying committed entries:**
- Background process (or inline) applies log[lastApplied+1..commitIndex] to state machine
- Increment lastApplied after each apply
- For Leader: complete pending client requests when their entry is applied

### Log Persistence

**log.jsonl format:**
```json
{"index": 1, "term": 1, "command": "eyJvcCI6InNldCIsImtleSI6IngiLCJ2YWx1ZSI6IjEifQ=="}
{"index": 2, "term": 1, "command": "eyJvcCI6InNldCIsImtleSI6InkiLCJ2YWx1ZSI6IjIifQ=="}
```

Command is base64-encoded bytes.

**On append:**
- Append JSON line
- fsync

**On truncation (conflict resolution):**
- Rewrite file with only entries up to truncation point
- fsync

**On startup:**
- Read log.jsonl, populate in-memory log
- Replay committed entries to state machine (need to persist commitIndex in meta.json)

### Updated meta.json

```json
{
  "currentTerm": 5,
  "votedFor": 2,
  "commitIndex": 42
}
```

### New Events

| Event | Data | When |
|-------|------|------|
| `log_append` | `{"index": 5, "term": 2}` | Entry appended to log |
| `log_replicate` | `{"to": 1, "prevIndex": 4, "count": 1}` | Leader sends entries |
| `log_accept` | `{"from": 1, "matchIndex": 5}` | Follower accepts entries |
| `log_reject` | `{"from": 1, "nextIndex": 4}` | Follower rejects (log mismatch) |
| `log_truncate` | `{"from": 5, "to": 3}` | Conflicting entries removed |
| `commit` | `{"index": 5}` | Entry committed |
| `apply` | `{"index": 5, "result": "..."}` | Entry applied to state machine |
| `client_request` | `{"op": "set", "key": "x"}` | Client request received |
| `client_response` | `{"op": "set", "key": "x", "success": true}` | Client request completed |
| `client_redirect` | `{"to": 2}` | Non-leader redirects client |

### Visualization Updates

**Swimlane enhancements:**
- Show log as a series of boxes on each node's lane
- Color entries: uncommitted (white), committed (blue), applied (green)
- Show commit index marker

**New arrow types:**
- AppendEntries with entries (thick arrow, show entry count)
- Distinguish heartbeat (empty AE) from replication (non-empty AE)

**Log comparison view:**
- Side panel showing log state of each node
- Highlight mismatches

### Acceptance Criteria (Automated)

#### Unit Tests

| Criterion | What to Test |
|-----------|--------------|
| KV state machine | set/get/delete operations work correctly |
| Log entry serialization | Round-trip base64 command encoding |
| Commit index calculation | Majority-based commit logic |
| Log conflict detection | Identify mismatched prevLogIndex/prevLogTerm |

#### Integration Tests

| Test Name | Steps | Success Criteria |
|-----------|-------|------------------|
| `TestBasicKVOperations` | Set key, get key, delete key | All operations return expected results |
| `TestReplicationToFollowers` | Write to leader | Within 1s, all followers have entry in log (verify via events or `/status`) |
| `TestCommitPropagates` | Write to leader, wait for commit | commitIndex advances on all nodes |
| `TestLeaderFailoverPreservesData` | Write key, wait for commit, kill leader, wait for new leader | GET from new leader returns correct value |
| `TestNonLeaderRedirects` | Send write to follower | Response indicates redirect to leader (or returns leader address) |
| `TestLogConflictResolution` | Create scenario with stale leader having uncommitted entries | New leader overwrites conflicting entries; `log_truncate` event emitted |
| `TestConcurrentWrites` | Send 10 concurrent writes to leader | All writes eventually committed and applied; values consistent |

### Invariants to Verify

| Invariant | How to Verify |
|-----------|---------------|
| Committed entries never removed | Track all `commit` events; verify no `log_truncate` affects committed indices |
| Logs match up to commitIndex | Compare log.jsonl across nodes up to min(commitIndex) |
| Log Matching Property | If two entries have same index and term, all preceding entries match |
| State Machine Safety | All nodes apply same sequence of commands in same order |

```go
func AssertLogsMatchUpToCommit(t *testing.T, cluster *TestCluster) {
    // Get commitIndex from each node
    // Read log.jsonl from each node
    // Verify entries match up to min(commitIndex)
}
```

### Manual Testing Checklist

1. **Basic KV operations:**
   ```bash
   $ curl -X POST localhost:8000/set -d '{"key":"x","value":"1"}'
   $ curl localhost:8000/get?key=x
   ```

2. **Replication:**
   - Write to Leader
   - Read from Follower's status endpoint to see log replicated
   - Visualizer shows replication arrows

3. **Leader failure with recovery:**
   - Write key to Leader
   - Kill Leader
   - New Leader elected
   - Read key from new Leader — value present

4. **Log conflict resolution:**
   - Partition Leader from cluster
   - Old Leader accepts write (can't commit — no majority)
   - New Leader elected, accepts different write, commits
   - Heal partition
   - Old Leader's uncommitted entry replaced
   - Visualizer shows truncation

---

## Installment 3: Snapshots

**Goal:** Log compaction via snapshots. Slow/restarted followers catch up via snapshot transfer.

### Snapshot Concept

As log grows, we periodically snapshot state machine and discard old log entries.

```
Before snapshot:
log: [1][2][3][4][5][6][7][8][9][10]
                              ^ commitIndex

After snapshot at index 7:
log: [8][9][10]
snapshot: { index: 7, term: 2, data: <state machine state> }
```

### State Machine Interface Update

```go
type StateMachine interface {
    Apply(command []byte) (result []byte, err error)
    Snapshot() ([]byte, error)
    Restore(snapshot []byte) error
}
```

For KVStateMachine:
- `Snapshot()`: JSON-encode the map
- `Restore()`: JSON-decode into the map

### Snapshot Storage

New file in data directory:

```
node0/
├── data/
│   ├── meta.json
│   ├── log.jsonl
│   └── snapshot.json      # NEW
└── events.jsonl
```

**snapshot.json:**
```json
{
  "lastIncludedIndex": 7,
  "lastIncludedTerm": 2,
  "data": "eyJrZXkxIjoidmFsdWUxIiwia2V5MiI6InZhbHVlMiJ9"
}
```

Data is base64-encoded state machine snapshot.

### Snapshot Trigger

Simple policy: snapshot when log exceeds N entries since last snapshot (e.g., N=100).

After snapshotting:
1. Call state machine's `Snapshot()`
2. Write snapshot.json (atomic)
3. Truncate log to remove entries <= lastIncludedIndex
4. Update meta.json

### InstallSnapshot RPC

```go
// Type: "install_snapshot"
type InstallSnapshot struct {
    Term              int    `json:"term"`
    LeaderId          int    `json:"leaderId"`
    LastIncludedIndex int    `json:"lastIncludedIndex"`
    LastIncludedTerm  int    `json:"lastIncludedTerm"`
    Data              []byte `json:"data"`  // Entire snapshot (for toy; production would chunk)
}

// Type: "install_snapshot_response"
type InstallSnapshotResponse struct {
    Term int `json:"term"`
}
```

**Leader behavior:**
- If nextIndex[peer] <= lastIncludedIndex (follower is behind snapshot): send InstallSnapshot instead of AppendEntries

**Follower behavior on InstallSnapshot:**
1. If term < currentTerm: reject
2. Save snapshot file
3. Discard entire log (or entries <= lastIncludedIndex)
4. Reset state machine via Restore()
5. Set lastApplied = lastIncludedIndex
6. Set commitIndex = lastIncludedIndex
7. Respond

### Updated meta.json

```json
{
  "currentTerm": 5,
  "votedFor": 2,
  "commitIndex": 42,
  "lastApplied": 42,
  "snapshotIndex": 30,
  "snapshotTerm": 3
}
```

### New Events

| Event | Data | When |
|-------|------|------|
| `snapshot_created` | `{"index": 100, "term": 5, "size": 1234}` | Snapshot taken |
| `snapshot_sent` | `{"to": 2, "index": 100}` | Leader sends snapshot |
| `snapshot_received` | `{"from": 0, "index": 100}` | Follower receives snapshot |
| `snapshot_applied` | `{"index": 100}` | Follower installs snapshot |
| `log_compacted` | `{"removed": 100}` | Old log entries discarded |

### Visualization Updates

**Swimlane enhancements:**
- Show snapshot boundary on log visualization
- Grayed-out "compacted" region before snapshot

**New arrow types:**
- InstallSnapshot arrow (thick, dashed)

**Snapshot indicator:**
- Icon or marker showing snapshot state per node

### Acceptance Criteria (Automated)

#### Unit Tests

| Criterion | What to Test |
|-----------|--------------|
| KV snapshot/restore | Snapshot, clear state, restore, verify data |
| Snapshot file format | Write and read snapshot.json correctly |
| Log compaction | Log entries removed after snapshot |

#### Integration Tests

| Test Name | Steps | Success Criteria |
|-----------|-------|------------------|
| `TestSnapshotCreatedAtThreshold` | Write N+1 entries (N = threshold) | snapshot.json exists; log.jsonl has fewer entries |
| `TestSlowFollowerCatchesUpViaSnapshot` | Start cluster, stop follower, write many entries + trigger snapshot, restart follower | Follower receives `snapshot_received` event; state machine has all data |
| `TestRestartRecoveryFromSnapshot` | Write keys, trigger snapshot, restart all nodes | All keys accessible after restart |
| `TestConsistencyPostSnapshot` | Snapshot + more writes | All nodes return same values for all keys |
| `TestSnapshotPlusLogReplay` | Snapshot at index 50, more writes to index 75, restart | State reconstructed from snapshot + log entries 51-75 |

### Invariants to Verify

| Invariant | How to Verify |
|-----------|---------------|
| Snapshot only at committed index | lastIncludedIndex <= commitIndex at snapshot time |
| Log not truncated beyond snapshot | First log entry index > lastIncludedIndex |
| State machine consistent | After snapshot + replay, all nodes agree on state |

### Manual Testing Checklist

1. **Snapshot creation:**
   - Write many keys (> threshold)
   - Snapshot created automatically
   - Log truncated
   - State machine still works

2. **Follower catches up via snapshot:**
   - Start 3-node cluster
   - Kill one Follower
   - Write many keys, trigger snapshot on Leader
   - Restart Follower
   - Follower receives InstallSnapshot (log entries are gone)
   - Follower state machine has all data

3. **Restart with snapshot:**
   - Write keys, trigger snapshot
   - Restart node
   - State restored from snapshot + remaining log

---

## Project Structure

```
raft-toy/
├── cmd/
│   ├── raft-toy/
│   │   └── main.go         # Node binary entry point
│   └── raft-viz/
│       └── main.go         # Visualizer binary entry point
├── internal/
│   ├── raft/
│   │   ├── node.go         # Core Raft node
│   │   ├── state.go        # State types and transitions
│   │   ├── messages.go     # Message types
│   │   ├── storage.go      # Persistence
│   │   └── transport.go    # TCP communication
│   ├── kv/
│   │   └── kv.go           # KV state machine
│   ├── viz/
│   │   ├── server.go       # HTTP server
│   │   ├── events.go       # Event reading/merging
│   │   └── static/
│   │       └── index.html  # Embedded web UI
│   └── eventlog/
│       └── eventlog.go     # Event logging utility
├── test/
│   ├── harness.go          # Integration test infrastructure
│   ├── assertions.go       # Event log assertions
│   ├── installment0_test.go
│   ├── installment1_test.go
│   ├── installment2_test.go
│   └── installment3_test.go
├── .github/
│   └── workflows/
│       └── ci.yml          # CI pipeline
├── go.mod
├── go.sum
├── Makefile
├── LICENSE
├── README.md
└── .gitignore
```

---

## Implementation Notes

### Error Handling

- Network errors: log and continue (Raft tolerates message loss)
- Persistence errors: fatal (cannot guarantee correctness)
- Invalid messages: log warning, ignore

### Concurrency

Simple approach: single main goroutine per node, using select:

```go
for {
    select {
    case msg := <-transport.Receive():
        handleMessage(msg)
    case <-electionTimer.C:
        startElection()
    case <-heartbeatTimer.C:
        sendHeartbeats()
    case req := <-clientRequests:
        handleClientRequest(req)
    case <-shutdown:
        return
    }
}
```

Avoid complex locking by funneling all state changes through one goroutine.

### Logging

Use Go's standard `log` package. Prefix with node ID:

```
[node0] starting, term=0
[node0] election timeout, starting election for term=1
[node0] received vote from node1
[node0] became leader for term=1
```

### Configuration

Embed timing constants in code (not config files). Keep it simple.

---

## Appendix: Raft Paper Reference

This implementation follows the Raft paper:

> Ongaro, D., & Ousterhout, J. (2014). In Search of an Understandable Consensus Algorithm. USENIX ATC.

Key sections:
- §5.1: Leader election
- §5.2: Log replication
- §5.3: Safety
- §5.4: Follower and candidate crashes
- §7: Log compaction

Figure 2 in the paper is the canonical reference for state and RPC definitions.
