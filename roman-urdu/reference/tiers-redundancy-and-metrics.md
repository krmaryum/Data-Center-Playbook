# Tiers, Redundancy aur Metrics (Added)

<!--nav-->[← README](../../README-roman-urdu.md) · [English](../../en/reference/tiers-redundancy-and-metrics.md)

Yeh tiers ka standard nazariya hai. Teacher ki apni wazahat, jo tiers ko company ke size se jorti hai, [Episode 2](../episodes/episode-02-data-center-design-and-planning.md) mein hai. Dono is asal baat par mutafiq hain: tier jitna ooncha, utni zyada redundancy.

**Uptime Institute tiers** kisi facility ki mazbooti naapne ka sab se aam tareeqa hain. TIA-942 bhi isi tarah ka scale use karta hai, jise Rated 1 se 4 kehte hain.

| Tier | Design | Aam availability | Saal mein downtime (takreeban) | Baghair band kiye maintenance |
| ----------- | --------------------------- | ------ | ------ | ------ |
| I: Basic | Power aur cooling ka aik path, koi redundant parts nahi (N) | 99.671% | ~28.8 ghante | Nahi |
| II: Redundant components | Aik path, spare UPS/cooling units (N+1) | 99.741% | ~22 ghante | Kuch had tak |
| III: Concurrently maintainable | Kai paths, aik active; har part live hote hue service ho sakta hai | 99.982% | ~1.6 ghante | Haan |
| IV: Fault tolerant | Kai active paths (2N ya 2N+1); kisi bhi aik kharabi ko bardasht kar leta hai | 99.995% | ~26 minute | Haan |

Episode 1 ka server room Tier I se bhi neeche tha: na UPS, na generator.

## Redundancy ki shorthand

- **N** = sirf utna jitna load ko chahiye, koi spare nahi.
- **N+1** = aik spare unit. Teacher ka "teen kaafi hon to chaar AC" N+1 cooling hai.
- **2N** = poora doosra system, maslan do alag UPS chains (A feed aur B feed).
- **2N+1** = poora doosra system aur aik spare.

## Metrics jo har data center business dekhta hai

- **PUE (Power Usage Effectiveness)** = poori facility ki bijli ÷ IT equipment ki bijli. 1.0 behtareen hai. Kam number ka matlab cooling aur power conversion mein kam bijli zaya.
- **Uptime / SLA %:** jo aap clients se wada karte hain, aur na poora karne par penalty.
- **Power density (kW per rack):** is se cooling ka design tay hota hai. AI/GPU racks ko aam servers se kahin zyada chahiye.
- **MTTR (mean time to repair):** kitni jaldi recover karte hain. Episode 1 ke outage ka MTTR takreeban 90 minute tha.

## Teacher ke tiers aur standard ka muqabla

| Tier | Teacher (Episode 2) | Uptime Institute standard |
| ---- | -------------------------------- | -------------------------------- |
| 1 | ~40 se 50 users, koi redundancy nahi | Basic capacity, aik path, koi redundant part nahi (N) |
| 2 | ~100 se 500 users; 2 UPS, dual PDU/PSU, 2 ISPs | Redundant components (N+1), ab bhi aik path |
| 3 | Mid-size MNC; "2 + N" (2 active + 1 spare) | Concurrently maintainable: N+1, kai paths ke saath |
| 4 | Bari enterprise; "2N + 2" (2 spare) | Fault tolerant: 2N ya 2N+1, compartmentalized |

Tiers facility ko rate karte hain, use karne wali company ke size ko nahi.

## RTO aur RPO

- **RTO (Recovery Time Objective):** service zyada se zyada kitni der band reh sakti hai.
- **RPO (Recovery Point Objective):** waqt ke hisaab se kitna data kho sakte hain. 15 minute RPO ka matlab har 15 minute mein kam az kam aik backup ya replication.
