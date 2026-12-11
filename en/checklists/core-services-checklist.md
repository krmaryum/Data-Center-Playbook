# Core Services Checklist

<!--nav-->[← README](../../README.md) · [Roman Urdu](../../roman-urdu/checklists/core-services-checklist.md)

Source: Episode 1. Any company with more than a handful of staff needs these services before it does anything else. The teacher's minimum: two servers for each critical role, so one failure doesn't stop the company.

| Service | What it does | Minimum count (Teacher) | OS choice | Who runs it |
| ------------------------ | ----------------------------------- | ------------------ | --------- | -------------- |
| Active Directory Domain Services (AD DS) | Central users, computers, policies and login | 2 domain controllers | Windows Server | L3 admin or SME |
| DNS | Name resolution. AD will not deploy without it | 2 servers | Windows or Linux | Server admin |
| DHCP | Gives every device an IP address automatically | 1 server, 2 recommended (Added) | Windows or Linux | Server or network admin |
| WDS (Windows Deployment Services) | Stores Windows 10/11 images and installs them over the network | 1 server | Windows Server | Server admin |
| Kickstart / PXE server | Automated Linux installs (RHEL uses Kickstart; Ubuntu uses autoinstall) | 1 server | Linux | Linux admin |

**Teacher's advice on physical vs virtual:** In 2026 most workloads belong on virtualization (Hyper-V, Nutanix or VMware). For a first server room, though, put AD, DNS and DHCP on their own physical servers.

**Why AD (Teacher):** AD launched with Windows 2000 and has no real replacement in enterprises. Cloud identity connects to it (AD Connect, now Microsoft Entra Connect). LDAP or a third-party SSO works too, but AD is what you'll find at scale.

**Why an L3 admin for AD (Teacher):** Recovering a crashed domain controller means choosing between an authoritative and a non-authoritative restore. That takes experience. L1 admins can still handle day-to-day user management.

## Checklist

- [ ] Two domain controllers, on separate racks and separate power
- [ ] Two DNS servers
- [ ] DHCP with failover
- [ ] WDS image library for each Windows edition in use
- [ ] Kickstart/PXE for Linux builds
- [ ] Tested backup and restore plan for AD
