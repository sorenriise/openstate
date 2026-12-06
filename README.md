# openstate
Project for IOT communication based on global state publishing and zero even handling.

# GSSP — Global State Synchronization Protocol
## Engineering Specification — Version 0.1

**Status:** Initial implementation specification  
**Target platforms:** ESP32, ESP8266, Raspberry Pi, Linux  
**Network size:** 20–100 nodes  
**Expected global state:** 50–100 KB  
**Consistency model:** Eventual consistency  
**Architecture:** Decentralized, owner-authoritative, partially replicated

---

# 1. Purpose and design principles

GSSP is a peer-to-peer communication protocol for IoT networks in which devices share a common, distributed representation of system state.

Unlike conventional messaging protocols, GSSP communicates the current state of the system rather than a sequence of events.

Examples:

- A button press is represented by an incrementing counter.
- A motion sensor is represented by its last-detected timestamp.
- A temperature sensor is represented by its current reading.
- A light controller publishes its actual output state.
- An automation controller can publish a requested output state separately from the actual output.

The protocol is designed for networks where devices may be intermittently connected, communication may be unreliable, and different devices may use different transport technologies.

## 1.1 Fundamental principles

1. Every state leaf has exactly one authoritative owner.
2. Nodes can independently update the state they own.
3. Different leaves can be updated simultaneously without conflict.
4. Nodes eventually converge on the same state for the leaves they replicate.
5. No leader election, quorum, or global consensus is required.
6. Nodes can selectively replicate state based on subscriptions.
7. Merkle trees allow efficient identification of differences.
8. Notifications are hints, not the authoritative source of state.
9. Lost communication is repaired through periodic synchronization.
10. The synchronization protocol is independent of the underlying transport.

## 1.2 Explicit non-goals

GSSP does not provide:

- Globally ordered transactions.
- Atomic multi-leaf updates.
- Exactly-once event delivery.
- Guaranteed historical recording.
- Distributed consensus.
- Automated ownership transfer.
- Application-level automation logic.
- Guaranteed simultaneous visibility of updates across nodes.

Applications requiring these capabilities must implement them separately.

# 2. Network architecture

GSSP uses a decentralized peer-to-peer architecture.

All nodes are equal participants in synchronization. There is no central broker or mandatory coordinator.

Three general hardware categories are anticipated:

| Platform | Typical responsibilities |
|---|---|
| ESP32 | Sensors, controllers, actuators |
| ESP8266 | Simple sensors, switches, actuators |
| Raspberry Pi / Linux | Automation, dashboards, gateways, logging |

These are implementation categories, not protocol roles.

Any node can own state, subscribe to state, or do both.

## 2.1 Node identity

Every node is identified by its six-byte hardware MAC address.

Node IDs are represented internally as six binary bytes.

Example:

`AA:BB:CC:11:22:33`

Requirements:

- Use a stable base MAC address.
- Do not use a randomly generated MAC.
- Do not use an interface-specific address that changes between Wi-Fi interfaces.
- Node identity must remain stable across reboots.
- A replacement device receives a new identity.

MAC addresses are identifiers, not authentication credentials.

A node replacement is treated as a new node. Consumers update their subscription configuration to reference the new owner.

## 2.2 Node capabilities

A node can have any combination of:

- State ownership.
- State subscriptions.
- State replication.
- State observation.
- Historical logging.

The protocol must not assume that a node owns state simply because it subscribes to it.

# 3. State model

The fundamental unit of GSSP is a **state leaf**.

A leaf is an independently owned, versioned piece of state.

Leaves are identified by stable ASCII strings.

Examples:

```text
environment/temperature/01
environment/humidity/01
presence/motion/01
inputs/button/01/count
inputs/button/01/special_sequence
outputs/living_room/light/actual
outputs/living_room/light/requested
```

## 3.1 Leaf identifiers

Leaf identifiers:

- Use ASCII characters only.
- Are case-sensitive.
- Use `/` as a hierarchy separator.
- Maximum length: 96 bytes.
- Must not contain empty path segments.
- Must not contain `.` or `..` as standalone path segments.
- Must be unique within the network.

The hierarchy is organizational. It does not imply ownership or application behavior.

## 3.2 Leaf ownership

Every leaf has exactly one owner.

The owner is responsible for:

- Creating the leaf.
- Updating its value.
- Incrementing its version.
- Publishing changes.
- Persisting sufficient information to avoid version reuse.
- Providing the current value to requesting peers.

Only the designated owner can produce authoritative updates.

