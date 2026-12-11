# Episode 2: Data Center Design aur Planning

<!--nav-->[← README](../../README-roman-urdu.md) · [English](../../en/episodes/episode-02-data-center-design-and-planning.md)

Lecture: [Data Center Design and Planning](https://youtu.be/AXnvRehvsjE) — Vargank Panchal, AS Network Zone.

**Asal baat:** Office ka server room apni company chalane ke liye theek hai, lekin client projects ke liye barh nahi sakta. Jab koi client 1,000 servers maange, to asal data center chahiye, jo kuch bhi banane se pehle key parameters ki checklist ke mutabiq plan ho.

## Server room ka tour (Teacher)

Teacher ne System SLA ke server room ke andar se video banayi taake dikhayein ke server room kaisa hota hai. Bahut se freshers aise room ko data center samajh lete hain.

| Cheez | Un ke paas kya hai | Kamzori |
| ----- | ----------------------------- | --------------------------- |
| Jagah | Office building ki 4th floor, 5 racks, har rack mein takreeban 12 servers aur network devices | Jagah kam; floor bhaari load ke liye design nahi |
| Farsh | Aam tiles, ghar jaisi | Raised floor nahi, is liye neeche se cooling ya cabling nahi |
| Access | Acha lock, chabiyan chand team members ke paas, offline register | Abhi CCTV nahi; access cards nahi |
| Cooling | 3 wall ACs jahan 2 kaafi hain, 18°C par set | Garam hawa room mein hi rehti hai; bahar nahi nikalti |
| Monitoring | PRTG tool servers ka utilization dekhta hai | Temperature ya room ki monitoring nahi |
| Power | Online UPS 8 ghante backup ke saath, BSES se charge; UPS recharge karne ke liye chhota DG generator | Sirf aik UPS. Woh kharab hua to poora room band |

**Access kyun limit karein (Teacher):** Pehla khatra apne hi employees hain, hackers nahi. Koi bhi unauthorized shakhs joote ke saath dust le aata hai, aur dust servers ko nuqsan de sakti hai.

**22°C ke bajaye 18°C kyun (Teacher):** Guidelines 22°C tak ijazat deti hain, lekin woh kabhi wahan nahi jate. Band room mein server ki garmi kahin nahi jati. Agar 22°C par ACs band ho jayein to room jaldi 24 se 28°C tak pohanch jata hai aur hardware ko nuqsan ho sakta hai. Kam setpoint waqt deta hai. Chhote server room ke liye woh 16 se 19°C suggest karte hain.

**Server room ki chaar kamzoriyan (Teacher):**

1. Security: unauthorized entry ka khatra.
2. Environment: cooling theek rakhna mushkil, aur garam hawa nahi nikalti.
3. Monitoring: servers dekhe jate hain, lekin room nahi.
4. Power: aik UPS fail hua to sab band.

## Server room barh kyun nahi sakta (Teacher)

Sales aur consulting staff (MBA, ITIL aur PMP wale) IBM, TCS aur Infosys jaisi companies se projects laate hain. Agar kisi project ko 1,000 servers chahiye, to server room chaar wajah se fail hota hai:

1. Jagah kaafi nahi.
2. Cooling kaafi nahi.
3. 4th floor shayad itna wazan na utha sake.
4. Purani power wiring itne load ke liye nahi bani.

Plan: server room ko System SLA ki apni internal services ke liye rakhein, aur client projects ke liye data center banayein. Server room mein tier ka koi concept nahi hota.

## Data center banane ke 12 key parameters (Teacher)

Teacher kehte hain ke har parameter ke apne job roles bhi hain. Data center jitna barhta hai, utni zyada jobs paida hoti hain.

| # | Parameter | Ahem baatein |
| --- | -------------- | ---------------------------------------------- |
| 1 | Maqsad aur size | Private (apna hardware; har client project mein dobara use, project ke baad wipe), colocation/public, ya hyperscale/cloud. Small, mid-size ya enterprise tay karein |
| 2 | Location | Mausam narm, zalzale ka khatra kam, flood zone ya darya ka kinara nahi, kai ISPs available, achi network reach |
| 3 | Building design | Floor ko future load uthana hai, maslan 5,000 devices se 15,000 tak. Sirf servers nahi, network, security aur monitoring equipment bhi plan karein |
| 4 | Tiers | Tier 1 se 4, is se tay hota hai ke kitni redundancy (backup) banai gayi (neeche dekhein) |
| 5 | Power infrastructure | Kai power sources: grid, solar, kai redundant DG gensets, redundant UPS. Har rack mein do PDU aur har server mein do PSU |
| 6 | Cooling | Central chiller plants (plant 1, 2, 3), wall ACs nahi. Raised floor grills ke saath: thandi hawa neeche se upar aati hai, garam hawa nikali jati hai |
| 7 | Rack layout | Banane se pehle layout design karein. Garmi jama na ho, is liye racks ke darmiyan faasla. Network cables farsh ke neeche se; power cables upar trays par. Alag rakhne se EMI nahi hota |
| 8 | Network | Redundant routers aur high availability mein distributed switches, VLAN segmentation, kai ISPs, redundant ports, copper aur fiber |
| 9 | Fire protection | Sprinklers aur laal fire pipelines, building bante waqt hi lagayein |
| 10 | Physical security | CCTV baghair kisi blind spot ke, centrally manage; har layer par biometric aur/ya access cards; visitors ke saath escort (5 visitors ke saath 5 se 10 log) |
| 11 | Monitoring | Har cheez monitor karein: CCTV, cooling, server health aur temperature, rack power, har PDU. DCIM tool sab ko aik console par dikhata hai |
| 12 | Disaster recovery (DR) | Tier 4 bhi 100% mehfooz nahi. Doosre ilaqe mein replica DR site rakhein (data center Chennai mein ho to DR Chennai ya Bangalore mein nahi; Uttarakhand ya mulk se bahar). Jis colocation provider ki DR site na ho, use na chunein |

## Colocation, teacher ki zubani

Colocation ka matlab public data center jo doosron ko services bechta hai. Delhi NCR ki misaalein: Sify aur Yotta, aur Jio bhi aik plan kar raha hai.

Un ki misaal: VMware ya Nutanix parhane ke liye AS Network Zone ko taqatwar servers chahiye. Aik server takreeban ₹10 se 12 lakh ka hai, jo chhoti training batch ke liye faida mand nahi. Public data center se server capacity kiraye par lena sasta hai.

## Tiers, teacher ki zubani

| Tier | Aam company (Teacher) | Redundancy (Teacher) |
| ----- | --------------------- | ------------------------------- |
| Tier 1 | Chhota idara, takreeban 40 se 50 users | Koi nahi. Power ya cooling mein aik kharabi sab band kar deti hai, server room ki tarah |
| Tier 2 | Takreeban 100 se 500 users | Kuch: 2 UPS jo dual PDU aur dual-PSU servers ko chalate hain, extra ACs, 2 ISPs (maslan Jio aur Tata) |
| Tier 3 | Mid-size MNC, hazaron users | "2 + N": do active units aur aik spare, maslan 3 UPS, 3 ISPs |
| Tier 4 | Bari enterprise | "2N + 2": har cheez ke do spare |

Tier 0 nahi hota. Un ke tajurbe mein un ke zyada tar students ki companies Tier 3 data centers chalati hain, aur kuch Tier 4.

## Izafi notes (Claude)

- **Tiers company ke size se tay nahi hote.** Uptime Institute building ke infrastructure ko rate karta hai, yeh nahi ke kitne users hain. 50 logon ki company bhi Tier III facility mein jagah kiraye par le sakti hai. Standard shorthand: Tier II = N+1 components; Tier III = concurrently maintainable (N+1, kai power aur cooling paths ke saath); Tier IV = fault tolerant (2N ya 2N+1). Teacher ka "2+N" aur "2N+2" un ka apna shorthand hai. Standard table ke liye [Tiers, Redundancy aur Metrics](../reference/tiers-redundancy-and-metrics.md) dekhein.
- **Colocation, sahi maanon mein:** aap jagah, bijli, cooling aur connectivity kiraye par lete hain aur hardware apna laate hain. Provider ka server kiraye par lena dedicated (bare-metal) hosting ya cloud kehlata hai. Bahut se providers dono bechte hain, is liye alfaaz mil jate hain.
- **Temperature:** ASHRAE server ke inlet par 18 se 27°C recommend karta hai. Data center server room se garam chal sakta hai kyunke garam hawa nikali jati hai (hot/cold aisle containment). Teacher ka kam setpoint baghair containment wale band room ke liye theek hai.
- **UPS runtime:** 8 ghante wala UPS ghair maamooli hai. Data centers UPS sirf minton ke liye rakhte hain, jab tak generator start ho kar load na sambhal le.
- **Aag bujhana:** paani servers ko kharab karta hai. Data halls aam tor par pre-action sprinklers (pipes tab tak khushk jab tak dhuaan detect na ho) aur/ya clean-agent gas (FM-200, Novec 1230 ya inert gas) use karte hain, saath mein very early smoke detection (VESDA).
- **Cable routing:** network farsh ke neeche aur power upar, yeh aik acha layout hai. Bahut se naye data centers dono upar alag trays mein chalate hain. Asal usool alag rakhna hai. Fiber par EMI ka asar nahi hota.
- **Solar:** panels aam tor par 25 saal ya zyada chalte hain, jabke inverters aur batteries pehle badalni parti hain. Solar grid ki madad kar sakta hai lekin akela data center nahi chala sakta.
- **RTO aur RPO** (teacher ne chhor diye aur kaha ke viewers maangein to session banayenge). **RTO (Recovery Time Objective)** yeh hai ke service zyada se zyada kitni der band reh sakti hai. **RPO (Recovery Point Objective)** yeh hai ke aap waqt ke hisaab se kitna data kho sakte hain. 15 minute RPO ka matlab hai har 15 minute mein kam az kam aik backup ya replication.

## Agla episode (Teacher)

Episode 3: data center ke andar istemal hone wale bare components.
