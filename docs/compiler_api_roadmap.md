---
title: Compiler API Implementation Roadmap
---

# Compiler API Implementation Roadmap

This roadmap organizes compiler API implementation for contributors and reviewers.
It defines dependencies, decision gates, deliverables, and acceptance evidence.
Milestones describe planned work, not completed implementation or approved API declarations.

## Design References

* [Proposal 0005: Out-of-process hosting](../proposals/0005-inproc-outofproc-compiler-api-support.md)
  establishes the accepted hosting direction.
* [Proposal 0008: Public API](../proposals/0008-c-interface-compiler-library.md#architecture)
  defines proposed ownership, job, output, and filesystem contracts.
* [Proposal 0012: Server architecture](../proposals/0012-outofproc-compiler-api-architecture.md)
  defines proposed worker hosting, IPC, deployment, and filesystem mediation.

The proposals remain the source of design contracts. This roadmap organizes delivery
without freezing their illustrative declarations or protocol examples.
Contract changes require corresponding proposal updates before dependent implementation lands.

## Initial Release Scope

The initial release provides a portable C compilation API with these capabilities:

* UTF-8 strings and source text, with explicit sizes for binary buffers.
* Thread-safe instances and immutable requests built through driver-specific argument APIs.
* Retained asynchronous jobs with unique cookies, polling, waiting, and optional result feedback.
* Result-owned linked lists of output components, including object bytes and diagnostic text.
* Copied or retained inputs, with exactly-once release callbacks for accepted retained references.
* A configurable, bounded worker process pool and relative server discovery.
* Host-mediated VFS access supporting in-memory mappings, custom providers, and optional disk access.
* Cancellation, drain, shutdown, crash containment, and per-job lookup caching.

Linking, validation, reflection inspection, container manipulation, and editor services
are outside this release. Compilation can emit artifacts consumed by those services.
VFS mediation does not promise an operating-system sandbox.

## Delivery Model

Milestones advance through proposed, ready, in progress, and complete states.
All milestones currently have proposed status. Calendar estimates follow owner assignment
and closure of prerequisite decisions.

Each milestone needs a named implementation owner and reviewer before work starts.
The owner records issue links, implementation changes, and acceptance evidence.
Completion requires the exit criteria below, not only merged implementation code.

| Milestone | Outcome | Dependencies | Accountable Role |
| --- | --- | --- | --- |
| M0 | Reviewed contracts and build boundaries | None | API and architecture maintainers |
| M1 | Jobs, requests, ownership, and results | M0 | API runtime owner |
| M2 | Negotiated server connection and bounded pool | M1 | Server and transport owner |
| M3 | First host-VFS compilation through the C API | M2 | Driver and filesystem owners |
| M4 | Complete output and shutdown lifecycle | M3 | API runtime and server owners |
| M5 | Filesystem consistency and boundary evidence | M4 | Filesystem and test owners |
| M6 | Portable packaging and release readiness | M5 | Platform and release owners |
| M7 | Measured cache and transport improvements | M6 | Performance and cache owners |

Roles are placeholders, not assignments to individuals.
M7 is follow-up work and does not block the initial release at M6.

## Decision Register

M0 resolves the following decisions before dependent production implementation begins.
Each decision needs a named owner, reviewed proposal text, and a linked tracking issue.
An isolated prototype cannot establish a public contract by default.

| Decision | Required Resolution | Review Roles |
| --- | --- | --- |
| D1: Build and deployment | LLVM targets, header location, export naming, server executable form, and library-relative installation layout. | Build and platform maintainers |
| D2: C ABI | Minimum C version, linkage guards, version negotiation, structure extension rules, and complete object configuration declarations. | API maintainers |
| D3: Requests and drivers | Initial driver modes, argument builders, target selection, environment allowlist, and immutable request construction. | Driver maintainers |
| D4: Filesystem providers | Provider ABI, ordering, identity, revisions, UTF-8 filename mapping, case rules, and directory operations. | Filesystem maintainers |
| D5: Pool policy | Sharing rules, configuration compatibility, worker and queue defaults, fairness, idle lifetime, and instance shutdown modes. | Runtime maintainers |
| D6: Cancellation | Dispatch synchronization, terminal-state races, worker termination, drain timeouts, and nested-submission deadlock rules. | Runtime and concurrency reviewers |
| D7: IPC | Platform transports, framing, complete wire schema, binary encoding, size limits, authorization, and compatibility handshake. | Server and platform maintainers |

The recommended provider order is explicit mappings, custom providers, then optional
host disk access. Review D4 before treating that order as a default.
A raw include-spelling adapter is not required for the initial VFS provider contract.

## Milestones

### M0: Contracts and Integration Boundaries

1. Assign implementation owners and reviewers for D1 through D7.
2. Resolve the decision register and update the proposals with reviewed contracts.
3. Define initial platform and driver support matrices, including target availability.
4. Define the library, server, test targets, and packaging boundaries in LLVM.
5. Add complete C declarations for instances, pools, requests, providers, buffers, jobs, and results.

Exit criteria: reviewers approve the ownership table, job state machine, wire schema,
and platform matrix. Headers compile independently as C and C++ on that matrix.
No illustrative declaration is treated as an established ABI without review.

### M1: API Runtime and Ownership

1. Implement immutable requests with copied arguments and explicit retained-buffer acceptance.
2. Implement reference-counted instances, jobs, cookies, status, and result acquisition.
3. Implement polling and timed waiting using a deterministic test executor.
4. Implement immutable linked output components and independent result references.
5. Add fault injection for allocation failure, rejected submission, and optional feedback.

Exit criteria: concurrent waiters observe one terminal state.
Cookies exist before submission and are not reused during the loaded library's lifetime.
Submission failure remains inspectable without requiring a result allocation.
Repeated acquisition works, and results outlive job and instance handles.
Accepted retained references receive exactly one release callback.
Rejected ownership transfers remain the caller's responsibility.

### M2: Server, Transport, and Process Pool

1. Implement library-relative server discovery and the compatibility handshake.
2. Implement the reviewed bidirectional transport and binary transfer format.
3. Implement bounded admission, configurable worker limits, and instance-to-pool association.
4. Implement one compilation per worker process and bounded worker replacement.
5. Exercise the protocol and scheduler with controlled test workers before connecting real compilation.

Exit criteria: incompatible servers fail before dispatch.
Queue saturation returns a terminal admission error for the existing job.
Launch failure, broken connections, and worker crashes resolve affected waiters.
Unrelated jobs and instances continue operating after one worker fails.
Malformed, oversized, unauthorized, and late messages cannot publish outputs or dispatch provider work.
Compiler streams cannot be mistaken for protocol traffic.

### M3: First End-to-End Compilation

1. Implement the selected initial driver adapters and argument builders.
2. Connect compiler input access to the host-mediated VFS.
3. Implement in-memory mappings, custom providers, and an explicitly enabled host disk provider.
4. Retain provider state and accepted buffers across asynchronous execution and IPC transfer.
5. Return object bytes and diagnostics through result-owned components.
6. Add complete C examples for in-memory, disk-backed, and mixed-input compilation.

Exit criteria: one C client compiles a virtual source with a generated include and
retrieves object bytes without requiring source or output files on disk.
A second test combines a buffer override with host disk inputs.
Invalid source returns failure status and available diagnostic components.
Driver adapters reject operations that bypass the reviewed filesystem contract.

This milestone is the first usable vertical slice, not the release gate.
Its examples must avoid unimplemented cancellation or shutdown guarantees.

### M4: Outputs, Cancellation, and Shutdown

1. Capture all supported compilation outputs, including multiple components of the same kind.
2. Implement host-side output materialization at caller-approved paths.
3. Implement cancellation synchronization and late-output rejection.
4. Implement drain, worker termination, configurable instance shutdown, and pool teardown.
5. Test completion races, callback dispatch races, worker failure, and nested submission.

Exit criteria: binary outputs round-trip unchanged, with names and byte counts preserved.
Cancellation suppresses further application-work callbacks after dispatch synchronization.
Already-dispatched callbacks finish, and mandatory release callbacks still execute.
Drain establishes the documented cleanup boundary without invalidating independently retained results.
A drain timeout never authorizes destroying callback state still in use.
Instance shutdown does not cancel another instance's jobs.
Tests detect leaked buffers, handles, and orphaned worker processes.

### M5: Filesystem Consistency and Boundary Tests

1. Implement per-job pinning for observed contents, metadata, identities, and missing paths.
2. Exercise relative includes, aliases, include guards, `#pragma once`, `__has_include`, and `#include_next`.
3. Test provider ordering, denied access, I/O failures, and explicit in-memory overrides.
4. Audit driver discovery, resource headers, response files, configuration, temporary files, and output creation.
5. Instrument worker filesystem operations and add regression tests for unmediated compilation access.

Exit criteria: repeated lookups observe pinned versions within a job.
Tests distinguish per-job pinning from an atomic filesystem snapshot.
Only not found permits provider fallback. Denied access cannot fall through to disk.
Virtual working directories do not require process-wide `chdir`.
Worker compilation performs no direct filesystem I/O beyond the documented executable-loading boundary.
Unsupported operations fail instead of silently enabling native filesystem access.

### M6: Portability, Packaging, and Release

1. Run the acceptance suite across the platform and driver matrices selected in M0.
2. Test installed packages after relocation, including library-relative server discovery.
3. Test non-ASCII UTF-8 names, native filename mapping, and platform-specific path rules.
4. Run supported memory and concurrency sanitizers against lifecycle and callback stress tests.
5. Document configuration defaults, compatibility, ownership, errors, shutdown, and executable deployment.
6. Publish baseline measurements for startup, queueing, compilation, IPC, and peak memory.

Exit criteria: CI covers every declared supported platform and driver combination.
Installed C and C++ clients work without a source-tree layout or server discovery through `PATH`.
Failure injection covers allocation, admission, transport, provider, worker, cancellation, and shutdown paths.
Release reviewers accept the API compatibility policy and all required acceptance evidence.

### M7: Optional Performance Work

1. Measure filesystem callback counts, transferred bytes, cache hit rates, and compilation latency.
2. Evaluate shared immutable content caching with provider namespace and revision isolation.
3. Specify persistent cache publication, invalidation, storage limits, eviction, and cross-process coordination.
4. Evaluate framed binary or shared-memory transfer against the initial copying implementation.
5. Evaluate compilation-result caching using complete dependency observations, including missing paths.

Exit criteria: each enabled optimization has correctness tests and measured benefits.
In-memory overrides beat cached disk mappings.
Buffer retention and release obligations remain explicit across cache eviction and job drain.
Compilation-result cache keys include compiler identity, driver mode, arguments, environment,
contents, and dependency resolution. Content hashes alone are insufficient.

Persistent caching and result caching require separate review before implementation.
OS sandboxing, immutable input snapshots, and include-spelling adapters also require separate scope decisions.

## Tracking and Completion

Create one tracking issue per milestone and separate issues for D1 through D7.
Record the following fields in each milestone issue:

* Named implementation owner and reviewer.
* Prerequisite decisions and milestone dependencies.
* Linked implementation changes and proposal updates.
* Platform-specific limitations and unresolved risks.
* Test results and acceptance evidence for every exit criterion.

Keep deferred features separate from the initial release checklist.
When a decision changes an accepted contract, update its proposal before revising dependent tasks.
