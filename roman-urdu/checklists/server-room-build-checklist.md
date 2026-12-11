# Server Room Build Checklist

<!--nav-->[← README](../../README-roman-urdu.md) · [English](../../en/checklists/server-room-build-checklist.md)

Source: Episode 1. Pehle server room ko paanch cheezein chahiye: dedicated jagah, saaf bijli, kaafi cooling aur aik spare, racks, aur redundant switching.

## Jagah aur access

- [ ] Office ke andar dedicated, locked room, jahan sirf server, network aur security admins ja sakein (Teacher)
- [ ] Darwaze par access log ya badge reader (Added)
- [ ] Upar paani ke pipes na hon, raised floor ya cable trays, bijli ki aag ke liye fire extinguisher (Added)

## Bijli (Power)

- [ ] Licensed electrician poore planned load aur izafi gunjaish ke hisaab se dedicated circuit banaye (Added; outage ki kahani is ki wajah dikhati hai)
- [ ] Load ke hisaab se online UPS, itne runtime ke saath ke servers theek se band hon ya generator start ho jaye (Added)
- [ ] Automatic transfer switch ke saath generator, jab clients ke liye uptime ahem ho (Added)
- [ ] Do PSU wale servers, har PSU alag PDU par aur har PDU alag circuit par (Added)

## Cooling

- [ ] Servers ki garmi ka hisaab lagayein aur us ke mutabiq ACs ka size rakhein (Teacher)
- [ ] Zaroorat se aik AC zyada lagayein (N+1). Teen kaafi hon to chaar lagayein (Teacher)
- [ ] Har chand ghante baad AC badal kar aaram dein, taake ghisai barabar ho aur spare chalta rahe (Teacher)
- [ ] Temperature aur humidity sensors alerts ke saath (Added)

## Racks

- [ ] Standard rack 42U (42 rack units) ka hota hai. 1U devices ke darmiyan jagah chhorein to takreeban 24 devices aate hain (Teacher)
- [ ] Kam az kam do racks, servers dono mein baantein (maslan 8 aur 7), sab aik rack mein kabhi nahi (Teacher)
- [ ] Jori wale servers (DC1/DC2, DNS1/DNS2) alag racks mein (Added)

## Network

- [ ] L2 ya L3 switches, har rack mein aik, redundancy ke liye aapas mein jure hue (Teacher)
- [ ] Zaroorat ke mutabiq routers, firewalls aur load balancers (Teacher)
- [ ] Har cable par label aur port map (Added)

Teacher kehte hain ke startups shuru mein yahan kharcha bachate hain aur sab kuch aik switch se chalate hain. Shuru mein yeh theek hai, bas yeh maloom ho ke aap kaun se single points of failure qubool kar rahe hain.
