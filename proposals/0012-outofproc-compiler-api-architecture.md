---
title: "[0012] - Out-of-process compiler API architecture"
params:
    status: Under Consideration
    authors:
        - coopp: Cooper Partin
    sponsors:
        - coopp: Cooper Partin
---

## Introduction

This proposal defines worker hosting, IPC, and filesystem mediation for implementers
of the compiler library in [proposal 0008](0008-c-interface-compiler-library.md).
It refines the accepted out-of-process direction in
[proposal 0005](0005-inproc-outofproc-compiler-api-support.md).

The public API covers compilation only. Linking, validation, reflection inspection,
container manipulation, and Language Server Protocol services are separate concerns.
Compilation can still produce debug information, reflection data, and dependency outputs.

## Motivation

Compiler workers isolate crashes and compiler-global state from the host application.
A bounded process pool supports concurrent compilations without loading compiler
implementation state into the host. A fresh worker for each job avoids state
leaking between compilations.

Host-mediated filesystem access supports generated sources, virtual filenames,
custom providers, host disk access, and caches within one input model.
VFS mediation is not an operating-system security sandbox.

## Proposed solution

The host loads a dynamic API library and creates thread-safe instances.
Each instance references a configurable process pool rather than a single worker.
Jobs retain their requests and act as C futures, as specified in proposal 0008.
Results own immutable linked lists of output components.

Compiler workers use a VFS to request compilation inputs from the host.
Workers return emitted artifacts through IPC instead of writing host output paths.
The host applies provider policy and performs any approved disk access.

```mermaid
flowchart LR
        Client["Application"] --> API["C API instances and jobs"]
        subgraph Host["Host process"]
                API --> Pool["Bounded process pool"]
                Providers["Mappings and filesystem providers"] --> Cache["Host caches"]
                Providers --> Disk["Optional disk provider"]
                Pool <--> Providers
                Pool --> Results["Result-owned output components"]
        end
        Pool <-->|"IPC"| Worker1["Compiler worker and VFS"]
        Pool <-->|"IPC"| Worker2["Compiler worker and VFS"]
```

## Detailed design

### Deployment and compatibility

The compiler server binary is installed at a known path relative to the API library.
Server discovery does not search the current working directory or `PATH`.
The package defines the relative layout for each operating system.
The server can be a dedicated binary or a compiler executable with a server mode.
The exact LLVM build target and installation layout remain open.

Before accepting compilation work, the host and server exchange protocol versions,
compiler identity, supported driver modes, and transport capabilities.
Incompatible versions fail before submission reaches a worker.
Compiler identity includes the build and target capabilities needed for cache isolation.
Workers with incompatible identities or launch policies cannot share jobs interchangeably.

Driver adapters construct requests independently of job scheduling.
Initial adapters target supported Clang driver modes, including DXC mode.
Additional compiler drivers require compatible adapters and server implementations.
Arbitrary executables cannot bypass filesystem mediation through argument forwarding.

### Pool configuration and instance lifetime

The proposed default is a host-process pool shared by instances with compatible
compiler identity, launch policy, and pool configuration.
This refines proposal 0005's earlier per-instance pool description.
The accepted out-of-process requirement is unchanged.
Final sharing rules and explicit private-pool support remain open decisions.

Configuration covers worker limits, queue limits, instance shutdown policy,
idle lifetime, and worker replacement policy. Worker count is bounded and configurable,
not fixed to one process per reported processor.
Pools must account for aggregate resources across their instances.
Incompatible configuration requests fail explicitly rather than silently changing an
existing pool's limits. Configuration is immutable while associated work is active.

The initial worker model performs one compilation per process, then exits.
The pool replenishes workers within its configured limits.
Queue admission is bounded. A full queue resolves the submitted job with `QueueFull`
and optional API-level feedback. It does not leave an unresolved cookie.
Launch failure and protocol failure also resolve affected jobs.

Instance shutdown stops its admission and requests cancellation of its jobs.
Other instances sharing a pool continue operating.
Internal instance state remains alive until associated jobs and callbacks are safe
to release. Acquired results remain valid independently of instances and workers.
Pool teardown occurs after its last owner and outstanding work have been released.
The implementation plan must define defaults and bounded shutdown behavior.

