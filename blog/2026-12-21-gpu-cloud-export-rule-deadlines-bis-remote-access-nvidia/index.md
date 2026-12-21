---
title: "Export Rules for GPU Clouds Outside the US: Every Deadline to 17 February"
description: "The BIS remote access rule's shipping grace period ends 21 December 2026. GPU clouds already serving China-headquartered customers above 12 million TPP need BIS authorization by 17 February 2027. Nvidia now asks neoclouds to vet downstream users. The dates."
slug: gpu-cloud-export-rule-deadlines-bis-remote-access-nvidia
date: 2026-12-21
authors: [dhaya]
tags: [gpu-cloud, nvidia, export-controls, compliance, ai-infrastructure, h100, b200, b300]
image: ./gpu-cloud-export-rule-deadlines-bis-remote-access-nvidia-cover.png
---

Today, 21 December 2026, is the last day of the shipping grace period in the US Bureau of Industry and Security's remote access rule. According to BIS's own FAQ, exports of advanced computing items that were already en route on 19 November under actual orders had to be completed by today. After today, no shipment can rely on that clause.

The next hard date is 17 February 2027. By then, a data center outside the US that was already giving more than 12 million TPP of compute to companies headquartered in China or another Country Group D:5 country must have BIS authorization, or stop. New access of that kind needs a license from the start, with no grace period. Law firms read the rule as applying to data centers anywhere outside the US, not only in the five countries it names.

On top of the rule, Nvidia is now asking the GPU clouds that buy its chips for more. Documents reported by CNBC on 18 December ask neoclouds to report suspected breaches to Nvidia, vet the companies that use their capacity further down the chain, and hand over those records on request. Here is every date, threshold and duty in one place, from the primary sources.

<!--truncate-->

*This post summarises public sources. It is not legal advice. Talk to export-control counsel about your own situation.*

## The calendar

| Date | What happens | Source |
| --- | --- | --- |
| 16 Nov 2026 | BIS releases the interim final rule "Addressing Remote Access to Advanced Semiconductors" (RIN 0694-AK50) | BIS FAQ, law-firm alerts |
| 19 Nov 2026 | Rule published in the Federal Register and in force the same day | BIS FAQ |
| 30 Nov 2026 | Nvidia says Fleet Intelligence will be mandatory for non-US neocloud customers | Nvidia announcement, as reported |
| 1 Dec 2026 | First monthly § 743.10 report due for exporters using the US-headquarters exclusion | Akin Gump |
| 1 Dec 2026 | BIS FAQ on the 90-day authorization requirement last updated | BIS |
| 3 Dec 2026 | Jensen Huang testifies to the Senate Banking Committee | TNW |
| 18 Dec 2026 | CNBC reports Nvidia's compliance documents for neoclouds | CNBC, via TNW |
| **21 Dec 2026** | **Savings clause ends for physical shipments already en route on 19 November** | **BIS FAQ** |
| 19 Jan 2027 | Public comments on the interim rule due | Akin Gump, Arnold & Porter |
| **17 Feb 2027** | **End of the 90-day window to obtain BIS authorization for existing above-threshold remote access** | **BIS FAQ** |

Monthly § 743.10 reports continue on the first business day of each month for exporters using the US-headquarters exclusion.

## What the rule controls

The rule adds a new section to the Export Administration Regulations, § 744.24. It is an end-use control: it attaches to what a data center does with advanced chips.

A license is required when advanced computing items go to a data center that provides, or will provide, more than **12 million aggregate TPP** (total processing performance, a hardware measure used in US export rules) to companies headquartered in, or with an ultimate parent headquartered in, Macau or a Country Group D:5 country, which includes China. Law firms call these customers restricted HQ entities.

Points from the law-firm readings that matter for a GPU cloud:

- **Location does not matter.** Akin Gump describes § 744.24 as applying wherever the data center sits outside the US, and Arnold & Porter and CNAS describe the control the same way. It is not limited to the five countries the rule names elsewhere.
- **Linked data centers are added together.** Per Akin Gump, sites connected by networking so that they operate as a single system have their compute combined for the threshold.
- **Indirect access counts.** A non-D:5 customer training or serving a model for a D:5 company is covered, per Morgan Lewis and Akin Gump.
- **Inference may count.** Morgan Lewis points out that BIS refers to compute for both training and running advanced models.
- **TPP is hardware, not usage.** The threshold is measured in chip performance, not GPU-hours, tokens or spend.

A separate, older control in § 744.23 applies without the 12 million TPP threshold. Per Morgan Lewis, it covers cases where an entity of concern is the direct or indirect buyer, or the exclusive or primary user (more than 50%) of the capacity.

## How many GPUs 12 million TPP is

