---
title: "H100 at $2.52 or $3.19? Two GPU Rental Price Indexes Split in December"
description: "On 18 December 2026, Ornn's trade-based index put H100 rent at $2.52 per GPU-hour, down 19.5% in December. Silicon Data's index said $3.19, up 4.9%. We compared both across H100, H200, B200, B300 and A100, and explain why they disagree."
slug: gpu-rental-price-indexes-ornn-silicon-data-december-2026
date: 2026-12-19
authors: [dhaya]
tags: [gpu-cloud, nvidia, h100, b200, b300, ai-infrastructure, costs]
image: ./gpu-rental-price-indexes-ornn-silicon-data-december-2026-cover.png
---

On 18 December 2026, two daily GPU rental price indexes gave two different prices for the same chip. The Ornn Compute Price Index (OCPI) settled the NVIDIA H100 SXM at $2.52 per GPU-hour. Silicon Data's H100 Neo-Cloud Index (ticker SDH100RT) read $3.19. Both are listed on Bloomberg, and both say they track realized rental prices.

The gap is not only in the level. Since the end of November, Ornn's H100 index has fallen 19.5%. Silicon Data's has risen 4.9%. Over the 30 days from 19 November to 18 December, for which both publish daily values, the two moved in opposite directions.

We put the two indexes side by side for every GPU they both cover: H100, H200, B200, B300 and A100. On four of the five, they moved in opposite directions over the past month. On the fifth, both fell, but by 30.5% and 0.5%. Here is what each index measures, where they disagree, and which one fits which job.

<!--truncate-->

## The numbers on 18 December

All values below are in US dollars per GPU-hour. Ornn's values are the 18 December settlement shown on its site. Silicon Data's are its readings "as of Dec 18, 2026". Monthly changes are as each provider publishes them: Ornn shows a one-month change, Silicon Data a change over 28 days.

| GPU | Ornn (OCPI) | Ornn 1-month change | Silicon Data | Silicon Data 4-week change | Which is higher |
| --- | --- | --- | --- | --- | --- |
| H100 SXM | $2.52 | -14.0% | $3.19 | +3.6% | Silicon Data, by 26.6% |
| H200 | $4.94 | -30.5% | $3.72 | -0.5% | Ornn, by 32.8% |
| B200 | $8.13 | -11.7% | $7.54 | +6.2% | Ornn, by 7.8% |
| B300 | $10.21 | -12.4% | $9.00 | +18.6% | Ornn, by 13.4% |
| A100 | $0.91 | -8.1% | $1.76 | +7.3% | Silicon Data, by 93.4% |

Two patterns stand out:

- **Direction.** Ornn fell on all five GPUs over the month, by 8% to 31%. Silicon Data rose on four and slipped 0.5% on H200.
- **Level.** There is no constant gap. Silicon Data is higher for the older A100 and H100. Ornn is higher for H200, B200 and B300.

The percentage gaps are our arithmetic from the published values. Silicon Data's H100 figure is its neocloud reading; it publishes a separate hyperscaler reading, which was $7.14 on 18 December.

## The H100 over the same 30 days

Both providers publish daily H100 values for the same 30 dates, 19 November to 18 December 2026, so for this chip we can compare like with like. The changes below are our arithmetic from those daily values; Ornn's own page shows a 30-day change of -14.0%, measured from an earlier base of $2.93.

| | Ornn (OCPI-H100) | Silicon Data (SDH100RT) |
| --- | --- | --- |
| 19 November | $2.78 | $3.11 |
| 30 November | $3.13 | $3.04 |
| 10 December | $2.93 | $3.19 |
| 18 December | $2.52 | $3.19 |
| Change, 19 Nov to 18 Dec (our arithmetic) | -9.4% | +2.6% |
| Change since 30 November | -19.5% | +4.9% |
| 30-day low and high | $2.52 to $3.20 | $3.04 to $3.21 |
| December average (1 to 18 Dec) | $2.84 | $3.18 |
| Days with a move of 3% or more | 15 of 29 | 0 of 29 |
| Largest one-day fall | -8.3% (1 December) | -1.3% |

Ornn's H100 series moves a lot from day to day. It changed by 3% or more in 15 of the 29 day-to-day changes in the window (Ornn settles every day, weekends included), including a 7.9% rise on 12 December and an 8.3% fall on 1 December. Silicon Data's series never moved more than 2.9% in a day.

