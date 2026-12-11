# Tiers, Redundancy and Metrics (Added)

<!--nav-->[← README](../../README.md) · [Roman Urdu](../../roman-urdu/reference/tiers-redundancy-and-metrics.md)

This is the standard view of tiers. The teacher's own explanation, which ties tiers to company size, is in [Episode 2](../episodes/episode-02-data-center-design-and-planning.md). Both agree on the main idea: higher tiers mean more redundancy.

**Uptime Institute tiers** are the most widely used way to rate how resilient a facility is. TIA-942 uses a similar scale, called Rated 1 to 4.

| Tier | Design | Typical availability | Downtime per year (approx.) | Maintenance without shutdown |
| ------------------ | ------------------------------------ | ------------ | ---------------- | ----------------- |
| I: Basic | One power and cooling path, no redundant parts (N) | 99.671% | ~28.8 hours | No |
| II: Redundant components | One path, spare UPS/cooling units (N+1) | 99.741% | ~22 hours | Partly |
| III: Concurrently maintainable | Multiple paths, one active; any part can be serviced live | 99.982% | ~1.6 hours | Yes |
| IV: Fault tolerant | Multiple active paths (2N or 2N+1); survives any single fault | 99.995% | ~26 minutes | Yes |

Episode 1's server room was below Tier I: no UPS, no generator.

## Redundancy shorthand

- **N** = exactly what the load needs, no spare.
- **N+1** = one spare unit. The teacher's "four ACs when three are enough" is N+1 cooling.
- **2N** = a full duplicate system, e.g. two separate UPS chains (A feed and B feed).
- **2N+1** = a full duplicate plus a spare.

## Metrics every data center business tracks

- **PUE (Power Usage Effectiveness)** = total facility power ÷ IT equipment power. 1.0 is perfect. Lower means less energy lost to cooling and power conversion.
- **Uptime / SLA %**: what you promise clients, and the penalties if you miss it.
- **Power density (kW per rack)**: decides your cooling design. AI/GPU racks need far more than traditional servers.
- **MTTR (mean time to repair)**: how fast you recover. Episode 1's outage had an MTTR of about 90 minutes.

## Teacher's tiers vs the standard

| Tier | Teacher (Episode 2) | Uptime Institute standard |
| ---- | ---------------------------------------------- | -------------------------------------------------- |
| 1 | ~40 to 50 users, no redundancy | Basic capacity, single path, no redundant parts (N) |
| 2 | ~100 to 500 users; 2 UPS, dual PDU/PSU, 2 ISPs | Redundant components (N+1), still a single path |
| 3 | Mid-size MNC; "2 + N" (2 active + 1 spare) | Concurrently maintainable: N+1 with multiple paths |
| 4 | Large enterprise; "2N + 2" (2 spares) | Fault tolerant: 2N or 2N+1, compartmentalized |

Tiers rate the facility, not the size of the company using it.

## RTO and RPO

- **RTO (Recovery Time Objective):** the longest a service may be down before it must be back.
- **RPO (Recovery Point Objective):** how much data, measured in time, you can afford to lose. An RPO of 15 minutes means backups or replication at least every 15 minutes.
