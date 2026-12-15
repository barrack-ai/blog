---
title: "NHN Cloud Breach: An NVIDIA GPU Driver Flaw Led to the Hypervisor and a 5.7 Million-Member Leak"
description: "On 29 November 2026 an attacker used an NVIDIA GPU driver flaw to break into a container in NHN Cloud's Gwangju region, infected hypervisors, and moved to Pangyo. PAYCO lost data on 5.7 million members. The CVE is still unnamed."
slug: nhn-cloud-gpu-driver-hypervisor-breach
date: 2026-12-15
authors: [dhaya]
tags: [gpu-security, nvidia, data-breach, cloud-gpu, multi-tenant, vulnerability, ai-infrastructure, cybersecurity]
image: ./nhn-cloud-gpu-driver-hypervisor-breach-cover.png
---

At about 05:25 KST on 29 November 2026, an attacker made a first intrusion attempt against NHN Cloud's Gwangju region, the site that houses South Korea's National AI Data Center. According to the notice NHN Cloud published on 6 December, the way in was a vulnerability in some NVIDIA GPU drivers, used to compromise a container. From there, malware ended up on some of the hypervisors that run customer virtual machines.

Two days later, NHN PAYCO, a payments company in the same group and an NHN Cloud customer, disclosed that personal data on about 5.7 million individual members and about 360,000 merchant members had been taken. Kia Shop, SK Telecom's T Deal service and Soongsil University have since reported leaks of their own.

As of 15 December, neither NHN Cloud nor NVIDIA has said which driver vulnerability was used. This post sets out what has been confirmed, what has not, and what the incident means for anyone who runs or rents GPU servers.

<!--truncate-->

## Timeline

All times are KST as reported by the companies involved.

| Date and time | Event |
| --- | --- |
| 29 Nov, about 05:25 | First intrusion attempt against NHN Cloud's Gwangju region |
| 4 Dec, 18:54 | Unauthorized access to Kia Shop servers begins, through the cloud provider's server operation equipment (NHN Commerce notice) |
| 4 Dec, 19:16 to 19:17 | Kia Shop customer data extracted from its database |
| 4 Dec 23:29 to 5 Dec 07:31 | Extracted Kia Shop data transferred out |
| 4 to 5 Dec | DDoS disrupts console and API access in NHN Cloud's Pyeongchon (KR2) region; any link to the breach is unknown |
| 5 Dec | NHN Cloud confirms the breach |
| 5 Dec, 14:00 to 18:00 | PAYCO member data taken |
| 6 Dec | NHN Cloud publishes its notice: no personal data leak confirmed at that point |
| 6 Dec, 22:09 | NHN Commerce is notified of the breach by its cloud provider |
| 7 Dec | NVIDIA publishes bulletin 5950; KISA issues an NVIDIA driver advisory |
| 8 Dec | PAYCO discloses the leak; NHN Cloud replaces certificates on every NHN Kubernetes Service cluster |
| 9 Dec, 09:15 | NHN Commerce confirms Kia Shop personal data was leaked |
| 10 Dec | T Deal leak reported |
| 11 Dec | Kia Shop customers notified |

## What NHN Cloud has confirmed

NHN Cloud's notice, posted on the evening of 6 December, made four core statements:

- A container in the Gwangju region was compromised through vulnerabilities in some NVIDIA GPU drivers.
- Unauthorized access and malware installation took place between 29 November and 5 December.
- Malware was found on some hypervisors, and some customer instances running on those hypervisors showed traces of communication with outside servers.
- At the time of the notice, no leak of personal data had been confirmed.

The company said it confirmed the breach on 5 December and reported it to the Korea Internet and Security Agency (KISA). It published two attacker IP addresses and asked customers who found traffic to either of them to tell NHN Cloud:

```
84.32.70[.]155
66.165.226[.]43
```

The response measures NHN Cloud listed were: blocking the attacker IPs, suspending the API of an operations management tool it confirmed as compromised, powering off and isolating the nodes the attack passed through, deleting privileges it judged to have leaked, applying security patches and replacing credentials. On 8 December it also replaced the certificates on every NHN Kubernetes Service cluster, which invalidates existing kubeconfig files and service account tokens.