The two series were not always in the same order either. On six days in late November, from 24 to 30 November, Ornn's H100 value was above Silicon Data's (on 27 November the two were level). The widest gap in the window, $0.67, came on 17 and 18 December, when Ornn printed $2.52, its lowest value in the window. Ornn's own range summary puts its lowest H100 settle since 20 September at $2.46.

## Why the two indexes disagree

The two providers build their numbers differently, and the differences line up with what the table shows.

**Ornn counts executed on-demand rentals and nothing else.** Its methodology describes each index as the volume-weighted, winsorized mean of executed transaction prices for a GPU type over a one-hour window. Offers and indicative prices are excluded. Reserved, long-term and forward contracts are outside the index and are published separately as a term curve. Extreme prices are pulled in to percentile bounds rather than dropped, and Ornn does not publish the percentile it uses. It applies no minimum trade size and no smoothing across windows. Contributing providers are anonymous, and their number is not disclosed.

**Silicon Data standardizes every record to a benchmark contract.** Its index page describes a four-step process: convert each rental record to a per-GPU hourly rate, filter out reporting errors, adjust each record to a benchmark-equivalent contract (rental type, geography, CPU platform and GPU variant), then combine provider-level prices into a weighted average across providers. Its H100 page describes the output as a standardized measure of realized H100 rental prices, with inputs from neocloud providers and GPU marketplaces. The same page names the mix of on-demand and reserved commitments as one of the things that moves prices. It does not publish its weights, or say how much of its input is executed trades as opposed to observed prices.

Read together, the methods explain the shapes in the data, without telling us the cause of any single move:

- An index of raw on-demand trades, weighted by volume, moves when the mix of who traded that hour changes. Ornn's daily swings fit that.
- An index that adjusts every record to one benchmark contract and averages across providers would, in our reading, be expected to move slowly. Silicon Data's flat line fits that.
- On-demand only versus a standardized blend of contract types can put either index above the other, depending on the chip. The table shows exactly that: Ornn lower on A100 and H100, higher on H200, B200 and B300.

Ornn's H100 page reports December's decline without giving a cause, and we found no explanation from either provider.

## What neither index tells you

Both indexes leave gaps a buyer should know about.

- **Ornn's sample is not disclosed.** No provider names, no provider count, no daily trade volume, and no published winsorization bound. Its methodology says an oversight committee of three to five members, with an independent majority, is being set up, and that a statement of alignment with the IOSCO benchmark principles is planned but not yet published.
- **Ornn excludes reserved capacity.** If you are signing a one-year or three-year reservation, the OCPI headline number is not the price of that contract. Ornn publishes a separate term curve for that.
- **Silicon Data does not publish its weights or its trade share.** Its coverage claims (95% of neocloud GPU providers, more than 80% of the global rental market) come from its own page and include no provider or SKU counts.
- **Silicon Data's H100 page contradicts itself.** Its FAQ states a current H100 price of $2.53 per GPU-hour, with no date, while the headline and daily table on the same page show $3.19.
- **The change windows differ.** Ornn's one-month change and Silicon Data's 28-day change do not cover exactly the same days. For the H100, the shared daily data above avoids that problem.

## Where posted prices sit

Both indexes are separate from the prices providers post on their own websites. A survey of 13 providers' pages on 3 December 2026 found on-demand H100 SXM prices from $2.69 to $8.07 per GPU-hour, H200 from $3.59 to $8.14, and B200 from $5.98 to $14.38.

Ornn's 18 December H100 settle of $2.52 is below the lowest posted H100 price in that survey. The two numbers measure different things: a volume-weighted average of what was paid, and the price a provider advertises to anyone. They were also taken 15 days apart.

## Why these indexes matter beyond pricing pages

Both indexes are now used outside of blog posts and comparison tables.

- Ornn's H100 and B200 indexes are listed on Bloomberg as ORNNH100 and ORNNB200. Silicon Data's H100, A100 and B200 indexes are listed as SDH100RT, SDA100RT and SDB200RT.
- Ornn's site links to an ICE Futures US exchange notice, a spec sheet for Ornn Compute Futures, for the fourth quarter of 2026.
- Polymarket runs a question on whether Ornn's average H100 price for December 2026 will be above $3.20, according to Quiver Quant, which reported a $53,999 position against it in early December. Ornn's December average through 18 December is $2.84 by our arithmetic from its daily settles.

When a contract settles against one index, the choice of index decides the payout. The same applies to any rental agreement or internal budget that references a published price.

## The Blackwell numbers next to Nvidia's reported terms

