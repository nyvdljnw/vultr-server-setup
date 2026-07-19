# Vultr vs Hetzner Pricing 深度对比：共享vCPU、专用vCPU、ARM套餐哪个更值？新手怎么选不踩坑？（含2026最新涨价分析与全套餐价格表）

Last month I spun up a 4-vCPU, 8GB test server on Vultr for $48/month. Same specs on Hetzner's dedicated CCX13 plan run €42.99—about $46 at current rates. Forty cents apart. But the Hetzner box ships with 20TB of included traffic, while Vultr hands you 6TB. That single gap tells you everything about the **vultr vs hetzner pricing** debate: the monthly number on the price tag is the easy part. The real cost lives in the bandwidth, the overage rates, the region you pick, and—after June 2026—whether Hetzner's latest price hike wiped out the gap you were counting on.

This is a side-by-side pricing breakdown for anyone weighing Vultr and Hetzner in 2026. We'll compare shared vCPU plans, dedicated vCPU plans, ARM instances, included traffic, overage fees, and the promo credits that actually shift the math for new accounts. By the end you should be able to point at a use case and know which provider's invoice will look smaller at the end of the month.

> **Plain language summary:** Vultr wins on global reach (33 regions vs Hetzner's 6) and offers new-user credits up to $300, but Hetzner still beats it on per-spec price for most shared and ARM workloads—though the June 2026 price increase narrowed that lead significantly for dedicated vCPU plans.

---

## **What "Vultr vs Hetzner Pricing" Actually Compares**

Vultr and Hetzner are both infrastructure-as-a-service providers selling virtual servers by the hour and month. The pricing comparison matters because they occupy the same "developer-friendly cloud" tier—cheaper than AWS/Azure/GCP, more polished than budget hosts—but they structure costs very differently. Vultr charges per gigabyte for bandwidth overage at $0.01/GB and includes modest traffic allowances. Hetzner bundles 20TB on most cloud plans and charges €1 ($1.20) per excess terabyte. That traffic policy alone can flip which provider is cheaper for media-heavy or high-traffic workloads.

According to VPSBenchmarks, which has tested 11 plans across both providers, Hetzner holds a consistency score of 71 versus Vultr's 61—meaning Hetzner's same-spec servers deliver more predictable performance across trials. Vultr counters with 31+ data center regions compared to Hetzner's six locations in Germany, Finland, the USA, and Singapore.

---

## **The Big Picture: Vultr vs Hetzner Pricing by Category**

Before diving into individual plans, here's the headline comparison across the three categories most people actually buy.

| Category | Vultr starting price | Hetzner starting price | Winner on raw price |
|---|---|---|---|
| Shared vCPU (entry) | $5/mo (1 vCPU, 1GB, 1TB) | €5.49/mo ≈ $5.90 (CX23, 2 vCPU, 4GB, 20TB) | Hetzner (more specs, more traffic) |
| ARM instances | Not currently offered as a distinct line | €5.99/mo ≈ $6.45 (CAX11, 2 vCPU, 4GB) | Hetzner by default |
| Dedicated vCPU | $30/mo (1 vCPU, 4GB, 4TB) | €42.99/mo ≈ $46.20 (CCX13, 2 vCPU, 8GB, 20TB) | Mixed—Vultr cheaper entry, Hetzner more bundled |

Two things jump out. First, Hetzner's shared CX and ARM CAX lines still undercut Vultr on price-per-spec by a clear margin, mainly because of the 20TB traffic bundle. Second, on dedicated vCPU, Vultr's $30 entry is cheaper than Hetzner's €42.99 CCX13—but you get half the RAM and a quarter the traffic.

👉 [**Check Vultr's current cloud compute plans and pricing**](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)

---

## **Vultr Plans & Pricing: Full Breakdown**

Vultr splits its compute lineup into Cloud Compute (shared vCPU) and Optimized Cloud Compute (dedicated vCPU), with several sub-tiers under each. Here are the main tiers with current published prices.

### **Cloud Compute — Regular Performance (shared vCPU, regular SSD)**

| vCPU | RAM | Storage | Bandwidth | Monthly | Hourly |
|---|---|---|---|---|---|
| 1 | 0.5 GB | 10 GB | 0.5 TB | $2.50 (IPv6 only) / $3.50 | $0.004 / $0.005 |
| 1 | 1 GB | 25 GB | 1 TB | $5 | $0.007 |
| 1 | 2 GB | 55 GB | 2 TB | $10 | $0.015 |
| 2 | 2 GB | 65 GB | 3 TB | $15 | $0.022 |
| 2 | 4 GB | 80 GB | 3 TB | $20 | $0.030 |
| 4 | 8 GB | 160 GB | 4 TB | $40 | $0.060 |
| 6 | 16 GB | 320 GB | 5 TB | $80 | $0.119 |
| 8 | 32 GB | 640 GB | 6 TB | $160 | $0.238 |
| 16 | 64 GB | 1280 GB | 10 TB | $320 | $0.476 |
| 24 | 96 GB | 1600 GB | 15 TB | $640 | $0.952 |

👉 [**Start with Vultr Regular Performance from $5/month**](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)

### **Cloud Compute — High Frequency (shared vCPU, 3GHz+ Intel, NVMe)**

| vCPU | RAM | Storage | Bandwidth | Monthly | Hourly |
|---|---|---|---|---|---|
| 1 | 1 GB | 32 GB | 1 TB | $6 | $0.009 |
| 1 | 2 GB | 64 GB | 2 TB | $12 | $0.018 |
| 2 | 2 GB | 80 GB | 3 TB | $18 | $0.027 |
| 2 | 4 GB | 128 GB | 3 TB | $24 | $0.036 |
| 3 | 8 GB | 256 GB | 4 TB | $48 | $0.071 |
| 4 | 16 GB | 384 GB | 5 TB | $96 | $0.143 |
| 6 | 24 GB | 448 GB | 6 TB | $144 | $0.214 |
| 8 | 32 GB | 512 GB | 7 TB | $192 | $0.286 |
| 12 | 48 GB | 768 GB | 8 TB | $256 | $0.381 |

### **Optimized Cloud Compute — General Purpose (dedicated vCPU, NVMe)**

| vCPU | RAM | Storage | Bandwidth | Monthly | Hourly |
|---|---|---|---|---|---|
| 1 | 4 GB | 30 GB | 4 TB | $30 | $0.045 |
| 2 | 8 GB | 50 GB | 5 TB | $60 | $0.089 |
| 4 | 16 GB | 80 GB | 6 TB | $120 | $0.179 |
| 8 | 32 GB | 160 GB | 7 TB | $240 | $0.357 |
| 16 | 64 GB | 320 GB | 8 TB | $480 | $0.714 |
| 24 | 96 GB | 480 GB | 9 TB | $720 | $1.071 |
| 32 | 128 GB | 640 GB | 9 TB | $960 | $1.429 |
| 40 | 160 GB | 768 GB | 10 TB | $1,200 | $1.786 |
| 64 | 192 GB | 960 GB | 11 TB | $1,920 | $2.857 |
| 96 | 256 GB | 1280 GB | 12 TB | $3,840 | $5.714 |

Vultr also runs CPU Optimized, Memory Optimized, and Storage Optimized dedicated tiers, plus Cloud GPU plans starting around $0.50/GPU/hour for fractional NVIDIA cards and climbing past $19/hour for 8×H100 configurations. Full GPU pricing sits on the pricing page.

👉 [**Compare all Vultr optimized and GPU plans side by side**](https://www.vultr.com/pricing/?ref=9738262-9J)

---

## **Hetzner Plans & Pricing: Full Breakdown (Post-June 2026)**

Hetzner restructured its cloud pricing on June 15, 2026. The increases hit dedicated vCPU plans hardest—CCX13 went from €15.99 to €42.99 monthly in Germany, roughly a 2.7× jump. Shared CPX plans in the US saw similar spikes. The prices below reflect the current published rates.

### **Cost-Optimized Shared vCPU — CX Series (Germany/Finland only)**

| Plan | vCPU | RAM | Storage | Traffic | Monthly (€) | Monthly ($) |
|---|---|---|---|---|---|---|
| CX23 | 2 | 4 GB | 40 GB | 20 TB | €5.49 | $6.49 |
| CX33 | 4 | 8 GB | 80 GB | 20 TB | €8.49 | $9.99 |
| CX43 | 8 | 16 GB | 160 GB | 20 TB | €15.99 | $18.49 |
| CX53 | 16 | 32 GB | 320 GB | 20 TB | €29.49 | $34.99 |

### **ARM Instances — CAX Series (Ampere processors)**

| Plan | vCPU | RAM | Storage | Traffic | Monthly (€) | Monthly ($) |
|---|---|---|---|---|---|---|
| CAX11 | 2 | 4 GB | 40 GB | 20 TB | €5.99 | $6.99 |
| CAX21 | 4 | 8 GB | 80 GB | 20 TB | €10.49 | $12.49 |
| CAX31 | 8 | 16 GB | 160 GB | 20 TB | €20.99 | $24.99 |
| CAX41 | 16 | 32 GB | 320 GB | 20 TB | €40.99 | $48.49 |

### **Regular Performance Shared vCPU — CPX Series (Germany/Finland)**

| Plan | vCPU | RAM | Storage | Traffic | Monthly (€) | Monthly ($) |
|---|---|---|---|---|---|---|
| CPX22 | 2 | 4 GB | 80 GB | 20 TB | €19.49 | $22.99 |
| CPX32 | 4 | 8 GB | 160 GB | 20 TB | €35.49 | $41.99 |
| CPX42 | 8 | 16 GB | 320 GB | 20 TB | €69.49 | $81.99 |
| CPX52 | 12 | 24 GB | 480 GB | 20 TB | €100.49 | $118.99 |
| CPX62 | 16 | 32 GB | 640 GB | 20 TB | €129.99 | $152.99 |

### **Dedicated vCPU — CCX Series (General Purpose, Germany/Finland)**

| Plan | vCPU | RAM | Storage | Traffic | Monthly (€) | Monthly ($) |
|---|---|---|---|---|---|---|
| CCX13 | 2 | 8 GB | 80 GB | 20 TB | €42.99 | $50.49 |
| CCX23 | 4 | 16 GB | 160 GB | 20 TB | €85.99 | $101.49 |
| CCX33 | 8 | 32 GB | 240 GB | 20 TB | €138.49 | $162.99 |
| CCX43 | 16 | 64 GB | 360 GB | 20 TB | €275.99 | $325.49 |
| CCX53 | 32 | 128 GB | 600 GB | 20 TB | €533.49 | $629.49 |
| CCX63 | 48 | 192 GB | 960 GB | 20 TB | €853.49 | $1,006.99 |

USA and Singapore pricing runs slightly higher—add roughly 1–3% for Ashburn/Hillsboro and 20–25% for Singapore on dedicated tiers.

---

## **Head-to-Head: Vultr vs Hetzner Pricing by Spec Tier**

This is where the comparison gets useful. Same rough specs, side by side, including traffic.

| Spec tier | Vultr plan | Vultr price | Vultr traffic | Hetzner plan | Hetzner price | Hetzner traffic |
|---|---|---|---|---|---|---|
| ~1 vCPU, 1GB | Regular 1GB | $5/mo | 1 TB | (no direct match) | — | — |
| 2 vCPU, 2GB | Regular 2GB | $15/mo | 3 TB | (no direct match) | — | — |
| 2 vCPU, 4GB | Regular 4GB | $20/mo | 3 TB | CX23 | €5.49 ≈ $5.90 | 20 TB |
| 4 vCPU, 8GB | Regular 8GB | $40/mo | 4 TB | CX33 | €8.49 ≈ $9.15 | 20 TB |
| 2 vCPU, 8GB (dedicated) | GP 2 vCPU | $60/mo | 5 TB | CCX13 | €42.99 ≈ $46.30 | 20 TB |
| 4 vCPU, 16GB (dedicated) | GP 4 vCPU | $120/mo | 6 TB | CCX23 | €85.99 ≈ $92.60 | 20 TB |
| 8 vCPU, 32GB (dedicated) | GP 8 vCPU | $240/mo | 7 TB | CCX33 | €138.49 ≈ $149.10 | 20 TB |

The pattern holds across tiers: Hetzner's shared CX line gives you 2–4× the RAM and 5–20× the traffic for a fraction of Vultr's shared-VM price. On dedicated vCPU, the gap narrows after the June 2026 increase but Hetzner still wins on RAM-per-dollar and traffic. Vultr's advantage shows up when you need a region Hetzner doesn't cover, or when you want the High Frequency NVMe tier with 3GHz+ clocks for single-threaded workloads.

👉 [**Get Vultr High Frequency plans starting at $6/month with NVMe storage**](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)

---

## **The Traffic Trap: Why Bandwidth Decides the Real Winner**

This is the part most comparison posts gloss over. Bandwidth overage is where invoices surprise people.

Vultr includes anywhere from 0.5TB to 15TB depending on plan, then charges $0.01 per gigabyte over the cap. That's $10 per terabyte. Hetzner includes 20TB on every cloud plan and charges €1 ($1.20) per excess terabyte. Same overage, Hetzner is roughly 8× cheaper per terabyte.

Run a media site pushing 30TB a month on Vultr's $40 Regular 8GB plan (4TB included)? You'll pay $260 in overage alone. On Hetzner's CX33 (€8.49, 20TB included), overage for the same 30TB adds €10—about $11. The monthly bill: $300 vs $20. That's not a typo.

Reddit threads on r/selfhosted and r/hetzner repeatedly flag this. One user migrating from Vultr to Hetzner noted their bill dropped from "hundreds a month to under €50" purely because of traffic economics, even though the compute specs were comparable.

> **Plain language summary:** If your project pushes more than a few terabytes of outbound traffic per month, Hetzner's 20TB inclusion and €1/TB overage will almost always beat Vultr's $10/TB overage, regardless of which compute plan you compare.

---

## **The June 2026 Hetzner Price Hike: What Actually Changed**

Hetzner announced a sweeping price adjustment effective June 15, 2026, 8 AM CEST. According to Hetzner's official price-adjustment documentation and a breakdown by Northflank, dedicated vCPU plans saw the steepest increases.

A few numbers from Hetzner's published adjustment table, Germany/Finland region:

- **CCX13**: €15.99 → €42.99 monthly (≈2.69× increase)
- **CCX23**: €31.49 → €85.99 monthly (≈2.73× increase)
- **CCX33**: €62.49 → €138.49 monthly (≈2.22× increase)
- **CPX31 (USA)**: $24.99 → $73.49 monthly (≈2.94× increase)
- **CAX11**: €4.49 → €5.99 monthly (≈1.33× increase)

The ARM CAX line got off relatively lightly—about a 33% bump. The shared CX line went up modestly. Dedicated CCX took the brunt. Pre-June 2026 orders keep the old pricing, but new orders and rescales now pay the higher rates.

What this means for the vultr vs hetzner pricing comparison: Hetzner's dedicated vCPU advantage over Vultr shrank. Before the hike, CCX13 at €15.99 was absurdly cheap against Vultr's $60 General Purpose 2 vCPU. Now at €42.99 it's still cheaper, but the "no-brainer" gap closed. The shared CX and ARM tiers, however, remain clearly ahead of Vultr on price-per-spec.

---

## **How to Choose Between Vultr and Hetzner: Step-by-Step**

1. **List your required region.** If you need latency to users in South America, Africa, India, South Korea, Japan, or Australia, Vultr has data centers there. Hetzner does not. Pick Vultr.
2. **Estimate monthly outbound traffic.** Under 3TB, either provider works. Over 5TB, Hetzner's 20TB inclusion and €1/TB overage will save real money.
3. **Decide on CPU type.** Single-threaded PHP, real-time apps, game servers with tick-rate sensitivity? Vultr's High Frequency tier runs 3GHz+ Intel Xeon with NVMe. Hetzner's shared CPX uses newer AMD EPYC but doesn't advertise a high-clock tier.
4. **Check ARM compatibility.** If your stack runs on ARM (most modern Linux workloads, containers, Node, Go, Rust), Hetzner's CAX11 at €5.99 for 2 vCPU/4GB is one of the cheapest credible cloud servers on the market.
5. **Compare the promo credits.** Vultr offers new accounts up to $300 in promotional credit valid 30 days, plus a VULTRMATCH code that doubles your first deposit up to $100. Hetzner has no comparable new-user credit program.
6. **Factor in support and SLA.** Hetzner publishes a 99.9% uptime SLA with credits for outages, plus ISO/IEC 27001 certification on its German and Finnish data centers. Vultr does not publish a formal SLA on standard cloud compute.

👉 [**Claim Vultr's $300 new-user credit and test it against your workload**](https://www.vultr.com/?ref=9738262-9J)

---

## **Where Vultr Still Wins Despite Higher Per-Spec Pricing**

Hetzner's price advantage is real, but it's not universal. A few scenarios where Vultr is the better call:

**Geographic coverage.** Vultr runs 33 cloud regions including Santiago, Chennai, Seoul, Tokyo, Osaka, Mumbai, Johannesburg, Sydney, and Tel Aviv. Hetzner has six: Falkenstein, Nuremberg, Helsinki, Ashburn, Hillsboro, Singapore. If your users are in Bangalore, Hetzner's closest option is Helsinki at ~150ms latency. Vultr's Mumbai region sits at ~20ms.

**High Frequency NVMe tier.** Vultr's High Frequency plans run 3GHz+ Intel Xeon CPUs with NVMe storage. For PHP workloads, WordPress, Magento, or anything single-thread-bound, the clock speed matters more than core count. Hetzner's shared CPX uses AMD EPYC with good multi-thread throughput but lower per-core clock. Reddit users on r/selfhosted have noted Vultr HF gives better single-threaded PHP performance while Hetzner offers more RAM per dollar.

**New-user credits.** The $300 promotional credit (30-day validity) and the VULTRMATCH deposit-match up to $100 effectively make Vultr free for the first month of testing. For a short-term project, a hackathon, or a proof-of-concept deployment, that credit can be the deciding factor. Hetzner has no equivalent.

**GPU selection.** Vultr offers fractional NVIDIA GPUs starting around $0.50/GPU/hour, plus H100 and GH200 configurations. Hetzner only recently entered the GPU space and its dedicated GPU server pricing (separate from cloud) is less granular.

👉 [**Explore Vultr's GPU and High Frequency options with $300 trial credit**](https://www.vultr.com/pricing/?ref=9738262-9J)

---

## **Trust Signals and Independent Benchmarks**

VPSBenchmarks, an independent testing service that has run 11 plans across both providers as of June 2026, reports Hetzner with a consistency score of 71 versus Vultr's 61. Higher consistency means less performance variation between same-spec servers provisioned at different times.

On provisioning speed, VPSBenchmarks measured Hetzner averaging 25 seconds from order to accepting connections, against Vultr's 85 seconds across 12 sample creations. Neither is slow in absolute terms, but Hetzner is notably faster to first boot.

Hetzner publishes a 99.9% uptime SLA with service credits for defined outages, ISO/IEC 27001 certification on its Falkenstein, Nuremberg, and Helsinki data centers, and BSI C5 certification for transparency. The company reports over 400,000 customers. Vultr, named a Major Player in the IDC MarketScape for Worldwide Public Cloud Infrastructure, operates 33 regions and emphasizes its global footprint but does not publish a formal SLA on standard cloud compute tiers.

User sentiment on Reddit's r/hetzner and r/selfhosted consistently praises Hetzner's price-to-performance ratio, with multiple threads documenting migrations from Vultr and DigitalOcean driven by cost. Counter-sentiment on r/Vultr flags occasional account-suspension and payment-verification friction—worth noting if you're signing up from a region Vultr's fraud screening treats cautiously.

---

## **FAQ: Vultr vs Hetzner Pricing**

**Is Hetzner still cheaper than Vultr after the June 2026 price increase?**

On shared vCPU (CX and CPX lines) and ARM (CAX), yes—Hetzner remains cheaper per spec, mainly because of the 20TB traffic inclusion. On dedicated vCPU (CCX), Hetzner is still cheaper than Vultr's General Purpose tier but the gap narrowed from roughly 4× to about 1.3× after the hike.

**How much bandwidth does Hetzner include compared to Vultr?**

Every Hetzner cloud plan includes 20TB of outbound traffic per month. Vultr's included traffic ranges from 0.5TB on the smallest Regular plan to 15TB on the largest. Hetzner charges €1 ($1.20) per excess terabyte; Vultr charges $0.01 per gigabyte, which works out to $10 per terabyte—about 8× Hetzner's overage rate.

**Does Vultr offer free credits for new users?**

Yes. Vultr runs promotional codes including up to $300 in free credit valid for 30 days, and the VULTRMATCH code which doubles your first deposit up to $100. Hetzner does not currently offer a comparable new-user credit program.

**Which provider has more data center locations?**

Vultr operates 33 cloud regions across the Americas, Europe, Asia, Africa, and the Middle East. Hetzner has six: three in Europe (Falkenstein, Nuremberg, Helsinki), two in the USA (Ashburn, Hillsboro), and one in Asia (Singapore).

**Can I run ARM workloads on Vultr?**

Vultr does not currently market a dedicated ARM instance tier the way Hetzner does with its CAX line (Ampere processors). If ARM is a requirement, Hetzner's CAX11 at €5.99/month for 2 vCPU and 4GB is one of the cheapest credible ARM cloud servers available.

**Does either provider charge for inbound traffic?**

Neither Vultr nor Hetzner charges for inbound (incoming) traffic. Overage fees apply only to outbound (egress) traffic beyond the included allowance.

---

## **The Verdict: Who Wins on Price in 2026?**

For most shared-vCPU and ARM workloads serving users in regions Hetzner covers, Hetzner still wins the **vultr vs hetzner pricing** comparison on raw monthly cost—especially once you factor in the 20TB traffic bundle. A €5.49 CX23 with 2 vCPU, 4GB RAM, and 20TB of traffic against Vultr's $20 Regular 4GB with 3TB is not a close fight.

For dedicated vCPU, the June 2026 hike made Hetzner less dominant than it was, but CCX13 at €42.99 still undercuts Vultr's $60 General Purpose 2-vCPU plan while doubling the RAM and quadrupling the traffic.

Vultr earns its premium when you need a region Hetzner doesn't have, when single-threaded clock speed matters (High Frequency tier), when you want to burn $300 of promo credit on a short project, or when you need GPU instances with flexible fractional pricing.

Pick Hetzner if your users are in Europe or the US coasts, your traffic is non-trivial, and your workload tolerates AMD EPYC clock speeds. Pick Vultr if global reach, high-clock NVMe, or promo credits tip the scale.

👉 [**Start with Vultr and claim up to $300 in new-user credits**](https://www.vultr.com/?ref=9738262-9J)

👉 [**Compare every Vultr plan and GPU option on the pricing page**](https://www.vultr.com/pricing/?ref=9738262-9J)