NHN Cloud is not a small provider. It reports more than 7,200 customers, including government bodies and financial companies. The Gwangju region opened in October 2023 as a national AI computing facility built around NVIDIA H100 and A100 GPUs and Graphcore BOW systems, with 88.5 petaflops of compute and 107 petabytes of storage.

## From a GPU container to Pangyo

The breach did not stay in Gwangju. NHN Cloud told Korean media that the intrusion spread from the Gwangju region to its Pangyo region through a specific path. NHN PAYCO's services ran on virtual servers in Pangyo, and the customer database on those servers is what leaked.

NHN Cloud has not described that path. It has also not explained what the compromised operations management tool does, or how it separates tenants, citing the ongoing investigation.

PAYCO's own timeline fills in part of the picture. According to its notice, data left its servers on 5 December between 14:00 and 18:00 KST. It disclosed the leak on 8 December.

## The data was gone before the notice went out

The customer notices show that data left NHN Cloud's environment before the provider confirmed the breach, and well before its first public statement.

NHN Commerce, the NHN company that runs Kia's online store, told customers that outsiders reached the Kia Shop servers between 18:54 on 4 December and 19:36 on 5 December, through the cloud provider's server operation equipment. Personal data was pulled from the Kia Shop database at 19:16 to 19:17 on 4 December and moved out between 23:29 that night and 07:31 the next morning. NHN Commerce says its cloud provider notified it at 22:09 on 6 December, and it confirmed the leak on 9 December after analysing the data that had been taken.

Put next to NHN Cloud's own dates, that means:

- Kia Shop data had already left by the morning of 5 December, the day NHN Cloud says it confirmed the breach.
- PAYCO data was taken on the afternoon of 5 December.
- NHN Cloud's notice on 6 December said no personal data leak had been confirmed. By then, data from at least two customers had already been taken.

The notice was accurate about what NHN Cloud had confirmed at the time. The gap is in what a cloud provider can confirm at all, which is covered below.

## Who has reported data loss so far

| Organization | Relationship to NHN Cloud | Reported impact |
| --- | --- | --- |
| NHN PAYCO | Customer, same group | About 5.7 million individual members and 360,000 merchant members |
| Kia Shop | Run by NHN Commerce, an NHN Cloud customer | About 900,000 customers: member IDs, names, CI and vehicle data including VINs, plate and contract numbers |
| T Deal (SK Telecom) | Operated by InCross, an NHN Cloud customer | Customer ID codes and points history; count still being determined |
| Soongsil University | Moved campus systems to NHN Cloud in 2021 | 31,718 records of students and staff |

For PAYCO individual members, the exposed fields include names, addresses, mobile numbers, bank account numbers, dates of birth, gender, nationality and connecting information (CI, a Korean identity linkage code). For some members, resident registration numbers, ID document images, employment details, source of funds and transaction purpose were also exposed. Korean outlets disagree on which of these fields were encrypted, so we do not repeat either version here; PAYCO lets members check their own exposed fields on its website and app. Merchant records included representatives' names, business registration numbers, business names and settlement account details, and for some representatives, home addresses and resident registration numbers.

PAYCO says login IDs and passwords, payment PINs, card data and encryption keys were not leaked. The 5.7 million individual members are about 2.7 times PAYCO's monthly active user base of roughly 2.13 million, so the leak reached far beyond current users.

Korea's Financial Supervisory Service began an on-site inspection of PAYCO on 8 December, scheduled to run until 14 December. The Personal Information Protection Commission is reviewing whether PAYCO met its security obligations, and the Seoul Metropolitan Police cyber unit has opened an investigation.

## A separate breach in Japan

NHN's Japanese cloud subsidiary, NHN Techorus, has also been breached. According to its account, the first intrusion was at about 18:05 on 6 December, and it later found unauthorized access through a second path, different from the first.

