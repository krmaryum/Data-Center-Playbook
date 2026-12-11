# Data Center Build Checklist

<!--nav-->[← README](../../README.md) · [Roman Urdu](../../roman-urdu/checklists/data-center-build-checklist.md)

Source: Episode 2. Work through these 12 parameters before you build. Notes marked (Added) come from Claude.

## 1. Purpose and size

- [ ] Purpose decided: private, colocation/public, or hyperscale/cloud
- [ ] Size decided: small, mid-size or enterprise
- [ ] Growth target written down (e.g. 5,000 devices now, 15,000 later)

## 2. Location

- [ ] Mild climate, not extreme heat or cold
- [ ] Low earthquake risk
- [ ] Not in a flood zone or near a river
- [ ] Several ISPs and fiber carriers available
- [ ] Good road access for equipment and staff (Added)

## 3. Building design

- [ ] Structural engineer confirms floor load for the future device count
- [ ] Space planned for network, security and monitoring equipment, not just servers

## 4. Tier

- [ ] Target tier chosen, based on the uptime clients will pay for
- [ ] Decide whether to pursue Uptime Institute certification (Added)

## 5. Power

- [ ] At least two utility sources where available
- [ ] Solar as a supplement
- [ ] Several DG gensets with redundancy, plus fuel storage and refuelling contracts (Added)
- [ ] Redundant UPS units (A and B feeds)
- [ ] Dual PDUs in every rack, dual PSUs in every server

## 6. Cooling

- [ ] Central chiller plants with spare capacity
- [ ] Raised floor with perforated grilles in front of racks
- [ ] Hot air exhausted, with hot aisle / cold aisle containment (Added)

## 7. Rack layout

- [ ] Rack positions designed before construction
- [ ] Spacing between racks for airflow
- [ ] Network cables under the floor, power cables on overhead trays, kept apart to avoid EMI

## 8. Network

- [ ] Redundant routers
- [ ] Distributed switches in high availability
- [ ] VLAN segmentation plan
- [ ] Several ISPs
- [ ] Redundant ports, copper and fiber paths

## 9. Fire protection

- [ ] Detection and suppression designed in during construction
- [ ] Pre-action sprinklers and/or clean-agent gas, plus VESDA early detection (Added)

## 10. Physical security

- [ ] CCTV with no blind spots, managed centrally
- [ ] Biometric and/or access cards at each security layer
- [ ] Visitor management: approvals, ID checks, escorts for every visitor

## 11. Monitoring

- [ ] DCIM (or similar) tool with a single console
- [ ] CCTV health, cooling, server health and temperature, rack power, every PDU monitored
- [ ] Alerts go to a staffed 24x7 team (Added)

## 12. Disaster recovery

- [ ] DR site in a different region, built as a replica
- [ ] RTO and RPO agreed for each service
- [ ] DR tested on a schedule (Added)
