# Episode 1: Server Room vs Data Center

<!--nav-->[← README](../../README.md) · [Roman Urdu](../../roman-urdu/episodes/episode-01-server-room-vs-data-center.md)

Lecture: [Data Center Fundamentals and Infrastructure](https://youtu.be/GeCzlpgIgOw) — Vargank Panchal, AS Network Zone.

**Main point:** A server room is not a data center. A startup starts with a dedicated server room in its own office. It moves to a real data center only when projects and revenue justify it, and only after the prerequisites are met.

## The startup story (Teacher)

The teacher uses a made-up startup, *System SLA Technologies Pvt Ltd*.

1. The founder hires HR first, then senior technical staff (L3, SMEs, consultants) who can run future interviews.
2. Hiring reaches about 100 employees. Each needs a laptop or desktop, and they must be managed centrally, not one by one.
3. Central management needs core services: Active Directory, DNS, DHCP, and OS deployment (WDS for Windows, Kickstart for Linux).
4. Those services need servers. Servers need a dedicated, access-controlled room with power, cooling, racks and switches.
5. No revenue yet. Projects come later, and data centers get built around those projects.
6. About 15 to 20 days in, an overloaded power wire burns out. Every server goes down at 6 PM, and the admin stretches the shift until 7:30 PM to restore service.

**Facts from the career intro (Teacher):**

- Big IT companies run thousands of servers, not 200 to 300. More servers means more specialised roles: database, development, testing, security, patching.
- Day-to-day running is harder than the build. Most of the problems show up when the environment runs 24x7.

## Lessons from the outage story

The outage came from a single power path with no backup. It was not a server fault. The wire feeding the server room was overloaded and burned out. The utility feed went straight from the grid (BSES, Delhi in the example) to the racks, so one fault took down everything for about 90 minutes.

| What went wrong | Lesson | Fix |
| --------------------------- | ------------------------------------- | ------------------------------------- |
| Wiring not sized for the server load | Plan electrical capacity before adding servers | Electrician-rated dedicated circuit, load calculation |
| One utility feed, no UPS | Every component needs redundancy (Teacher) | UPS, then generator plus ATS, then a second utility feed |
| Unplanned shutdown of every server | Modern OSes recover better than Windows Server 2003 did. Boot repair (BCD) only works if you have restore points (Teacher) | Tested backups and restore points; UPS-triggered graceful shutdown |
| One admin, no handover, shift stretched | A small team means overtime during incidents (Teacher) | On-call rota, runbooks, escalation contacts |
| Staff called the server room a "data center" | Small companies blur the two, and that hides the risks (Teacher) | Be honest about which you have and what it can survive |

## Teams and roles

Plan these roles as the company grows. The teacher says a later episode will cover L1/L2/L3 roles in detail.

| Role | Responsibility | Allowed in server room |
| ------------------------------- | ------------------------------------------- | -------------------------- |
| HR | Hiring; first hires in the story | No |
| L1 admin | User management, tickets, basic checks | Usually escorted |
| L2 admin | Server and network operations, patching, monitoring | Yes |
| L3 admin / SME / consultant | AD design and recovery, architecture, interviewing new engineers | Yes |
| Network admin | Switches, routers, firewalls, load balancers | Yes |
| Security admin | Access control, compliance, security tooling | Yes |
| Database, developer, tester, patching teams | Project work as the business wins clients | No; they work remotely on the servers |

## Topics the teacher promised for later

Key parameters for a new build, security compliance, server monitoring, network monitoring, data center tiers, data center components, L1/L2/L3 roles, and the journey from data center to cloud.