Other nodes may maintain replicas but cannot independently modify the leaf.

## 3.3 Leaf metadata

Each leaf contains the following logical metadata:

| Field | Description |
|---|---|
| leaf_id | ASCII identifier |
| owner_id | Six-byte MAC address |
| version | 64-bit unsigned monotonically increasing number |
| type | State data type |
| value | Current state value |
| timestamp | Optional UTC update timestamp |
| flags | Status and metadata flags |

Ownership is configured separately and distributed as trusted network configuration.

For Version 0.1, ownership changes are not automatic.

## 3.4 State types

The protocol supports a small set of generic value types.

| Type | Representation |
|---|---|
| Boolean | True / false |
| Unsigned integer | 8, 16, 32, or 64 bits |
| Signed integer | 8, 16, 32, or 64 bits |
| Floating point | IEEE-754 float32 or float64 |
| Timestamp | UTC Unix milliseconds |
| String | UTF-8 text |
| Byte array | Arbitrary binary data |
| Array | Ordered CBOR array |
| Map | CBOR map |

Applications assign meaning to these types.

For example:

- Temperature: float32.
- Button counter: uint64.
- Motion timestamp: timestamp.
- Light state: boolean.
- Configuration: CBOR map.

The protocol does not define temperature, motion, button, or light semantics.

## 3.5 Update semantics

All updates are complete leaf replacements.

A node publishes the entire new value, not a patch or increment instruction.

Example:

```text
Previous:
    button_count = 41

Update:
    button_count = 42
```

Updates must be idempotent.

Receiving the same update multiple times must not change the result after the first successful application.

## 3.6 Counters

Counters are absolute values, not increment operations.

For example:

```text
button_count = 42
```

A counter must be owned by one node.

If multiple physical inputs need independent counters, each should have its own leaf.

## 3.7 Timestamps

Timestamps are UTC Unix milliseconds.

The protocol distinguishes:

- State version: ordering of updates from the owner.
- Update timestamp: when the owner generated the update.
- Receive timestamp: when another node received the update.

The receive timestamp is local metadata and is not part of the authoritative leaf value unless explicitly included by the application.

## 3.8 Deletion

Deleting a leaf requires a tombstone.

A tombstone is a versioned state update indicating that the leaf no longer exists.

Tombstones remain in the Merkle tree until explicitly removed through a future garbage-collection mechanism.

Version 0.1 does not define tombstone garbage collection.

# 4. Versioning and ownership enforcement

Every leaf has an independent 64-bit version counter.

The owner increments the version for every accepted update.

Example:

```text
version 100: temperature = 20.1
version 101: temperature = 20.2
version 102: temperature = 20.4
```

Rules:

1. A higher version replaces a lower version.
2. An identical version and identical content is a duplicate.
3. An identical version with different content is a protocol violation.
4. A lower version is stale and must be rejected.
5. An update from an unauthorized owner must be rejected.

The owner must never reuse a version number after reboot.

Implementations must use persistent sequence allocation or safe checkpointing to prevent reuse. For flash-constrained devices, reserving sequence-number blocks in nonvolatile storage is recommended.

A version counter may safely skip numbers.

Version exhaustion must be treated as a fatal configuration condition rather than allowing wraparound.

There is no automatic ownership transfer or epoch election in Version 0.1. Replacing a device means provisioning a new owner identity and updating consumer configuration.

# 5. Serialization

GSSP uses CBOR for state serialization.

The encoding must be deterministic so identical state always produces identical serialized bytes.

Requirements:

- Deterministic map ordering.
- Defined integer representations.
- No indefinite-length encodings in canonical state records.
- Explicit type identification.
- Consistent floating-point representation.
- No duplicate map keys.
- Strict validation of incoming records.

The implementation should use a shared serialization layer across platforms.

JSON may be provided as a diagnostic representation but must not be used for network synchronization.

# 6. Merkle tree

GSSP uses a deterministic hierarchical Merkle tree to represent global state.

The tree provides an efficient mechanism for identifying differences between replicas.

## 6.1 Structure

The tree is organized using the hierarchical leaf identifiers.

Example:

```text
ROOT
 ├── environment
 │    ├── temperature
 │    │    ├── 01
 │    │    └── 02
 │    └── humidity
 │
 ├── presence
 │    └── motion
 │
 ├── inputs
 │    └── button
 │
 └── outputs
      └── living_room
           └── light
```

Child entries are ordered lexicographically by their canonical identifier bytes.

The tree structure must be deterministic regardless of insertion order.

## 6.2 Hashing