TPP is calculated per chip from its rated performance. BERI, citing a derivation from Nvidia's datasheets, gives the per-chip figures below. The rule is triggered above 12 million, so the GPU counts (our arithmetic) are the smallest number that exceeds it.

| GPU | TPP per GPU (derived, per BERI) | GPUs needed to exceed 12 million TPP |
| --- | --- | --- |
| H100 SXM | 15,832 | 758 |
| H200 | 15,832 | 758 |
| B200 | about 36,000 | about 334 |
| B300 | about 54,000 | about 223 |
| GB300 NVL72 rack (72 GPUs) | about 4.3 million per rack | 3 racks (just over 200 GPUs) |

The rack figure is Morgan Lewis's, converted from Nvidia's published dense FP4 rating. CNAS and Morgan Lewis both describe the threshold as about 760 H100s.

The threshold is aggregate. It is not yet clear whether it is measured per customer or across all covered customers, or how shared and token-metered capacity is attributed. Morgan Lewis lists both as open questions.

## What the 17 February deadline requires

BIS's FAQ, last updated 1 December 2026, sets out who gets the 90 days:

- Data centers that were already providing remote access to D:5 entities above 12 million aggregate TPP on 19 November.
- Data centers whose only § 744.23 problem is serving commercial recommender systems.

They have until 17 February 2027 to obtain authorization. For the above-threshold group, the FAQ says this means submitting an advisory opinion request under § 748.3(c). BIS decides case by case and may attach reporting conditions. Morgan Lewis stresses the authorization has to be obtained within the window, not just applied for.

Three things the FAQ makes clear:

- **There is no grace period for new business.** Remote access to D:5 entities that starts after 19 November needs a license from day one, however long ago the chips were exported.
- **Other § 744.23 violations get no 90 days.** BIS asks those data centers to file a voluntary self-disclosure instead.
- **Missing the deadline has consequences.** A data center that keeps providing unauthorized remote access after 90 days faces future export restrictions, which the FAQ does not spell out.

Below the threshold, BIS says no authorization is needed. Above it, the FAQ allows an exception only for capacity used solely for a commercial recommender system, with a report under § 744.24(b)(2). Akin Gump describes that exclusion as limited to non-generative ranking and filtering, with the report naming the customer, the TPP provided and the diligence done.

## Know-your-customer duties

The rule ties a data center's checks to what its suppliers are deemed to know. The points below are from Akin Gump's reading unless noted.

- Exporters must obtain the data center's know-your-customer information, including whether its customers are owned or controlled by persons in D:5 countries or Macau.
- If a data center declines or cannot provide that information, BIS presumes the exporter has knowledge of a problem unless the red flag is resolved first. Under the EAR, as Morgan Lewis notes, knowledge includes reason to know and awareness of a high probability.
- Akin Gump notes investigators may look at access logs, IP and geolocation data, and billing records.
- Obligations flow down. If chips are shipped for an uncontrolled use, the recipient must be told that switching to a controlled use needs authorization, and that switch counts as an in-country transfer. Akin Gump expects supply contracts to need revisiting, including customer certifications, audit rights and notice when use changes.

## The five countries with a separate license requirement

The same rule adds a destination license requirement for advanced computing items going to **Brazil, Indonesia, Malaysia, Singapore and Thailand**. It does not apply when the ultimate consignee or end user is US-headquartered (or has a US-headquartered ultimate parent), provided the exporter files monthly § 743.10 reports covering the parties, their parents, the destination and the item identifiers. Applications for these five countries are reviewed case by case.

## What Nvidia asks on top of the rule

Two Nvidia measures sit on top of the regulation. Both are company requirements, not BIS rules.

**Fleet Intelligence is mandatory for non-US neoclouds.** On 30 November 2026, Nvidia said it will require non-US neocloud customers to use Fleet Intelligence, its tool for confirming the identity and location of its GPUs, to support BIS audits. Nvidia said the tool already covers more than 100,000 data center GPUs. It also announced a chief compliance officer reporting to the CEO and the board.

**Compliance documents ask for downstream vetting.** CNBC reported on 18 December that it had seen Nvidia compliance documents asking neoclouds to:

- Report suspected export-control breaches to Nvidia.
- Vet the companies that use their computing power beyond their direct customers.
- Provide the records of those checks to Nvidia on request.
- Run ongoing checks, where before Nvidia mainly screened buyers before delivery.

Nvidia declined to comment to CNBC, and the documents have not been published. The same report cites a Singapore reseller estimating that buying a small cluster of racks now takes 8 to 12 months including licenses. That is one seller's estimate, not an Nvidia figure. The report adds that some chip sellers now refuse to supply neoclouds that rent any capacity to Chinese companies.

## What is still unknown