Cygames, a Techorus customer, suspended five games from 7 December, including Umamusume Pretty Derby and Granblue Fantasy. It said some game usage data leaked, but not names, addresses, phone numbers or email addresses, and that it will move the five games to AWS. Techorus also suspended its email sending system and some managed hosting monitoring services. Korean media also reported that, among the damage in Japan, the Hokkaido Nippon-Ham Fighters baseball club stopped ticket sales to new members for about 42 hours after its membership verification emails were disrupted. Those reports do not say whether this was caused by the Techorus breach.

NHN Cloud says the Japan incident took place in a data center that Techorus runs itself and is unrelated to the Gwangju breach. As of 15 December, no source has confirmed a technical link between the two, or that the same attacker was responsible.

## Which NVIDIA vulnerability was it?

This is the question everyone is asking, and the honest answer is that it has not been disclosed. NHN Cloud's notice names no CVE, no driver branch and no GPU model.

Three dated NVIDIA facts sit around the incident. None of them is confirmed as the flaw used.

**30 September 2026.** NVIDIA's September GPU Display Driver bulletin (5861) fixed 114 CVEs across its display drivers and vGPU software, according to published summaries of the bulletin.

**7 December 2026.** KISA issued an advisory urging NVIDIA driver updates. It named CVE-2026-47561, CVE-2026-47511 and CVE-2026-47500 from the September bulletin. KISA did not link them to NHN Cloud.

**7 December 2026.** One day after NHN Cloud's notice, NVIDIA published bulletin 5950 with a single new flaw:

| Field | Value |
| --- | --- |
| CVE | CVE-2026-65152 |
| Component | NVIDIA GPU Display Driver for Linux, kernel-mode driver |
| Weakness | Incorrect authorization (CWE-863) |
| Who can exploit it | A local, unprivileged user with access to GPU device interfaces |
| What it allows | Modifying read-only memory that is shared with the host |
| Possible impact | Code execution, denial of service, privilege escalation, information disclosure, data tampering |
| CVSS 3.1 | 8.8 High (AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H) |
| Reported by | Eric Daniels, Modal |

The bulletin makes no statement about exploitation, and no public source ties CVE-2026-65152 to NHN Cloud. The fixed Linux versions are:

| Product | Branch | Fixed version |
| --- | --- | --- |
| Data center (Tesla) | R580 | 580.196.11 |
| Data center (Tesla) | R595 | 595.112.13 |
| Data center (Tesla) | R620 | 620.70.10 |
| RTX PRO, RTX, Quadro | R580 | 580.196.11 |
| RTX PRO, RTX, Quadro | R595 | 595.112.13 |
| RTX PRO, RTX, Quadro | R620 | 620.73.04 |
| vGPU guest driver | vGPU 19 / 20 / 21 | 580.196.11 / 595.112.13 / 620.70.10 |

The bulletin notes that its table may not be complete and that earlier branches may also be affected. If you run NVIDIA GPUs on Linux, the practical step does not depend on attribution: move to the fixed version for your branch, and apply the September fixes if you have not.

## How a GPU driver bug can reach the host

A GPU driver runs in the kernel. In a container setup, every container on a host talks to the same kernel and the same NVIDIA driver through device files such as `/dev/nvidia0` and `/dev/nvidiactl`. A container is a process boundary, not a kernel boundary. A driver bug that gives kernel privileges inside one container gives them on the host. The host is also where credentials, agents and connections to management systems tend to live.

Chris Hosking, director of vulnerability research and product at Stealthium, an AI runtime security vendor, made this point to Digital Daily on 15 December. Stealthium has published GPU driver research of its own, including NvRoot (CVE-2026-47591) and ForgePtr (CVE-2026-47501), and says it has not confirmed that either was used against NHN Cloud. In Hosking's account:

- Tenants that share one kernel on a server are all exposed when that kernel is compromised. Splitting a GPU into slices does not help if the driver is shared.
- Compromising one server does not by itself reach other servers. Moving further needs a bridge, such as credentials on the breached host that work elsewhere, or access to a system that manages many hosts. He said NHN Cloud's decision to suspend a management tool API and delete leaked privileges fits that pattern.
- Giving each tenant a whole GPU inside its own virtual machine, with its own operating system and driver, can keep the damage of a driver exploit inside that VM. He added a caveat: if the provider's own services use the host's GPU driver, a compromise of that driver could still expose every VM on the host.
- Containers are not the problem by themselves. Running them inside per-tenant VMs keeps container workflows while separating the kernel and driver.