Use SHA-256.

Hash inputs must use domain separation to distinguish leaves from internal branches.

Leaf hash:

```text
SHA256(
    "GSSP_LEAF_V1" ||
    canonical_cbor(leaf_record)
)
```

Internal branch hash:

```text
SHA256(
    "GSSP_NODE_V1" ||
    canonical_cbor(sorted_child_identifiers_and_hashes)
)
```

The exact byte encoding must be defined in the reference implementation and shared test vectors.

The root hash represents the complete known global state.

The root hash is derived, never independently assigned.

## 6.3 Partial tree replication

A node does not need to store every leaf.

It must maintain:

- Full values for owned leaves.
- Full values for subscribed leaves.
- Hashes for branches it does not fully replicate.
- Sufficient ancestor hashes to calculate its current known root.

Unsubscribed branches can be represented by opaque subtree hashes.

When a relevant subtree changes, the node can request more detailed branch hashes.

## 6.4 Tree consistency

The tree must be recalculated whenever an accepted leaf changes.

Changes to different leaves are independent.

A node must never reject an update merely because its global root differs from another node's root.

# 7. Synchronization protocol

Synchronization is based on comparing hashes and selectively retrieving state.

It uses two mechanisms:

1. State announcements.
2. On-demand difference resolution.

## 7.1 State announcement

Nodes periodically announce their current root hash.

A logical announcement contains:

```text
message_type: ANNOUNCE
node_id: 6 bytes
protocol_version
root_hash: 32 bytes
```

Announcements are small and may be broadcast or sent to known peers.

They are notifications of current knowledge, not authoritative global state.

## 7.2 Difference detection

When two nodes discover different root hashes:

1. They compare root hashes.
2. If different, they request child branch hashes.
3. They recursively compare differing branches.
4. They identify different leaves.
5. They retrieve relevant leaf values.

The comparison process must support opaque branches for partial replicas.

## 7.3 Leaf retrieval

A node requests a leaf using its identifier and the peer's known version.

A peer responds with the complete leaf record if it has a valid replica.

If the peer does not have the leaf, it responds with NOT_FOUND.

An implementation may use cached replicated values as synchronization sources, provided the original owner authorization can be verified.

## 7.4 Update acceptance

On receipt of a leaf record:

1. Validate the packet authentication.
2. Validate the leaf identifier.
3. Validate the configured owner.
4. Validate the owner authorization.
5. Validate the version.
6. Validate the CBOR record.
7. Compare with the existing version.
8. Accept or reject.
9. Update the local Merkle tree if accepted.

## 7.5 Simultaneous updates

Updates to different leaves must be accepted independently.

Example:

Node A updates temperature.

Node B updates motion.

Both changes must eventually be incorporated into the global state.

There is no attempt to choose one global root over another.

Updates to the same leaf from different owners are invalid because only one owner is authorized.

## 7.6 Synchronization recovery

Synchronization must be self-healing.

A missed announcement must not permanently prevent synchronization.

Nodes periodically compare state even when no notifications have been received.

A node reconnecting after a long outage must be able to synchronize its subscribed state without requiring the complete history of missed announcements.

# 8. Subscriptions and replication

Every node maintains a subscription configuration.

Subscriptions identify which leaves or branches the node needs to replicate.

Supported subscription forms:

- Exact leaf.
- Hierarchical branch.
- Wildcard pattern, if implemented by the application.

Example:

```text
NODE_12

Owns:
    outputs/living_room/light/actual

Subscribes:
    presence/*
    inputs/button/*
    outputs/living_room/light/requested
```

The synchronization engine uses subscriptions to determine which leaf values to retrieve.

The protocol should support:

- Full replication.
- Partial replication.
- Hash-only replication.
- Read-only observation.

A node may subscribe to all state without owning any.

Subscription configuration is an application-level provisioning responsibility.

# 9. Notification mechanism

Notifications are optional optimizations.

They indicate that a node or branch may have changed.

A notification does not need to contain the complete leaf value.

Example:

```text
message_type: UPDATE_NOTICE
owner_id: 6 bytes
leaf_id
version
leaf_hash
```

Receiving nodes may:

- Ignore irrelevant updates.
- Request the changed leaf.
- Request branch hashes.
- Defer synchronization until convenient.

Notifications may be repeated, combined, or lost.

Periodic anti-entropy synchronization repairs missed updates.

# 10. Transport abstraction

The protocol must be independent of the transport.

Initial supported transport targets:

- Wi-Fi UDP.
- Wi-Fi TCP.
- LoRa.
- Serial communication.

