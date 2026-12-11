# Data Center Build Checklist

<!--nav-->[← README](../../README-roman-urdu.md) · [English](../../en/checklists/data-center-build-checklist.md)

Source: Episode 2. Banane se pehle yeh 12 parameters poore karein. (Added) wale notes Claude ke hain.

## 1. Maqsad aur size

- [ ] Maqsad tay: private, colocation/public, ya hyperscale/cloud
- [ ] Size tay: small, mid-size ya enterprise
- [ ] Growth ka target likha hua (maslan abhi 5,000 devices, baad mein 15,000)

## 2. Location

- [ ] Mausam narm, na zyada garmi na zyada sardi
- [ ] Zalzale ka khatra kam
- [ ] Flood zone ya darya ke qareeb nahi
- [ ] Kai ISPs aur fiber carriers available
- [ ] Equipment aur staff ke liye achi sarak (Added)

## 3. Building design

- [ ] Structural engineer future devices ke hisaab se floor load confirm kare
- [ ] Sirf servers nahi, network, security aur monitoring equipment ki jagah bhi plan

## 4. Tier

- [ ] Target tier us uptime ke hisaab se chunein jis ke clients paise dein
- [ ] Uptime Institute certification lena hai ya nahi, tay karein (Added)

## 5. Bijli (Power)

- [ ] Jahan mumkin ho, kam az kam do utility sources
- [ ] Madad ke liye solar
- [ ] Redundancy ke saath kai DG gensets, diesel storage aur refuelling contracts (Added)
- [ ] Redundant UPS (A aur B feeds)
- [ ] Har rack mein do PDU, har server mein do PSU

## 6. Cooling

- [ ] Spare capacity ke saath central chiller plants
- [ ] Racks ke saamne grills wala raised floor
- [ ] Garam hawa bahar nikalna, hot aisle / cold aisle containment ke saath (Added)

## 7. Rack layout

- [ ] Construction se pehle racks ki jagah design
- [ ] Hawa ke liye racks ke darmiyan faasla
- [ ] Network cables farsh ke neeche, power cables upar trays par, EMI se bachne ke liye alag

## 8. Network

- [ ] Redundant routers
- [ ] High availability mein distributed switches
- [ ] VLAN segmentation ka plan
- [ ] Kai ISPs
- [ ] Redundant ports, copper aur fiber paths

## 9. Aag se hifazat (Fire protection)

- [ ] Detection aur suppression construction ke waqt hi design
- [ ] Pre-action sprinklers aur/ya clean-agent gas, saath VESDA early detection (Added)

## 10. Physical security

- [ ] CCTV baghair blind spot ke, centrally managed
- [ ] Har security layer par biometric aur/ya access cards
- [ ] Visitor management: approval, ID check, har visitor ke saath escort

## 11. Monitoring

- [ ] DCIM (ya is jaisa) tool, aik console ke saath
- [ ] CCTV ki sehat, cooling, server health aur temperature, rack power, har PDU monitor
- [ ] Alerts 24x7 team tak pohanchein (Added)

## 12. Disaster recovery

- [ ] Doosre ilaqe mein DR site, replica ki tarah bani hui
- [ ] Har service ke liye RTO aur RPO tay
- [ ] DR ka schedule ke mutabiq test (Added)