In our reading, NHN Cloud's own account has the same shape: the initial foothold was a container, the damage that followed was at the hypervisor and management layer, and the company's response included suspending a management tool and deleting leaked privileges. NHN Cloud has not published the full chain, but the two steps Hosking describes (a driver bug for host access, then a bridge for reach) are both things a GPU operator can plan for.

We have covered the isolation limits of shared GPUs before, in [fractional GPU security](/fractional-gpu-security/) and [Google Cloud's fractional G4 vGPU](/google-cloud-fractional-g4-vgpu-security/), and memory residue in [CUDA never clears GPU memory](/nvidia-cuda-never-clears-gpu-memory/). NHN Cloud is a real-world case where a driver-level weakness turned into a cross-region, multi-customer breach.

## Your provider cannot tell you what was taken

NHN Cloud has said that, as the cloud operator, it runs the infrastructure but cannot view the information inside customers' servers. It is asking potentially affected customers to check for themselves whether their data was leaked. NHN Cloud has said that, as a result, sizing the damage is taking time: each customer has to find its own losses, and the list of affected customers has kept growing since the notice.

Under the shared responsibility model most clouds use, the hypervisor is the provider's to protect, and the split cuts both ways. The provider cannot see into your servers, and you cannot see into the provider's hypervisors and management systems. When the provider's layer is breached, you depend on it to tell you which hosts and credentials were touched before you can even start looking.

## What is still unknown

As of 15 December 2026, these points have not been publicly established:

- The CVE, driver branch and GPU model involved.
- How the attacker got into the first container.
- What the compromised operations management tool does, and whether it was compromised before or after the driver exploit.
- The exact path from Gwangju to Pangyo.
- How many NHN Cloud customers are affected in total.
- Whether a DDoS that disrupted console and API access in NHN Cloud's Pyeongchon (KR2) region on 4 and 5 December is connected.
- Whether ARTEX, an open-source AI penetration testing framework, played any part. Stealthium, citing a DailySecu report, says ARTEX was seen on one of the attacker IPs on 1 December, and states this is not proof of its use.

## What GPU operators and renters should do now

If you run GPU servers:

1. Inventory every host's NVIDIA driver branch and version, including vGPU host and guest drivers, and move to the fixed versions from bulletins 5950 and 5861.
2. Search firewall, proxy and flow logs for traffic to `84.32.70[.]155` and `66.165.226[.]43` from 29 November onward.
3. Treat any container with access to `/dev/nvidia*` as having a path to the host kernel. Do not place tenants who do not trust each other on a shared kernel.
4. Review what credentials sit on GPU worker nodes: cloud API keys, storage plugin credentials, kubeconfigs, management agent tokens. Scope them to the host and the region.
5. Restrict GPU hosts' access to management systems to authenticated, narrow paths, and alert on new outbound destinations from GPU nodes.
6. Plan for driver patches. They usually mean draining jobs and rebooting, which is hard with long training runs, so agree maintenance windows with customers before the next bulletin.

If you rent GPUs, ask your provider:

- Do I get a whole GPU in my own VM, or do I share a host kernel and driver with other customers?
- Which NVIDIA driver version is on my host, who patches it, and how fast after a bulletin?
- How will you tell me if a host I run on, or a management system that controls it, is compromised?
- Do your breach notices cover only my data, or also shared infrastructure I depend on?
- If your infrastructure is breached, which logs and timestamps will you give me so I can check my own data?

## FAQ

**What happened at NHN Cloud?**
An attacker used a vulnerability in some NVIDIA GPU drivers to compromise a container in NHN Cloud's Gwangju region, starting with an intrusion attempt at about 05:25 KST on 29 November 2026. Malware was found on some hypervisors, and the intrusion spread to the Pangyo region. NHN Cloud confirmed the breach on 5 December and published a notice on 6 December.

**Which NVIDIA CVE was exploited in the NHN Cloud breach?**
It has not been disclosed as of 15 December 2026. NHN Cloud's notice names no CVE, driver version or GPU model. NVIDIA's CVE-2026-65152, published on 7 December, has not been linked to the breach by any public source.

**How many people were affected?**
NHN PAYCO reported about 5.7 million individual members and about 360,000 merchant members. Kia Shop reported about 900,000 customers, Soongsil University 31,718 records, and T Deal is still counting. NHN Cloud is still checking other customers.

**Were PAYCO passwords or card numbers leaked?**
PAYCO says login IDs, passwords, payment PINs, card data and encryption keys were not leaked. Names, addresses, phone and account numbers, dates of birth, gender, nationality and CI were exposed, and some members also lost resident registration numbers and ID document images. Reports differ on which fields were encrypted.

**What is CVE-2026-65152?**
An incorrect authorization flaw in the kernel-mode NVIDIA GPU Display Driver for Linux. A local, unprivileged user with access to GPU device interfaces can modify read-only memory shared with the host. It is rated CVSS 8.8 High and was published by NVIDIA on 7 December 2026.

**Which NVIDIA driver versions fix CVE-2026-65152?**
580.196.11 for R580, 595.112.13 for R595, 620.70.10 for data center R620 and 620.73.04 for RTX PRO, RTX and Quadro on R620. vGPU guest drivers are fixed in 580.196.11, 595.112.13 and 620.70.10.

**Can a GPU driver bug break out of a container?**
Yes, in principle. Containers share the host kernel, and the NVIDIA driver is part of that kernel. A driver flaw that grants kernel privileges inside a container grants them on the host. Giving each tenant its own VM with its own driver can confine that kind of exploit to the VM, unless the provider's own services also use the host's GPU driver.

**When was Kia Shop's data taken?**
According to NHN Commerce, Kia Shop data was extracted from its database at 19:16 to 19:17 KST on 4 December 2026 and transferred out between 23:29 that night and 07:31 on 5 December. NHN Commerce was notified by its cloud provider at 22:09 on 6 December.

**Is the NHN Techorus breach in Japan related?**
NHN Cloud says the Japan incident happened in a data center run by NHN Techorus itself and is unrelated to the Gwangju breach. A technical link or a common attacker has not been confirmed.

**What IP addresses did NHN Cloud publish?**
84.32.70[.]155 and 66.165.226[.]43. NHN Cloud asked customers who see communication with either address to report it.

**Is the NHN Cloud public-sector zone affected?**
Local government officials in Gwangju said the public-service zone runs on a separate network from the breached private zone, and no damage to it had been confirmed as of the latest reports.

---

*Sources: [NVIDIA Security Bulletin 5950](https://github.com/NVIDIA/product-security/blob/main/2026/5950/5950.md), [Electronic Times](https://www.etnews.com/20261207000050), [Hankooki](https://www.hankooki.com/news/articleView.html?idxno=350285), [Edaily via Nate](https://m.news.nate.com/view/20261207n03234), [BusinessKorea](https://www.businesskorea.co.kr/news/articleView.html?idxno=283263), [DailySecu](https://www.dailysecu.com/news/articleView.html?idxno=210077), [Boannews](https://www.boannews.com/news/articleView.html?idxno=147991), [Digital Daily](https://ddaily.co.kr/page/view/2026121412113942811), [Segye Ilbo](https://www.segye.com/newsView/20261209501966), [Wolyo Shinmun](https://www.wolyo.co.kr/news/articleView.html?idxno=321669), [Stealthium](https://stealthium.io/blog/nhn-cloud-breach-gpu-driver-vulns), [Newsis via Newstong](https://www.newstong.co.kr/view3.aspx?seq=14877376), [Money Today](https://www.mt.co.kr/industry/2026/12/11/2026121117270828822), [DailySecu on NHN Techorus](https://www.dailysecu.com/news/articleView.html?idxno=210164), [MTN](https://news.mtn.co.kr/article/2026121019181454917), [The Public](https://www.thepublic.kr/news/articleView.html?idxno=331393), [News1 via Nate](https://m.news.nate.com/view/20261215n02997), [Digital Daily weekly cloud report](https://ddaily.co.kr/page/view/2026121409573520320)*
