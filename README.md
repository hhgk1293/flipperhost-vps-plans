# FlipperHost Deals: What the Live Promo Prices Are, Which of the Three VPS Plans Fits Your Workload, and What the Order Page Leaves Out (Full Plan Tables + Test IPs)

FlipperHost's current promo listing has three plans: a 3GB KVM VPS at **$39.99/year**, a 5GB KVM at **$69.99/year** (or $6.99/month), and a 6GB OpenVZ 7 VPS at **$59.99/year** (or $5.99/month). Each one comes with full root access, a single IPv4 address and a 1Gbps network port. The page was published for Black Friday and was still live on 4 December 2026. It carries no end date, so those prices are live right now; nobody can promise how long they stay that way.

Below are the current three plans in full, the six plans from the previous promo round, the separate monthly catalog that sits on the company homepage, the annual-versus-monthly math, and the details that decide whether a $39.99 VPS is actually the right buy for you.

> **Quick pick**
> - Most people should start with **KVM3GB at $39.99/year**: 3GB RAM, 45GB SSD, 7TB monthly transfer, about **$3.33/month** effective.
> - Need more RAM and more traffic: **KVM5GB at $69.99/year**, 5GB RAM and 10TB.
> - Running several small sites or a network-heavy relay on a tight budget: **OVZ6GB at $59.99/year**, 6GB RAM and 12TB.
>
> 👉 [See the three current FlipperHost promo plans and their prices](https://www.flipperhost.com/billing/aff.php?aff=395)

## The current promo plans in full

| Plan | vCPU / RAM / SSD | Monthly transfer | Price | Order |
| --- | --- | --- | --- | --- |
| Flipper KVM3GB | 2 vCPU / 3GB / 45GB SSD | 7TB | **$39.99/year** | [Open the KVM3GB promo listing](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Flipper KVM5GB | 4 vCPU / 5GB / 75GB SSD | 10TB | **$69.99/year** or $6.99/month | [Open the KVM5GB promo listing](https://www.flipperhost.com/billing/aff.php?aff=395) |
| Flipper OVZ6GB | 6 vCPU / 6GB / 100GB SSD (OpenVZ 7) | 12TB | **$59.99/year** or $5.99/month | [Open the OVZ6GB promo listing](https://www.flipperhost.com/billing/aff.php?aff=395) |

All three list a 1Gbps port, full root and one IPv4. The promo text names Atlanta, Los Angeles and New York as the locations. The node information published alongside the plans tells a slightly narrower story: KVM on Los Angeles and New York, OpenVZ 7 on Los Angeles and Atlanta. If a specific city matters to you, confirm it in the cart before paying.

## The previous round, still worth knowing

These were published in October 2026 and the specs have not been contradicted since. Whether the order buttons still accept new orders is something the promo page does not say, so check the price that appears in the cart rather than trusting the listing.

| Plan | vCPU / RAM / SSD | Monthly transfer | Price | Order |
| --- | --- | --- | --- | --- |
| 2GB KVM | 2 vCPU / 2GB / 35GB | 5TB | $29.99/year | [Check whether the 2GB KVM tier is still orderable](https://www.flipperhost.com/billing/aff.php?aff=395) |
| 4GB KVM | 3 vCPU / 4GB / 60GB | 8TB | $59.99/year or $5.99/month | [Check whether the 4GB KVM tier is still orderable](https://www.flipperhost.com/billing/aff.php?aff=395) |
| 6GB KVM | 5 vCPU / 6GB / 100GB | 12TB | $79.99/year or $7.99/month | [Check whether the 6GB KVM tier is still orderable](https://www.flipperhost.com/billing/aff.php?aff=395) |
| 8GB KVM | 7 vCPU / 8GB / 150GB | 20TB | $99.99/year or $9.99/month | [Check whether the 8GB KVM tier is still orderable](https://www.flipperhost.com/billing/aff.php?aff=395) |
| 4GB OpenVZ 7 | 4 vCPU / 4GB / 60GB | 8TB | $44.99/year or $4.49/month | [Check whether the 4GB OpenVZ tier is still orderable](https://www.flipperhost.com/billing/aff.php?aff=395) |
| 8GB OpenVZ 7 | 7 vCPU / 8GB / 150GB | 20TB | $89.99/year or $8.99/month | [Check whether the 8GB OpenVZ tier is still orderable](https://www.flipperhost.com/billing/aff.php?aff=395) |

Two things to carry into that table. First, the 4GB KVM price is $59.99/year; an older $44.99 figure that circulated in a promo write-up belongs to the OpenVZ 4GB plan, not the KVM one. Second, the ORDER link attached to the 8GB OpenVZ plan on the October page pointed at the KVM8GB product instead. If you want OpenVZ 8GB, ask support to confirm the right product before checkout.

## The homepage catalog is a different product line

FlipperHost's front page sells monthly VPS plans at prices and uplink speeds that do not match the promo plans. These are managed in places, include cPanel/WHM on the upper tiers, and quote 100Mbps to 600Mbps public uplinks instead of the 1Gbps port on the promo boxes. Compare them with the promo plans and you will be comparing two catalogs, not two discounts on the same thing.

| Price/month | RAM / Disk | Transfer | Cores & uplink | Notes |
| --- | --- | --- | --- | --- |
| $6.95 | 768MB / 20GB | 1000GB | 1 core, 100Mbps | Virtualizor, full root |
| $9.99 | 1024MB / 40GB | 3000GB | 1 core, 100Mbps | listed twice on the page |
| $14.95 | 2048MB / 60GB | 6000GB | 2 cores, 100Mbps | full root |
| $17.99 | 2048MB / 50GB | 5000GB | 2 cores, 200Mbps | full root |
| $19.95 | 3072MB / 80GB | 9000GB | 3 cores, 100Mbps | full root |
| $24.95 | 4096MB / 100GB | 15000GB | 4 cores, 100Mbps | full root |
| $24.99 | 3072MB / 80GB | 8000GB | 3 cores, 300Mbps | full root |
| $31.99 | 4096MB / 100GB | 10000GB | 4 cores, 300Mbps | full root |
| $34.99 | 2048MB / 80GB | 8000GB | 4 cores, 300Mbps | OpenVZ, cPanel/WHM, fully managed |
| $39.99 | 3072MB / 100GB | 10000GB | 4 cores, 300Mbps | OpenVZ, cPanel/WHM, fully managed |
| $44.99 | 4096MB / 150GB | Unmetered | 4 cores, 600Mbps | OpenVZ, fully managed |
| $44.99 | 3072MB / 80GB | 9000GB | 3 cores, 300Mbps | KVM, cPanel/WHM, fully managed |
| $49.99 | 4096MB / 100GB | Unmetered | 4 cores, 600Mbps | KVM, fully managed |

A separate cart page inside the billing system shows another set of tiers described with vSwap burst memory, which is the OpenVZ style of accounting. Three of them were marked out of stock when checked: Basic VPS US at $2.50/month (256MB dedicated, burst to 512MB, 25GB, 2000GB transfer), Standard at $4.95 (512MB, burst to 1024MB, 50GB), and Professional at $6.99 (1024MB, burst to 2048MB, 60GB). Premium at $9.95 (2048MB, 100GB, 8000GB), X Premium at $11.95 (3072MB, 125GB, 10000GB) and XX Premium at $13.95 (4096MB, 125GB, 15000GB) were listed with stock, the last one showing 68 available. These are monthly "starting from" prices on a different line, so do not line them up against the annual promo numbers.

## What the annual price actually saves

The promo page lists both billing cycles for two of the three current plans, which makes the annual discount easy to compute.

| Plan | Annual price | Effective monthly | Monthly billing × 12 | Saved by paying yearly |
| --- | --- | --- | --- | --- |
| KVM5GB | $69.99 | $5.83 | $83.88 | $13.89 (about 17%) |
| OVZ6GB | $59.99 | $5.00 | $71.88 | $11.89 (about 17%) |
| KVM3GB | $39.99 | $3.33 | not offered monthly | n/a |

The saving is real but modest, roughly one month free out of twelve. What the page does not state is the renewal rate. Every price above is a promotional price, and no document says year two costs the same. If you plan to keep the server for multiple years, put that question to support in writing before you order, because a $69.99 first year that renews at a much higher rate changes the whole comparison.

👉 [Start a KVM5GB order at the $69.99 annual rate](https://www.flipperhost.com/billing/aff.php?aff=395)

## KVM or OpenVZ: the cost per gigabyte decides it

The usual rule of thumb, from the October promo write-up, still holds: "If your workload is a little more CPU-intensive, I'd recommend KVM. If what you're doing just needs a datacenter point of presence for a lot of network, go for OpenVZ." OpenVZ shares the host kernel, so you get more cores and more RAM per dollar but cannot load your own kernel modules or run workloads that need a private kernel. KVM gives you a real virtual machine with its own kernel, which is what you want for Docker hosts, custom networking and anything that assumes it owns the machine.

The price-per-resource numbers make the trade-off concrete:

| Plan | Annual price | RAM | Cost per GB of RAM per year | Transfer | Cost per TB of monthly transfer per year |
| --- | --- | --- | --- | --- | --- |
| OVZ6GB | $59.99 | 6GB | **$10.00** | 12TB | **$5.00** |
| OVZ8GB (Oct) | $89.99 | 8GB | $11.25 | 20TB | $4.50 |
| OVZ4GB (Oct) | $44.99 | 4GB | $11.25 | 8TB | $5.62 |
| KVM8GB (Oct) | $99.99 | 8GB | $12.50 | 20TB | $5.00 |
| KVM3GB | $39.99 | 3GB | $13.33 | 7TB | $5.71 |
| KVM5GB | $69.99 | 5GB | $14.00 | 10TB | $7.00 |
| 2GB KVM (Oct) | $29.99 | 2GB | $15.00 | 5TB | $6.00 |

OVZ6GB is the cheapest RAM and the cheapest bandwidth in the current lineup. KVM3GB costs about a third more per gigabyte of memory and still lands under $3.50 a month. KVM5GB is the weakest value on a pure resource basis, and it is the right buy only if you specifically need 5GB of memory with a private kernel and cannot stretch to the 8GB tier.

## Ping before you pay

Four host nodes are documented, with test IPs you can check from your own connection:

| Location | Virtualization | Test IP | Node specifications |
| --- | --- | --- | --- |
| Los Angeles | KVM | 104.223.119.130 | Dual Xeon Gold 6152, 256GB RAM, 8×1.92TB SSD, hardware RAID-10 |
| New York | KVM | 192.3.185.50 | Dual Xeon E5-2680 v2, 256GB RAM, 8×2TB SSD, RAID-10 with BBU |
| Los Angeles | OpenVZ | 198.23.226.5 | Dual E5-2680 v2, 256GB RAM, 8×2TB SSD, RAID-10 |
| Atlanta | OpenVZ | 107.172.27.194 | Dual E5-2680 v2, 256GB RAM, 8×2TB SSD, RAID-10, 1Gbps unmetered |

Run a ping and an MTR or traceroute to the IP for the city you are considering. Twenty seconds of that tells you more about whether the server is usable from your location than any spec sheet. A Los Angeles box that answers in 180ms from Singapore is a bad choice for interactive SSH work and a fine choice for a nightly backup target.

One clarification on the "unmetered" wording: it describes the node's port, not your plan. KVM3GB is capped at 7TB a month, KVM5GB at 10TB, OVZ6GB at 12TB. Hitting the cap has no published overage rate and no published throttle behaviour, so plan your usage inside the allowance.

👉 [See current pricing for the Los Angeles and New York nodes](https://www.flipperhost.com/billing/aff.php?aff=395)

## Details on the order pages that affect the purchase

- **Stock is not uniform.** Three tiers on the billing cart page (Basic, Standard, Professional) showed zero availability. The promo plans did not display a stock count at all.
- **One order button is wrong.** On the previous round's page, the 8GB OpenVZ ORDER link pointed at the KVM8GB product. Confirm the virtualization type in the cart summary, not just the plan name.
- **Location lists disagree.** Marketing copy mentions Los Angeles, Dallas, Miami, Atlanta, Chicago and New York. The promo plans are tied to Los Angeles, New York and Atlanta. Do not assume Dallas or Chicago is available for a promo plan.
- **IPv6 is not mentioned.** Every plan lists one IPv4 address. If you need IPv6, ask first.
- **No public coupon code.** The promo pages carry no discount code field and no advertised code. Any percentage-off figure you see on a coupon aggregator is not backed by a FlipperHost page, so treat it as unverified.
- **Payment methods are broad.** 2Checkout, PayPal, all major credit cards, Alipay, UnionPay, Yandex.Money, Boleto Brasil, WebMoney, QIWI and Bitcoin are all accepted, which matters if you are paying from outside the US.
- **Refund terms are not on the promo pages.** The site maintains terms, AUP and SLA documents, but the promo listing restates none of them. Read those pages or open a live chat session before paying if a refund window is part of your decision.

## FAQ

**When does this pricing end?**
The page does not say. It was still live on 4 December 2026 with the Black Friday framing intact. Order while the price shows in the cart; if the cart shows a different number, the promo has changed.

**Will the renewal price be the same as the first year?**
Not stated anywhere on the promo pages. Ask support to confirm the renewal rate for the specific plan before you commit to an annual term.

**Can I get a refund if I do not like it?**
The promo pages do not publish a refund window. Check the terms and SLA documents or ask via live chat before ordering, and get the answer before the money leaves your account.

**Which plan do I actually need?**
A single lightweight site, a VPN endpoint, a monitoring node or a jump host fits comfortably in KVM3GB at $39.99/year. Several sites or a memory-hungry stack pushes you to KVM5GB. A high-traffic relay, a mirror or a batch of small containers with no kernel requirements is cheaper on OVZ6GB.

**Can I choose the datacenter?**
The promo names Atlanta, Los Angeles and New York, and the node information maps KVM to Los Angeles and New York, OpenVZ 7 to Los Angeles and Atlanta. Pick the city in the order form if the option appears, otherwise ask support before paying.

**Is the 1Gbps port unmetered?**
The port is described as unmetered on the host nodes. Your plan still has a monthly transfer allowance of 7TB, 10TB or 12TB depending on the tier.

## Which one to buy

If all you need is a US point of presence for a light workload, OVZ6GB at $59.99/year is the best value in the lineup: $10.00 per GB of RAM per year and $5.00 per TB of transfer, both the lowest of any plan here. If you need your own kernel, Docker, or the ability to tune the network stack, KVM3GB at $39.99/year covers most single-server jobs at $3.33 a month, and KVM5GB at $69.99 is the step up when 3GB of memory runs short.

Two things to confirm before checkout: that the plan you want is in stock in the city you want, and what it renews at. Neither answer is on the promo page.

👉 [Check the live FlipperHost promo prices and order a plan](https://www.flipperhost.com/billing/aff.php?aff=395)