### Host filesystem services

Each job has a virtual working directory and an explicit provider configuration.
The host supplies these input mechanisms:

| Mechanism | Purpose |
| --- | --- |
| In-memory file mappings | Associate virtual filenames with copied or retained buffers. |
| Custom filesystem providers | Map virtual path operations to application-managed contents and metadata. |
| Standard host disk provider | Perform approved filesystem access in the host process. |
| Immutable manifest | Optionally describe an input snapshot with lazy content retrieval. |

Layered providers support mixed generated and disk-backed inputs.
The recommended order is explicit mappings, custom providers, then optional disk access.
Provider ordering is explicit configuration, not worker fallback behavior.
Only not found permits fallback. Denied access and I/O failure stop the lookup.
The library must not expose host paths without an authorized provider.

The worker's VFS requests metadata, file contents, and required directory operations.
Requests use virtual paths, not necessarily raw include spellings or absolute paths.
Clang retains responsibility for include search order and relative lookup.
Provider metadata and contents must report stable identity for aliases and repeated access.
The implementation must exercise `#pragma once`, include guards, `__has_include`,
and `#include_next` through this path.

A raw include-spelling adapter is a separate open design choice.
It cannot replace general VFS access for resource headers, response files, or driver discovery.
Its contract requires including-file context and a resulting virtual identity.
The existing preprocessor notification interface does not supply file contents.

### Filesystem boundary

By default, workers perform no direct compilation filesystem I/O.
Executable and dynamic-library loading are deployment operations outside that definition.
Compilation reads, resource headers, response files, configuration, dependency probes,
temporary files, and outputs must use mediated services or worker memory.
Unsupported driver operations fail explicitly instead of falling back to native filesystem access.
Driver discovery and implicit resource lookup require auditing as part of implementation.

Output components travel back to the host as bytes with kind and logical filename.
Optional host helpers materialize selected components at caller-approved paths.
The worker cannot select unrestricted host write destinations.
Host writes already performed cannot be rolled back by job cancellation.

This boundary is an API behavior requirement, not a sandbox guarantee.
A sandbox requires separate OS-specific restrictions on files, processes, and other resources.
The protocol must still treat worker messages as untrusted input.
Message limits, job-scoped authorization, and path policy apply before provider dispatch.

### Cache placement and consistency

Caches live in the host and survive individual worker exits where configured.
The initial implementation uses a per-job lookup cache for contents, metadata,
file identities, and missing paths. Repeated accesses observe pinned versions.
This prevents inconsistent rereads but does not create an atomic filesystem snapshot.

A shared content cache can retain immutable buffers indexed by digest.
Path mappings also require provider namespace identity and revision information.
Explicit in-memory mappings override cached disk mappings.
Missing-path entries require invalidation because new files can change include resolution.
Unrelated provider namespaces never share path-based entries.

Persistent disk-backed caches are an optional host feature.
Configuration includes storage location, size limits, eviction, and durability policy.
Concurrent host processes require an explicit publication and coordination strategy.
Cache retention extends buffer ownership, including its release callback obligation.
Alternatively, a cache copies contents and releases the provider buffer earlier.

A compilation-result cache is separate follow-up work.
Its keys include compiler identity, driver mode, arguments, relevant environment,
input contents, and dependency resolution observations, including missing paths.
Source hashes alone do not validate cached results.
The protocol can expose content identities for deduplicated transfer without requiring
persistent or compilation-result caches in the first implementation.

### IPC transport and messages

