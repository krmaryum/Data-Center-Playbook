# Server Room Build Checklist

<!--nav-->[← README](../../README.md) · [Roman Urdu](../../roman-urdu/checklists/server-room-build-checklist.md)

Source: Episode 1. A first server room needs five things: dedicated space, clean power, enough cooling plus a spare, racks, and redundant switching.

## Space and access

- [ ] A dedicated room inside your office, locked, with entry only for server, network and security admins (Teacher)
- [ ] Access log or badge reader at the door (Added)
- [ ] No water pipes overhead, raised floor or cable trays, fire extinguisher rated for electrical fires (Added)

## Power

- [ ] Dedicated circuit sized by a licensed electrician for the full planned load, plus headroom (Added; the outage story shows why)
- [ ] Online UPS sized for the load, with enough runtime to shut down cleanly or bridge to a generator (Added)
- [ ] Generator with an automatic transfer switch, once uptime matters to clients (Added)
- [ ] Dual-PSU servers, each PSU on a different PDU fed by a different circuit (Added)

## Cooling

- [ ] Work out heat output from the servers and size the ACs to match (Teacher)
- [ ] Install one more AC than you need (N+1). If three are enough, fit four (Teacher)
- [ ] Rotate which AC rests every few hours so wear is even and the spare is known to work (Teacher)
- [ ] Temperature and humidity sensors with alerts (Added)

## Racks

- [ ] Standard rack is 42U (42 rack units). Leaving a gap between 1U devices fits about 24 devices (Teacher)
- [ ] Use at least two racks and split servers between them, e.g. 8 and 7, never everything in one rack (Teacher)
- [ ] Put paired servers (DC1/DC2, DNS1/DNS2) in different racks (Added)

## Network

- [ ] L2 or L3 switches, one per rack, linked to each other for redundancy (Teacher)
- [ ] Routers, firewalls and load balancers as needed (Teacher)
- [ ] Label every cable and keep a port map (Added)

The teacher notes that startups often cut costs here and run everything through a single switch at first. That's acceptable early, as long as you know which single points of failure you're accepting.
