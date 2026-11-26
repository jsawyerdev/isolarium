# Isolarium

> Status: concept repository - future work

A controlled comparison laboratory for workload isolation technologies.

## Objective

Evaluate competing sandbox and virtualisation systems against identical workloads and explicit isolation criteria.

## Proposed scope

- Define reproducible workload suites
- Measure startup, memory, throughput, and compatibility
- Exercise isolation boundaries
- Publish comparable evidence and limitations

## Technical direction

gVisor, Firecracker, Kata Containers, QEMU, and Linux observability tooling.

The technologies above are candidates, not commitments. Selection will follow evidence from the smallest useful prototype.

## Open questions

- What observable result would make the first prototype useful?
- Which assumptions need controlled experiments before implementation?
- What independent oracle can determine whether an experiment succeeded?
- What is the smallest reproducible dataset or workload?

## Repository status

This repository reserves the project identity and records the initial concept. It contains no production implementation, published roadmap, or stable API.