Use a portable bidirectional transport abstraction with
[JSON-RPC 2.0](https://www.jsonrpc.org/specification) control messages.
Named pipes or another suitable local transport implement that abstraction per platform.
Transport selection and framing remain implementation-plan decisions.
Existing LLVM JSON and RPC support is preferred over a new parser.

The host dispatches compilation requests and handles reverse filesystem requests.
Each request has a connection-scoped RPC identifier.
Every job-related message also carries the job's cookie.
RPC identifiers match messages. Cookies identify compilation jobs and are not pointers.
Cookies remain unique within the loaded API library's lifetime.
Late messages for terminal jobs cannot reopen those jobs or publish new outputs.

Protocol negotiation must define message-size limits and binary transfer encoding.
JSON control messages alone cannot carry arbitrary artifact bytes unencoded.
Base64 payloads, framed binary transfers, and shared-memory transfers are options.
The first implementation can use copying without changing public buffer ownership.
Shared-memory optimization requires its own mapping and cleanup contract.

### Illustrative protocol exchange

These messages illustrate correlation and status separation, not the final wire schema.
The submitted request is represented by a previously transferred immutable request identifier.
The base64 output contains one example byte, not an actual compiled shader.

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "compile",
    "params": {"job": "42", "request": "request-1"}
}
```

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "filesystem.read",
    "params": {"job": "42", "path": "/src/common.hlsl"}
}
```

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {"job": "42", "identity": "file-7", "revision": "r1", "contents_base64": ""}
}
```

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "job": "42",
        "status": "success",
        "outputs": [
            {"kind": "object", "name": "shader.dxil", "contents_base64": "AA=="}
        ]
    }
}
```

Compilation failure is a completed protocol request with failure status and optional
diagnostic components. JSON-RPC errors describe malformed or unsupported protocol requests.
The host converts worker crashes and broken connections into terminal job errors
without waiting for a response from the failed worker.
Captured stdout and stderr become result components, not worker-created file paths.
Protocol traffic and captured compiler streams require separate framing or channels.

### Callback dispatch and ownership

Host callbacks have no guaranteed thread affinity, ordering across jobs, or concurrency bound.
Provider callbacks receive explicit user data. The host retains provider state before
accepting work and releases it after its final use.
No library locks span user callback execution.
Transport dispatch cannot depend on a caller thread blocked in a synchronous wait.

Successful retained-buffer acceptance transfers one reference and its release obligation.
Rejected transfers leave ownership with the caller.
The release callback runs exactly once after the final use of each accepted reference.
Cancellation, worker failure, and protocol errors do not waive cleanup.
Worker buffers are copies or transport-managed mappings, never host pointer values.

### Cancellation, drain, and failure recovery

Cancellation synchronizes with dispatch to suppress further application-work callbacks
and drops late worker outputs. Already-dispatched callbacks finish normally.
Release callbacks remain mandatory. A terminal completion wins against later cancellation.
A successful cancellation transition resolves the future as canceled.
Workers are interrupted or terminated according to a policy still to be specified.

Drain waits for terminal status, dispatched callbacks, and cleanup of job-owned provider
references. Cache-owned buffers retain independent lifetimes and release obligations.
A timed-out drain does not authorize destroying callback state still in use.
Provider callbacks cannot wait for their own job's completion or drain.
Nested submission requires a scheduling policy that avoids exhausting all workers
with jobs waiting on newly queued dependencies.

Worker failure resolves only affected jobs and triggers bounded replacement.
The initial policy does not automatically retry crashed compilations.
Retries require explicit rules for provider side effects and reproducible input versions.
Host teardown closes transport resources and reclaims outstanding transferred buffers.
Independent results remain available until their final release.

## Implementation planning gates

| Workstream | Required acceptance evidence |
| --- | --- |
| Packaging and negotiation | Relative server discovery works across supported platforms. Incompatible servers fail before dispatch. |
| Jobs and pool | Concurrent instances, bounded admission, launch failure, worker crashes, replacement, and independent shutdown have tests. |
| VFS mediation | Generated and disk-backed files compile together. Worker compilation filesystem access remains mediated. |
| Ownership | Buffer releases occur exactly once across completion, rejection, cancellation, crash, and cache eviction. |
| Protocol | Binary outputs round-trip unchanged. Oversized, malformed, unauthorized, and late messages are rejected. |
| Cancellation and drain | Callback races resolve safely. Waiters complete and late outputs cannot become visible. |
| Caches | Pinned reads, missing-path invalidation, overrides, and provider namespace isolation have tests. |

Before implementation begins, assign owners for the transport, full wire schema,
provider ABI, namespace policy, pool defaults, shutdown timeouts, and driver audit.
Persistent caches, result caches, sandboxing, and raw include-spelling adapters require
separate decisions before entering implementation scope.

## Acknowledgments

[Chris Bieneman](https://github.com/llvm-beanz)

