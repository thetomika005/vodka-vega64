# Vega 64 compatibility investigation

## Status

This branch is an investigation, not a confirmed Vega 64 compatibility fix.

The source report is [upstream issue #95](https://github.com/cgz12345/vodka-legacy/issues/95). It reports a crash while loading on an AMD Radeon RX Vega 64 system with an Intel i7-9700, 16 GB system RAM, and the game installed on an HDD. The report links a LARP log and has follow-up discussion.

## Evidence boundary

The report establishes that loading fails on at least one Vega 64 configuration. It does not, by itself, establish whether the failure is caused by stream-budget pressure, resource residency, shader compilation, queue synchronization, or a device/driver compatibility issue.

Related [RX 570 issue #97](https://github.com/cgz12345/vodka-legacy/issues/97) documents a different Polaris/GCN4 failure involving shadow-copy desynchronization and device removal. It is useful context, but it is not evidence that Vega 64 has the same root cause.

The repository's contributor guide warns against reducing mesh-emulation scratch allocations on 6–8 GB GPUs and documents separate diagnostic switches for queue serialization, sparse mappings, and mesh batching. Those controls must not be changed together or promoted as player workarounds without evidence.

## Guardrails

- Do not add a Vega 64 executable hash or hook offsets without the exact executable fingerprint and verified instruction metadata.
- Do not relax AMD shader compatibility defaults, including the first-lane and live-quad workarounds.
- Do not claim Vega 64 support based only on CI or another AMD GPU.
- Do not commit game binaries, assets, player logs, or compiled shader caches.
- Keep diagnostic experiments separate and change one variable at a time on developer-controlled hardware.

## Next engineering steps

1. Inspect the linked #95 log and its discussion to identify the last successful initialization phase and any D3D12/DRED error.
2. Trace the matching current Vodka 0.7.6 resource creation, residency, and queue-submit paths rather than editing the archived LARP implementation.
3. Add a minimal regression test for any confirmed invariant violation (for example, budget arithmetic, fence dependency ordering, or resource retirement).
4. Run the existing Windows sync workflow and runtime regression suite.
5. Mark Vega 64 compatibility as improved only after a real Vega 64 gameplay validation; otherwise report the precise remaining limitation.

## Current conclusion

No safe runtime change is justified by the issue title and short report alone. This file records the evidence and prevents an unverified workaround from being mistaken for a fix.