The synchronization engine must not directly depend on Wi-Fi libraries or radio-specific APIs.

Transport interface:

```cpp
class Transport {
public:
    virtual bool begin() = 0;
    virtual bool send(const uint8_t* data, size_t length,
                      const NodeId& destination) = 0;
    virtual void process() = 0;
    virtual size_t maxPayload() const = 0;
};
```

The actual interface may be adjusted to accommodate broadcast, unicast and asynchronous receive operations.

## 10.1 Fragmentation

Large messages must be fragmented according to the transport's maximum payload.

Each fragment includes:

- Message ID.
- Fragment index.
- Fragment count.
- Total message length.
- Payload.
- Integrity protection.

Fragments must be independently authenticated.

The receiver must support:

- Out-of-order fragments.
- Duplicate fragments.
- Missing fragment detection.
- Transfer timeout.
- Bounded reassembly memory.
- Resumption or retransmission of incomplete transfers.

Fragmentation must not require allocating the entire global state in RAM.

## 10.2 Reliability

The protocol must support retransmission of important synchronization requests and responses.

Notifications do not require acknowledgments.

Retransmissions must be idempotent.

An exact encrypted packet may be retransmitted as-is; a newly constructed packet must use a new cryptographic nonce.

# 11. Security

Security is mandatory, particularly for LoRa deployments where external devices may attempt to inject packets.

## 11.1 Key management

Version 0.1 uses a pre-shared network secret.

All authorized nodes are provisioned with the network secret.

The secret must not be transmitted over the network.

Use a standard key derivation function such as HKDF-SHA256 to derive node-specific traffic keys from the network secret and node identity.

## 11.2 Encryption and authentication

Use authenticated encryption.

Recommended initial cipher:

AES-128-CCM.

All protocol messages must be authenticated and encrypted, including announcements, requests and state updates.

The packet header fields needed for routing and replay protection must be authenticated as additional authenticated data.

Use a standard cryptographic library supported by the target platforms. Do not implement cryptographic primitives manually.

## 11.3 Replay protection

Each sender maintains a monotonically increasing packet counter.

Receivers maintain a replay window for each sender.

Packets outside the acceptable replay window must be rejected.

Nonce uniqueness must be guaranteed for every key.

A suitable construction is a per-node derived key, a persistent 64-bit packet counter, and a key-generation identifier incorporated into the nonce.

Counter allocation must survive reboots without reuse.

## 11.4 Trust limitations

A shared network secret protects against outsiders who do not possess the secret.

However, any trusted node possessing the master secret can derive other nodes' keys and potentially impersonate them.

This is an accepted initial trust model for Version 0.1.

The architecture should permit future migration to individually provisioned credentials.

# 12. Discovery

Initial discovery will use UDP broadcast or multicast on Wi-Fi.

Nodes periodically announce:

- Node ID.
- Protocol version.
- Capabilities.
- Root hash.
- Network identity.

Discovery messages must be authenticated.

Nodes maintain a peer table containing:

- Node ID.
- Last-seen timestamp.
- Protocol compatibility.
- Transport address.
- Last known root hash.
- Availability status.

Discovery must not require a central registry.

LoRa discovery can be implemented as a transport-specific extension.

# 13. Persistence

Persistence is required for:

- Node identity.
- Network credentials.
- Ownership configuration.
- Subscription configuration.
- Owned leaf state where appropriate.
- Version counters.
- Cryptographic packet counters.

Replicated state may be persisted according to available storage and application requirements.

ESP8266 and ESP32 implementations must minimize flash writes.

Version counters and cryptographic counters must never be reused after reboot.

# 14. Historian

A historian is an ordinary subscriber.

It subscribes to selected leaves and records updates it observes.

It does not require owners to maintain change journals.

It does not require acknowledgments or guaranteed delivery.

When offline, historical updates may be lost.

On reconnect, the historian can synchronize current state but cannot recover missed intermediate values.

Log entries should include:

- Leaf identifier.
- Owner ID.
- Leaf version.
- Owner timestamp, if available.
- Historian receive timestamp.
- Value.

The historian may run on Linux or Raspberry Pi.

Historical storage format is outside the core protocol.

# 15. Reference implementation architecture

The implementation should be written in portable C++.

Target environments:

- Linux.
- ESP32.
- ESP8266.

Suggested modules:

