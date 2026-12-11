# Business Roadmap aur Mashware

<!--nav-->[← README](../../README-roman-urdu.md) · [English](../../en/business/roadmap-and-recommendations.md)

Sab se mehfooz rasta yeh hai ke banane se pehle kiraye par lein. Episode 1 Phase 1 ko cover karta hai. Agle lectures Phase 2 se 4 bharenge.

![Growth roadmap: 4 phases, 3 gates](../../en/business/roadmap.png)

*Diagram English mein hai. Phases ka khulasa:*

1. **Phase 1 · Office mein server room (Episode 1):** 2+ racks par AD, DNS, DHCP, WDS/Kickstart; UPS, N+1 cooling, dedicated power circuit. Maqsad: apni company aur pehle projects ko bharose se chalana.
   - *Gate:* pehle paying clients ko aisa uptime SLA chahiye jo office poora nahi kar sakta.
2. **Phase 2 · Colocation space kiraye par:** Tier III colocation facility mein racks lein; office mein sirf staff ke devices. Kam kharcha; aap kisi aur ki building mein power, cooling aur SLA contracts seekhte hain.
   - *Gate:* mustaqil demand kai racks bhar de, aur munafa apni jagah ko justify kare.
3. **Phase 3 · Apni chhoti facility se managed services:** Tier II se III tak: 2N power, N+1 cooling, monitoring, 24x7 L1/L2/L3 shifts. Chhote aur darmiyane businesses ko hosting, backup aur DR, aur managed servers bechein.
   - *Gate:* audited certifications (ISO 27001, Uptime Tier) aur barhne ke liye funding.
4. **Phase 4 · Data center provider aur hybrid cloud:** enterprises ke liye colocation aur private cloud, AWS, Azure aur Google Cloud se jura hua. PUE, uptime, carrier connectivity aur compliance par muqabla.

Har gate business ka imtihan hai, technical nahi: agle phase par tab jayein jab clients izafi uptime ke paise dene ko tayyar hon.

## Mashware (Added)

1. **Pehle business model chunein.** Apna server room chalane wali IT services company (Episode 1 ki kahani), managed hosting provider, aur colocation provider, teeno ko bilkul alag paisa aur staff chahiye.
2. **Banane se pehle colocation kiraye par lein.** Apni facility sab se mehngi step hai. Racks kiraye par lene se demand sabit hoti hai aur SLAs sasti mein seekhte hain.
3. **Jagah bijli aur fiber ko dekh kar chunein.** Do alag utility feeds, kai fiber carriers, flood aur zalzale ka kam khatra, bijli aur zameen ki qeemat, aur maqami data-protection ya data-localisation qawaneen dekhein.
4. **Har build ke liye licensed electrical aur HVAC engineers rakhein.** Episode 1 ki jali hui wire sirf downtime nahi, aag ka khatra bhi hai.
5. **Pehle din se monitoring aur runbooks.** Temperature, power, server aur network health alerts ke saath track karein, aur har core service ke liye likha hua recovery tareeqa.
6. **Woh certifications plan karein jo clients maangenge:** ISO 27001, SOC 2, Uptime Institute Tier certification, aur agar card data rakhte hain to PCI DSS.
7. **Kharche ke liye taaza quotes lein.** Hardware, bijli aur construction ki qeematein tezi se badalti hain, aur AI demand ne inhein barha diya hai, is liye purane figures par budget na banayein.