- What Nvidia's compliance documents say in full. Only CNBC's description is public.
- What the "future export restrictions" for missing the 17 February deadline would be.
- Whether the 12 million TPP threshold is counted per customer or in total, and how shared or token-priced capacity is counted.
- Whether BIS will change the interim rule after comments close on 19 January 2027.
- How many data centers have asked for authorization. BIS has not published a number.

## A checklist for GPU cloud operators

Every item below comes from the sources above. Treat it as a list of questions for your counsel, not answers.

1. **Map your customers to their ultimate parents.** The test is headquarters of the customer or its ultimate parent, not where the contracting company is registered. Include customers who serve other companies.
2. **Add up the TPP you provide to restricted HQ entities.** The threshold counts compute provided to those customers, across any data centers you link together. Your total fleet TPP is an upper bound for a first screen.
3. **Check for the 50% case.** If one entity of concern is the primary user of your capacity, § 744.23 can apply below the threshold.
4. **If you were already serving restricted customers above the threshold on 19 November, act before 17 February.** BIS's FAQ calls for an advisory opinion request, and the authorization must be in hand by the deadline. New business of that kind needs a license before it starts.
5. **Prepare your KYC file.** Your GPU supplier must ask for it, and if you cannot provide it, BIS presumes the supplier has knowledge of a problem. Nvidia's documents, as reported, also ask for ongoing checks rather than one at signing.
6. **Expect Nvidia's requirements in your supply contracts.** Fleet Intelligence, downstream vetting and violation reporting may arrive as conditions of supply.
7. **Plan for longer lead times.** Factor licensing and supplier diligence into hardware orders.
8. **Consider commenting by 19 January.** The rule is interim, and BIS has asked for comments.

## FAQ

**What is the BIS remote access rule?**

An interim final rule, "Addressing Remote Access to Advanced Semiconductors", in force since 19 November 2026. It requires a license for advanced chips used in data centers anywhere outside the US that provide more than 12 million aggregate TPP to companies headquartered in China, another D:5 country or Macau.

**What is the deadline for existing data centers?**

17 February 2027, for data centers already providing covered remote access above the threshold on 19 November. Access that starts after 19 November gets no grace period.

**What happens on 21 December 2026?**

The savings clause for physical shipments ends. Exports already en route on 19 November under actual orders had to be completed by 21 December. It never covered remote access.

**How many H100s is 12 million TPP?**

It takes 758 H100 or H200 GPUs to exceed it, using the derived figure of 15,832 TPP per GPU. For B200 it is about 334 and for B300 about 223. CNAS and Morgan Lewis round this to about 760 H100s.

**Does the rule apply to data centers in India?**

Akin Gump, Arnold & Porter and CNAS all read the § 744.24 control as covering data centers anywhere outside the US, including countries not named in the rule. The separate destination license requirement covers only Brazil, Indonesia, Malaysia, Singapore and Thailand.

**Does inference count, or only training?**

Morgan Lewis notes that BIS refers to compute for training or running advanced models, so inference may count.

**What is Nvidia Fleet Intelligence?**

Nvidia's tool for confirming the identity and location of its GPUs. Nvidia said on 30 November 2026 that it will be mandatory for non-US neocloud customers.

**Is there a deadline for comments on the rule?**

Yes. Comments on the interim final rule are due 19 January 2027.

*Sources: [BIS Remote Access Rule FAQ, updated 1 Dec 2026](https://www.bis.gov/media/documents/faq-12.1.2026.pdf), [Akin Gump alert](https://www.akingump.com/en/insights/alerts/bis-issues-interim-final-rule-restricting-remote-access-to-advanced-semiconductors-adding-five-countries-to-advanced-computing-license-requirements-and-formally-rescinding-ai-diffusion-rule), [Morgan Lewis alert](https://www.morganlewis.com/pubs/2026/11/commerce-targets-remote-access-to-advanced-semiconductors-in-new-interim-final-rule), [Arnold & Porter advisory](https://www.arnoldporter.com/en/perspectives/advisories/2026/12/bis-interim-final-rule-restricts-remote-access-to-advanced-semiconductors), [CNAS: Unpacking the Remote Access Rule](https://www.cnas.org/publications/cnas-insights/insights-unpacking-the-remote-access-rule), [BERI on TPP per GPU](https://www.beri.net/article/bis-remote-access-rule-ai-chips-12-million-tpp-data-center-license-singapore-malaysia-indonesia-thailand-brazil-monthly-reporting-gpu-capacity-contracts), [CNBC on Nvidia's compliance documents](https://www.cnbc.com/2026/12/18/nvidia-ai-cloud-compliance.html), [TNW on the CNBC report](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc), [TNW on Fleet Intelligence](https://thenextweb.com/news/nvidia-export-compliance-fleet-intelligence-huang-congress)*
