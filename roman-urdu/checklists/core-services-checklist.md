# Core Services Checklist

<!--nav-->[← README](../../README-roman-urdu.md) · [English](../../en/checklists/core-services-checklist.md)

Source: Episode 1. Jis company mein chand se zyada log hon, use sab se pehle yeh services chahiye. Teacher ka minimum: har critical role ke liye do servers, taake aik fail ho to company na rukay.

| Service | Kya karti hai | Kam az kam (Teacher) | OS | Kaun chalata hai |
| ------------ | --------------------------- | ---------- | ------- | ---------- |
| Active Directory Domain Services (AD DS) | Users, computers, policies aur login ka central control | 2 domain controllers | Windows Server | L3 admin ya SME |
| DNS | Naam ko IP mein badalna. Is ke baghair AD deploy nahi hota | 2 servers | Windows ya Linux | Server admin |
| DHCP | Har device ko khud ba khud IP address deta hai | 1 server, 2 behtar (Added) | Windows ya Linux | Server ya network admin |
| WDS (Windows Deployment Services) | Windows 10/11 images rakhta aur network par install karta hai | 1 server | Windows Server | Server admin |
| Kickstart / PXE server | Linux ki automated installation (RHEL mein Kickstart; Ubuntu mein autoinstall) | 1 server | Linux | Linux admin |

**Physical ya virtual, teacher ka mashwara:** 2026 mein zyada tar workloads virtualization (Hyper-V, Nutanix ya VMware) par hone chahiye. Lekin pehle server room mein AD, DNS aur DHCP ko alag physical servers par rakhein.

**AD hi kyun (Teacher):** AD Windows 2000 ke saath aaya tha aur enterprises mein ab tak is ka koi asal mutabadil nahi. Cloud identity bhi isi se judti hai (AD Connect, ab Microsoft Entra Connect). LDAP ya third-party SSO bhi chal sakta hai, lekin bare paimane par AD hi milta hai.

**AD ke liye L3 admin kyun (Teacher):** Crash hue domain controller ko recover karte waqt authoritative aur non-authoritative restore mein se chunna parta hai. Is ke liye tajurba chahiye. Roz ka user management L1 admin bhi kar sakta hai.

## Checklist

- [ ] Do domain controllers, alag racks aur alag power par
- [ ] Do DNS servers
- [ ] DHCP failover ke saath
- [ ] Har Windows edition ke liye WDS image library
- [ ] Linux builds ke liye Kickstart/PXE
- [ ] AD ka tested backup aur restore plan