```text
gssp/
    core/
        NodeId
        StateLeaf
        StateStore
        Ownership
        Subscription
        VersionManager

    serialization/
        CborEncoder
        CborDecoder

    merkle/
        MerkleTree
        MerkleNode
        HashCalculator

    sync/
        SyncManager
        PeerManager
        AntiEntropy
        DifferenceResolver

    protocol/
        Packet
        MessageTypes
        Fragmentation
        ReplayProtection
        Security

    transport/
        Transport
        UdpTransport
        TcpTransport
        LoRaTransport

    persistence/
        StatePersistence
        ConfigurationStore

    tests/
        StateTests
        SerializationTests
        MerkleTests
        SyncTests
        SecurityTests
        NetworkSimulationTests
```

These are logical modules. Platform-specific code should be isolated behind interfaces.

# 16. Implementation requirements

The coding agent must:

1. Implement the protocol independently of any application logic.
2. Provide a Linux reference implementation.
3. Provide ESP32 and ESP8266 builds.
4. Use the same serialization and hashing rules on every platform.
5. Provide deterministic hash test vectors.
6. Provide packet encoding and decoding tests.
7. Provide simulated multi-node synchronization tests.
8. Include configurable transport maximum payload.
9. Avoid dynamic allocation where practical on embedded platforms.
10. Handle missing peers and communication failures without blocking application operation.

The core engine should expose an API similar to:

```cpp
gssp.begin(config);

gssp.registerOwnedLeaf(id, type, initialValue);

gssp.subscribe(pattern);

gssp.update(id, value);

gssp.get(id, value);

gssp.process();
```

The API is illustrative and may be refined during implementation.

State updates must be visible locally immediately, without waiting for network synchronization.

# 17. Required test scenarios

The following tests are mandatory.

| Test | Expected result |
|---|---|
| Two nodes with identical state | Identical root hashes |
| One leaf changes | Only affected branches change |
| Two nodes update different leaves | Both changes converge |
| Duplicate update | No additional state change |
| Older version received | Rejected |
| Unauthorized owner update | Rejected |
| Same version, different value | Protocol violation |
| Node offline during updates | Synchronizes current state on reconnect |
| Missed notification | Recovered by anti-entropy |
| Partial replication | Only subscribed values retrieved |
| Historian offline | Missing history accepted |
| Fragment loss | Missing fragments retransmitted |
| Out-of-order fragments | Correct reassembly |
| Device reboot | No version or nonce reuse |
| Invalid authentication tag | Packet rejected |
| Replay attack | Packet rejected |
| Unknown leaf | Properly handled |
| Tombstone received | Leaf deletion propagated |

## 17.1 Multi-node simulation

A Linux simulation should support at least 100 virtual nodes.

It must simulate:

- Random packet loss.
- Random delivery delays.
- Duplicate packets.
- Out-of-order delivery.
- Nodes going offline.
- Nodes rebooting.
- Simultaneous updates to different leaves.
- Partial replication.
- Network partitions and subsequent recovery.

The primary acceptance criterion is eventual convergence of all authorized replicas after communication is restored and sufficient synchronization time has elapsed.

# 18. Version 0.1 implementation priorities

Implementation should proceed in this order:

**Phase 1 — Core state engine**

- Node identity.
- State leaves.
- Ownership enforcement.
- Version management.
- CBOR serialization.
- SHA-256 hashing.

**Phase 2 — Merkle tree**

- Deterministic tree construction.
- Branch hashes.
- Leaf hashes.
- Partial tree representation.
- Hash comparison.

**Phase 3 — Synchronization**

- Peer discovery.
- Announcements.
- Branch comparison.
- Leaf retrieval.
- Anti-entropy.
- Subscription handling.

**Phase 4 — Security and transport**

- PSK provisioning.
- Key derivation.
- Authenticated encryption.
- Replay protection.
- UDP transport.
- Fragmentation and retransmission.

**Phase 5 — Embedded implementation**

- ESP32 port.
- ESP8266 port.
- Flash persistence.
- Memory optimization.
- Platform testing.

**Phase 6 — Additional transports**

- TCP.
- LoRa.
- Serial.

# 19. Final design objective

The finished system should provide a simple programming model:

A device owns some state, subscribes to other state, and updates its own state whenever something changes.

The synchronization engine handles everything else.

An application should not need to know:

- Which nodes are online.
- Which nodes have received an update.
- Which transport a peer uses.
- Whether a notification was lost.
- How to calculate Merkle hashes.
- How to recover from temporary network partitions.

It should simply read and write state.

**The fundamental contract of GSSP is that independently operating nodes will eventually converge on the same authoritative state, without requiring a central coordinator or continuous connectivity.**