On 17 December, Bloomberg reported terms Nvidia has proposed to cloud providers outside the US for Vera Rubin 200 systems that Nvidia would keep owning. According to FourWeekMBA's summary of that report, Nvidia would take roughly the first $5 per GPU-hour, the cloud provider would keep revenue from about $5 to $8, and revenue above $8 would be shared in a ratio that was not reported. Quartz noted the draft terms could still change. Neither index lists Vera Rubin yet.

For reference, the current-generation Blackwell readings on 18 December were $7.54 (Silicon Data) and $8.13 (Ornn) for the B200, and $9.00 (Silicon Data) and $10.21 (Ornn) for the B300.

For how H200 pricing looked earlier this year, see our April post on the [H200 price](/h200-price/).

## Which number to use

The methods suggest different uses. None of this is a forecast.

- **Negotiating on-demand or short-term capacity:** Ornn's index is the closer match, because it only counts executed on-demand rentals. Expect it to move day to day, and look at a weekly or monthly average rather than one settle.
- **Budgeting or tracking a trend over months:** Silicon Data's index has moved slowly in the data above and adjusts records for rental terms, so it is easier to plan against. Expect short spot swings to show up less in it.
- **Signing a reservation:** neither headline number is the price of a one-year or three-year contract. Ask for term pricing, and if you reference an index, name which one, which ticker, and which settlement date.
- **Comparing quotes:** a provider's posted price, Ornn's settle and Silicon Data's reading are three different measurements. When someone cites "the market price of an H100", ask which of the three they mean.

## FAQ

**What is the H100 rental price in December 2026?**

It depends on the measure. On 18 December 2026, Ornn's trade-based index settled at $2.52 per GPU-hour and Silicon Data's neocloud index read $3.19. Posted on-demand prices surveyed on 3 December ranged from $2.69 to $8.07.

**Why did the Ornn H100 index fall in December?**

Ornn has not given a reason, and we found none from other sources we checked. Its H100 index fell from $3.13 on 30 November to $2.52 on 18 December, a drop of 19.5%.

**What is the Ornn Compute Price Index?**

A daily benchmark of GPU rental prices built from executed on-demand rentals. Each value is the volume-weighted, winsorized mean of transaction prices over a rolling one-hour window. Reserved and forward contracts are excluded.

**What is the Silicon Data H100 index?**

A daily index of standardized hourly H100 rental prices from neocloud providers and GPU marketplaces. Each record is adjusted to a benchmark contract and combined into a weighted average across providers. Hyperscaler prices are published as a separate reading.

**Why is Ornn's H200 price higher than Silicon Data's when its H100 price is lower?**

Neither provider has explained the gap. The methods differ (on-demand trades only versus a standardized blend of contract types), which can put either index above the other depending on the chip.

**Are these indexes used for trading?**

Both are listed on Bloomberg. Ornn's site links to an ICE Futures US spec sheet for Ornn Compute Futures, and Polymarket has a question that settles on Ornn's December H100 average.

**Do the indexes include reserved GPU contracts?**

Ornn's headline indexes do not; it publishes reserved and forward pricing separately as a term curve. Silicon Data says it adjusts records for rental type, but does not say how much of its input is reserved.

**What will Nvidia's Vera Rubin cost to rent?**

No public rental price exists yet. Bloomberg reported on 17 December that Nvidia proposed taking roughly the first $5 per GPU-hour of rental revenue from non-US cloud providers, with providers keeping revenue up to about $8.

*Sources: [Ornn H100 SXM index page](https://data.ornn.com/markets/h100-sxm), [Ornn OCPI methodology](https://data.ornn.com/methodology), [Ornn markets overview](https://data.ornn.com/markets), [Silicon Data H100 index](https://www.silicondata.com/products/silicon-index/h100), [Silicon Data GPU rental indices](https://www.silicondata.com/products/silicon-index), [GPUWerk provider price survey, 3 Dec 2026](https://gpuwerk.com/blog/h100-h200-b200-rental-prices/), [Quiver Quant on the Polymarket H100 question](https://www.quiverquant.com/news/A+trader+just+placed+a+$54K+bet+against+H100+average+rental+price+in+December+2026+above+$3.20), [Quartz on Nvidia's proposed terms](https://qz.com/nvidia-proposing-revenue-sharing-terms-ai-chip-leasing-121726), [FourWeekMBA on the Bloomberg report](https://fourweekmba.com/ai-nvidia-proposes-taking-the-first-5-an-hour-of-gpu-rentals/)*
