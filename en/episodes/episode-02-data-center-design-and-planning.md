# Episode 2: Data Center Design and Planning

<!--nav-->[← README](../../README.md) · [Roman Urdu](../../roman-urdu/episodes/episode-02-data-center-design-and-planning.md)

Lecture: [Data Center Design and Planning](https://youtu.be/AXnvRehvsjE) — Vargank Panchal, AS Network Zone.

**Main point:** An office server room works for running your own company, but it can't scale to client projects. Once a client asks for something like 1,000 servers, you need a real data center, planned against a checklist of key parameters before anything is built.

## Tour of the server room (Teacher)

The teacher filmed inside the System SLA server room to show what a server room looks like. Many freshers mistake a room like this for a data center.

| Item | What he has | Weakness |
| -------- | ------------------------------------------------- | ------------------------------------------- |
| Location | 4th floor of the office building, 5 racks, about 12 servers per rack plus network devices | Limited space; floor not designed for heavy load |
| Floor | Ordinary tiles, same as a house | No raised floor, so no underfloor cooling or cabling |
| Access | Good lock, keys with a few team members, offline paper log register | No CCTV yet; no access cards |
| Cooling | 3 wall-mounted ACs where 2 are enough, set to 18°C | Hot air stays in the room; no exhaust |
| Monitoring | PRTG tool watches server utilization | No temperature or environment monitoring |
| Power | Online UPS with 8 hours of backup, charged from BSES; small DG generator to recharge the UPS | Only one UPS. If it fails, the whole room goes down |

**Why limit access (Teacher):** The first threat is your own employees, not hackers. An unauthorized visitor brings dust in on their shoes, and dust can damage servers.

**Why 18°C instead of 22°C (Teacher):** Guidelines allow up to 22°C, but he never goes there. In a closed room, the server heat has nowhere to go. If the ACs fail at 22°C, the room reaches 24 to 28°C quickly and hardware can be damaged. A lower setpoint buys time. For a small server room he suggests 16 to 19°C.

**The four server room weaknesses (Teacher):**

1. Security: risk of unauthorized entry.
2. Environment: cooling is hard to keep right, and hot air is not removed.
3. Monitoring: servers are watched, but not the room.
4. Power: one UPS failure takes down everything.

## Why the server room can't grow (Teacher)

Sales and consulting staff (MBA, ITIL and PMP backgrounds) win projects from companies like IBM, TCS and Infosys. If a project needs 1,000 servers, the server room fails on four counts:

1. Not enough space.
2. Not enough cooling.
3. The 4th floor may not bear the weight.
4. The existing power wiring wasn't built for that load.

The plan: keep the server room for System SLA's own internal services, and build a data center for client projects. A server room uses no tier concept at all.

## The 12 key parameters for building a data center (Teacher)

The teacher says each of these parameters also has its own job roles. The more a data center grows, the more jobs it creates.

| # | Parameter | Key points |
| ---- | -------------------------- | ----------------------------------------------------------------------- |
| 1 | Purpose and size | Private (your own hardware; reuse it per client project and wipe it after), colocation/public, or hyperscale/cloud. Decide small, mid-size or enterprise |
| 2 | Location | Mild weather, low earthquake risk, no flood zone or riverbank, several ISPs available, good network reach |
| 3 | Building design | The floor must bear future load, e.g. 5,000 devices growing to 15,000. Plan for network, security and monitoring gear, not just servers |
| 4 | Tiers | Tier 1 to 4, set by how much redundancy you build in (see below) |
| 5 | Power infrastructure | Several power sources: grid utility, solar, several redundant DG gensets, redundant UPS units. Dual PDUs per rack and dual PSUs per server |
| 6 | Cooling | Central chiller plants (plant 1, 2, 3), not wall ACs. Raised floor with grilles: cold air rises from below, hot air is removed |
| 7 | Rack layout | Design the layout before building. Leave spacing so heat doesn't build up. Network cables come up through the floor; power runs on overhead trays. Keeping them apart avoids EMI |
| 8 | Network | Redundant routers and distributed switches in high availability, VLAN segmentation, several ISPs, redundant ports, copper and fiber |
| 9 | Fire protection | Sprinklers and the red fire pipelines, installed while the building is constructed |
| 10 | Physical security | CCTV with no blind spots, managed centrally; biometric and/or access cards at each layer; visitor management with escorts (5 visitors means 5 to 10 escorts) |
| 11 | Monitoring | Monitor everything: CCTV, cooling, server health and temperature, rack power, every PDU. A DCIM tool gives one console for all of it |
| 12 | Disaster recovery (DR) | Even Tier 4 isn't 100% safe. Keep a replica DR site in a different region (Chennai DC, so not Chennai or Bangalore for DR; think Uttarakhand or abroad). Avoid colocation providers with no DR site |

## Colocation, as the teacher explains it

Colocation means a public data center that sells its services to others. Delhi NCR examples he gives: Sify and Yotta, and Jio is planning one.

His example: to teach VMware or Nutanix, AS Network Zone needs powerful servers. One server costs about ₹10 to 12 lakh, which doesn't pay off for a small training batch. Renting server capacity from a public data center is cheaper.

## Tiers, as the teacher explains them

| Tier | Typical company (Teacher) | Redundancy (Teacher) |
| ------ | -------------------------------------- | --------------------------------------------------------- |
| Tier 1 | Small organization, about 40 to 50 users | None. One failure in power or cooling takes everything down, like the server room |
| Tier 2 | About 100 to 500 users | Some: 2 UPS units feeding dual PDUs and dual-PSU servers, extra ACs, 2 ISPs (e.g. Jio and Tata) |
| Tier 3 | Mid-size MNC, thousands of users | "2 + N": two active units plus one spare, e.g. 3 UPS, 3 ISPs |
| Tier 4 | Large enterprise | "2N + 2": two spares for everything |

There is no Tier 0. In his experience, most of his students' companies run Tier 3 data centers, and some run Tier 4.

## Added notes (Claude)

- **Tiers aren't defined by company size.** The Uptime Institute rates a facility's infrastructure, not how many users it serves. A 50-person company can rent space in a Tier III facility. Standard shorthand: Tier II = N+1 components; Tier III = concurrently maintainable (N+1 with multiple power and cooling paths); Tier IV = fault tolerant (2N or 2N+1). The teacher's "2+N" and "2N+2" are his own shorthand. See [Tiers, Redundancy and Metrics](../reference/tiers-redundancy-and-metrics.md) for the standard table.
- **Colocation, strictly:** you rent space, power, cooling and connectivity and bring your own hardware. Renting a provider's server is dedicated (bare-metal) hosting or cloud. Many providers sell both, which is why the terms blur.
- **Temperature:** ASHRAE's recommended server inlet range is 18 to 27°C. Data centers can run warmer than a server room because hot air is removed (hot/cold aisle containment). The teacher's low setpoint makes sense for a closed room without containment.
- **UPS runtime:** an 8-hour UPS is unusual. Data centers size UPS for minutes, just long enough for generators to start and take the load.
- **Fire suppression:** water damages servers. Data halls usually use pre-action sprinklers (pipes stay dry until smoke is detected) and/or clean-agent gas (FM-200, Novec 1230 or inert gas), plus very early smoke detection (VESDA).
- **Cable routing:** network under the floor and power overhead is one good layout. Many newer data centers run both overhead in separate trays. The principle is separation. Fiber isn't affected by EMI.
- **Solar:** panels usually last 25 years or more, while inverters and batteries need replacing sooner. Solar can supplement the grid but can't carry a data center alone.
- **RTO and RPO** (the teacher skipped these and offered a session if viewers ask). **RTO (Recovery Time Objective)** is how long a service may be down before it must be back. **RPO (Recovery Point Objective)** is how much data, measured in time, you can afford to lose. An RPO of 15 minutes means backups or replication at least every 15 minutes.

## Coming next (Teacher)

Episode 3: the major components used inside a data center.
