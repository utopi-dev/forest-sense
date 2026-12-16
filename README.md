# Forest Sense

**Long-term sensory data collection platform** for Utopi.dev.

Forest Sense connects existing research practitioners and provides a reliable platform for long-term storage of well-collected forest sensor data.

## Goals

- Connect research practitioners working on forest sensing and environmental monitoring.
- Build systems that make it harder to tamper with collected data (a future selling point and part of **utopi-forensics**).
- Store data in ways that are resilient to tampering. Simple approaches like regular backups + comparison are a baseline; we will systematically explore stronger integrity guarantees as part of the project.
- Support long-term, high-quality data collection that researchers can trust and reuse.

## Context within Utopi

This project has deliberate crossover with:
- **Captains Log** app
- **utopi-forensics** app

Shared concerns include how data is stored and how that storage can be made more resilient to tampering. Thinking through integrity, provenance, and verification is core to what we do.

## Status

Early stage. Timeline is flexible. Current focus is on defining requirements, surveying existing standards, and sketching architecture before implementation.

## Next Steps

1. Define what “well-collected” means (sensor types, metadata, quality checks, provenance).
2. Survey existing standards and platforms (e.g. SensorThings API, OGC, current forest monitoring networks).
3. Outline high-level architecture for ingestion, storage, access, and researcher interfaces.
4. Identify initial research practitioners or networks to engage.
5. Explore concrete techniques for tamper resistance (hashing, append-only logs, multi-party verification, etc.).

---

Part of [Utopi.dev](https://github.com/utopi-dev).