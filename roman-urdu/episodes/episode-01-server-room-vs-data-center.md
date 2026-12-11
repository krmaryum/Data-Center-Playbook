# Episode 1: Server Room aur Data Center ka Farq

<!--nav-->[← README](../../README-roman-urdu.md) · [English](../../en/episodes/episode-01-server-room-vs-data-center.md)

Lecture: [Data Center Fundamentals and Infrastructure](https://youtu.be/GeCzlpgIgOw) — Vargank Panchal, AS Network Zone.

**Asal baat:** Server room aur data center aik cheez nahi. Startup pehle apne office ke andar aik dedicated server room banata hai. Asal data center par tab jata hai jab projects aur revenue is ka kharcha justify karein, aur pehle saari pre-requirements poori hon.

## Startup ki kahani (Teacher)

Teacher aik farzi startup ki misaal dete hain: *System SLA Technologies Pvt Ltd*.

1. Founder pehle HR hire karta hai, phir senior technical staff (L3, SMEs, consultants) jo aage interviews le sakein.
2. Hiring takreeban 100 employees tak pohanchti hai. Har aik ko laptop ya desktop chahiye, aur sab ko centrally manage karna hai, aik aik kar ke nahi.
3. Central management ke liye core services chahiye: Active Directory, DNS, DHCP, aur OS deployment (Windows ke liye WDS, Linux ke liye Kickstart).
4. In services ke liye servers chahiye. Servers ke liye aik dedicated, locked room chahiye jis mein power, cooling, racks aur switches hon.
5. Abhi koi revenue nahi. Projects baad mein aate hain, aur data centers unhi projects ke hisaab se bante hain.
6. Takreeban 15 se 20 din baad, overload ki wajah se aik power wire jal jati hai. Sham 6 baje saare servers band ho jate hain, aur admin ko service wapas chalane ke liye shift 7:30 tak barhani parti hai.

**Career intro se baatein (Teacher):**

- Bari IT companies hazaron servers chalati hain, sirf 200 se 300 nahi. Jitne zyada servers, utne zyada alag roles: database, development, testing, security, patching.
- Roz ka kaam build karne se mushkil hai. Zyada tar masle tab aate hain jab environment 24x7 chalta hai.

## Outage ki kahani se sabaq

Outage server ki kharabi se nahi, balke aik hi power path aur koi backup na hone se aaya. Server room ko jane wali wire overload hui aur jal gayi. Bijli seedhi grid (misaal mein Delhi ki BSES) se racks tak ja rahi thi, is liye aik fault ne takreeban 90 minute ke liye sab kuch band kar diya.

| Kya ghalat hua | Sabaq | Hal |
| ----- | ------------------------- | --------------------------- |
| Wiring server load ke liye kaafi nahi thi | Servers lagane se pehle electrical capacity plan karein | Electrician se dedicated circuit aur load calculation |
| Aik hi bijli ka source, koi UPS nahi | Har cheez ka backup (redundancy) hona chahiye (Teacher) | UPS, phir generator + ATS, phir doosra utility feed |
| Saare servers achanak band hue | Naye OS Windows Server 2003 se behtar recover karte hain. Boot repair (BCD) sirf restore points se chalta hai (Teacher) | Tested backups aur restore points; UPS se graceful shutdown |
| Aik admin, koi handover nahi, shift lambi hui | Choti team ka matlab incident mein overtime (Teacher) | On-call rota, runbooks, escalation contacts |
| Staff server room ko "data center" kehta tha | Choti companies dono ko mila deti hain, aur risk chhup jata hai (Teacher) | Saaf maanein ke aap ke paas kya hai aur woh kya bardasht kar sakta hai |

## Teams aur roles

Company barhne ke saath yeh roles plan karein. Teacher ne kaha hai ke L1/L2/L3 roles par aage tafseel se baat hogi.

| Role | Zimmedari | Server room mein ja sakta hai |
| --------- | ------------------------------- | ------------- |
| HR | Hiring; kahani mein pehli hiring | Nahi |
| L1 admin | User management, tickets, basic checks | Aam tor par escort ke saath |
| L2 admin | Server aur network operations, patching, monitoring | Haan |
| L3 admin / SME / consultant | AD design aur recovery, architecture, naye engineers ke interviews | Haan |
| Network admin | Switches, routers, firewalls, load balancers | Haan |
| Security admin | Access control, compliance, security tools | Haan |
| Database, developer, tester, patching teams | Clients milne par project ka kaam | Nahi; servers par remotely kaam karte hain |

## Teacher ne aage kin topics ka wada kiya

Naye build ke key parameters, security compliance, server monitoring, network monitoring, data center tiers, data center components, L1/L2/L3 roles, aur data center se cloud tak ka safar.
