# Ethernet Servers KVM VPS: What the Five Plans Cost, Which One Fits Your Workload, and the Limits Buried in the Terms (Full Price Table, Renewal Rates, Free Upgrade)

Ethernet Servers sells five KVM VPS plans, from **$3/month** for 1 GB of RAM and 55 GB of SSD to **$48/month** for 16 GB and 640 GB. Prepay three years on the top plan and the effective rate is **$36/month**. Every plan includes a 10 Gbps port, unmetered inbound traffic, one IPv4 address plus a /64 IPv6 block, full root access and daily off-site backups.

Most readers should buy the **4 GB at $12** or the **8 GB at $24**. The 1 GB gets 55 GB of disk and 3 TB of outbound, which is more than a personal project will use, but 1 GB of RAM limits you to one small service. The 16 GB is for Windows, a database with a working set worth caching, or a stack of containers.

The rest of this page covers the full plan table, what each tier realistically runs, the difference between monthly and long-term billing, the free upgrade currently on offer, and the restrictions that decide whether this host suits you at all.

## Quick picks

- **One small site, a bot, an uptime monitor, a WireGuard endpoint, a secondary DNS node**: 1 GB at $3/mo. Add a swap file during setup.
- **A blog or small app with a database**: 2 GB at $6, or 4 GB at $12 if you also build on the box.
- **Several Docker containers, a staging copy, a site with real traffic**: 8 GB at $24.
- **Windows Server evaluation, a database with a large buffer pool, a dozen containers, parallel CI jobs**: 16 GB at $48, or $36 effective on the three-year term.

👉 [See all five KVM VPS plans and current prices](https://www.ethernetservers.com/aff.php?aff=3435)

## All five KVM VPS plans compared

| Plan | vCPU / RAM / SSD | Outbound | Monthly | Effective on 36 months | Order |
| --- | --- | --- | --- | --- | --- |
| 1 GB | 1 core / 1 GB / 55 GB | 3 TB | $3.00 | $2.25 | [1 GB at $3/mo](https://www.ethernetservers.com/aff.php?aff=3435) |
| 2 GB | 1 core / 2 GB / 80 GB | 5 TB | $6.00 | $4.50 | [2 GB at $6/mo](https://www.ethernetservers.com/aff.php?aff=3435) |
| 4 GB | 2 cores / 4 GB / 160 GB | 8 TB | $12.00 | $9.00 | [4 GB at $12/mo](https://www.ethernetservers.com/aff.php?aff=3435) |
| 8 GB | 4 cores / 8 GB / 320 GB | 12 TB | $24.00 | $18.00 | [8 GB at $24/mo](https://www.ethernetservers.com/aff.php?aff=3435) |
| 16 GB | 6 cores / 16 GB / 640 GB | 16 TB | $48.00 | $36.00 | [16 GB at $48/mo](https://www.ethernetservers.com/aff.php?aff=3435) |

Two clarifications on the numbers. Inbound traffic is unmetered, and only outbound counts against the quota. The 10 Gbps figure is the shared uplink on the host node, not a dedicated port per VPS. Every plan also includes one IPv4 and a /64 IPv6 block, and extra IPv4 addresses cost $1/month each.

## What each tier actually handles

The jump from 1 GB to 2 GB costs $3 and buys 25 GB more disk, 2 TB more transfer and double the RAM. That's the cheapest meaningful upgrade on the list, and it's where a single-site setup stops being fragile.

**1 GB, $3.** One service, and only one. A static site behind nginx, a WordPress install with a cache, a monitoring agent, a bot, a VPN endpoint. Package builds and database indexing are where 1 GB runs out, so create a 1 to 2 GB swap file at first boot. Two cores would help here, which is one reason the free upgrade below is worth claiming.

**2 GB, $6.** A Docker host running two or three light containers, a small Postgres or MariaDB with a modest dataset, a Git server, a low-traffic application with a queue worker. Still one vCPU, so avoid anything that compiles regularly.

**4 GB, $12.** The first tier that clears the 4 GB requirement for the Windows Server evaluation images and the GNOME desktop spins. On Linux it handles a full LEMP stack with Redis, a background worker and room for deploys, or a small Kubernetes node. Two cores and 8 TB of outbound make it the default recommendation for a production site that matters.

**8 GB, $24.** Separating services stops being a luxury here: database and application on the same box with headroom, a staging environment, a Nextcloud instance for a small team, a search index that fits in memory, a game server for a handful of players. Four cores absorb traffic spikes that would queue on two.

**16 GB, $48.** Windows Server with a GUI, CI runners executing parallel jobs, a database whose working set you actually want cached, media transcoding, a dozen or more containers. The 640 GB of SSD is the quieter selling point at this price, since 16 GB plans elsewhere often ship 200 to 320 GB.

## Monthly vs 12, 24 and 36 months: what the discount really is

The 16 GB plan is the cleanest example because all four terms are published. Prices below are from the official store.

| Billing term | Due today | Effective monthly | Discount |
| --- | --- | --- | --- |
| 1 month | $48.00 | $48.00 | none |
| 12 months | $489.60 | $40.80 | 15% |
| 24 months | $921.60 | $38.40 | 20% |
| 36 months | $1,296.00 | $36.00 | 25% |

The same 15/20/25 ladder applies across the range, which is how the 1 GB reaches $2.25/month on a three-year prepay.

Three things matter more than the headline percentage. The discount structure is identical on every plan, so there's no tier where monthly billing is the smarter buy. **The intro price and the renewal price are the same number on every term**, so you are not looking at a $36 first year that renews at $48 in year two. And the gap compounds: at $48/month the 16 GB costs $1,728 across three years, against $1,296 prepaid, a difference of $432.

The commitment is the obvious cost. A third-party price tracker that has followed this plan since mid-October 2026 recorded no price change through 4 December 2026, which is a short history but at least consistent with the renewal terms.

👉 [Lock in the three-year rate on the 16 GB plan](https://www.ethernetservers.com/aff.php?aff=3435)

## The free upgrade currently on offer

A promotion posted on 1 December 2026 lets you pick one free doubling with any KVM VPS: **double the outbound bandwidth, double the SSD, or double the vCPU cores**. It is not applied at checkout. You open a support ticket with your order number and state which one you want.

Which to pick depends on where your plan is thin.

On the 1 GB, doubling vCPU gives you two cores but leaves you at 1 GB of RAM, so the extra core mostly shortens builds and smooths short bursts. Doubling the SSD from 55 GB to 110 GB is the safer choice if you store anything at all. On the 16 GB, doubling vCPU takes you to 12 cores, which is the version that matters for CI or many small containers. Doubling bandwidth doubles the outbound allowance: 3 TB becomes 6 TB on the entry plan, 16 TB becomes 32 TB on the top one. On the 16 GB that is worth $16/month at the $1 per TB add-on rate, more than the discount you get from any billing term.

The post does not state an end date. Assume it is live now, and confirm it in the ticket rather than after the fact.

## Restrictions that only appear in the terms

None of these are unusual for the price bracket. All of them decide whether the host is right for a specific job.

**Outbound overuse slows the port instead of billing you.** Once the monthly outbound allowance is gone, the connection drops to 625 kB/s, roughly 2 GB an hour, until the billing anniversary. Inbound stays unmetered throughout and nothing extra is charged. If you serve large files, run a backup target or host a media library, plan the allowance or buy more: extra outbound is $1/month per TB.

**You can upgrade but never downgrade.** VirtFusion won't shrink a virtual disk because of the filesystem risk. If you're unsure between two tiers, buy the lower one and upgrade from the client area. Buying the 8 GB "just in case" when the 4 GB would do is a one-way door.

**Port 25 is blocked by default.** Anyone sending mail directly from the VPS needs to open a ticket and get approval first. Transactional mail through an external relay is unaffected.

**There are no snapshots.** Backups are daily, whole-VPS, off-site, with 7 restore points kept for 7 days and restored from the VirtFusion panel yourself. That covers a bad deploy from yesterday. It does not cover a snapshot taken five minutes before a distribution upgrade, so dump your database before major changes.

**No private networking between VPS.** Two servers at the same provider can't talk over a private VLAN. Use WireGuard between them, or public IPs with firewall rules.

**No China-optimised routing.** Transit is standard international, so mainland China latency will be ordinary. A CDN in front fixes the common case; anyone who needs CN2 GIA should look elsewhere.

**No published benchmark.** The provider runs mixed hardware across nodes and says outright that a single YABS result would create false expectations, since CPU model and disk performance vary by host server. Any benchmark you find for this host describes one node on one day. Host nodes are specified as at least 48 CPU cores, 256 GB ECC RAM, four 2 TB enterprise SSDs in software RAID, with dual PSU and NIC.

## Refunds, uptime credit and support

The **60-day money-back window** is the longest in this price class and applies to a first order only, one refund per person, and is void if you break the acceptable use policy. There is **no free trial**, so the refund window is the trial. The early termination fee is $0.00. Unpaid services are suspended 2 days after the due date and terminated after 7.

The uptime SLA targets 100%, with credit of 10% for every 0.1% below that: 99.9% earns 10%, and 99.0% or lower earns 100%. Claims have to be filed within 7 days, and scheduled maintenance is excluded.

Support is ticket-only, staffed in-house in the UK, with no phone line and no chatbots. There's no stated 24/7 commitment. The service is unmanaged, but the team will install OpenVPN, WireGuard, Hestia, Virtualmin, Webmin or CyberPanel free on request, and cPanel, DirectAdmin or Webuzo if you supply the licence. OS reinstalls and rDNS changes are self-service in the panel.

👉 [Order a KVM VPS with the 60-day refund window](https://www.ethernetservers.com/aff.php?aff=3435)

## Five locations and the test IPs to ping

| Location | Facility | Test IPv4 | Test IPv6 |
| --- | --- | --- | --- |
| Los Angeles, US | Equinix | 64.31.6.238 | 2a09:e683:5::1 |
| New Jersey, US | Equinix | 64.31.14.238 | 2a09:e683:6::1 |
| Miami, US | Digital Realty | 64.31.17.238 | 2a09:e683:8::1 |
| London, UK | Equinix | 64.31.44.180 | 2a09:e683:9::1 |
| Frankfurt, DE | Equinix | 208.115.231.237 | 2a09:e683:7::1 |

Ping these from wherever your users are before ordering. Changing location later is done by ticket and **the IP address changes**, which means a DNS update and a migration window.

## How the 16 GB plan compares with other 16 GB VPS

Competitor prices below come from third-party catalog snapshots dated September and October 2026, not from the vendors' own pages, so treat them as a rough band rather than a quote.

| Plan | vCPU / RAM / Disk | Monthly transfer | Price |
| --- | --- | --- | --- |
| Ethernet Servers 16 GB | 6 / 16 GB / 640 GB SSD | 16 TB | $48/mo, or $36/mo on 36 months |
| RackNerd Windows VPS 16 GB | 6 / 16 GB / 200 GB NVMe | 10 TB | $89.59/mo |
| DMIT HKG.AS3.T1.LARGE (Hong Kong) | 8 / 16 GB / 320 GB SSD | 64 TB | $99.90/mo |
| BandwagonHost 320G KVM (CN2) | 6 / 16 GB / 320 GB SSD | 5 TB | $799.99/yr |

The pattern is consistent: Ethernet Servers trades routing prestige for disk and price. It gives you double the storage of the BandwagonHost plan for less than a fifth of the annual cost, and it beats the RackNerd and DMIT plans on price by a wide margin at the same RAM. What it does not give you is CN2 transit or a Hong Kong presence, so if your users are in mainland China or you need Asian latency under 50 ms, those other options earn their premium. At the entry end the same logic holds: a 1 GB plan elsewhere with 20 GB of disk and 1 TB of transfer for $36.90/year sits close to Ethernet Servers' $2.25/month three-year rate, but with a third of the disk and a sixth of the transfer.

## FAQ

**Can I downgrade later?** No. Upgrades only, for the VirtFusion filesystem reason above.

**Can I mine crypto or run a Tor exit?** No on both. Relays and bridges are allowed.

**Does Windows need a licence?** The templates are 180-day evaluation builds of Server 2019, 2022 and 2025, on plans with 4 GB of RAM or more. The site does not sell Windows licences, so continuing past the evaluation or running a retail install via custom ISO is your own licence to supply.

**Can I pull a backup off the server?** The documented path is self-service restore from VirtFusion with 7 restore points over 7 days. Off-site download isn't documented, so keep independent copies of anything you can't rebuild.

**Will going over bandwidth cost me money?** No. The port throttles to 625 kB/s until the billing anniversary. Extra TB can be bought at $1/month each.

**Can I pay with Alipay?** Yes, along with PayPal, credit and debit cards (Visa, Mastercard, Amex, Discover, Diners, JCB, UnionPay), Apple Pay, Google Pay, bank transfer and 100+ cryptocurrencies.

## Before you order

Pick by what the box has to run, not by what looks generous:

- One service, minimal RAM pressure: **1 GB at $3**.
- One Docker host or a database-backed site: **2 GB at $6**.
- A production site, or anything needing Windows or a desktop image: **4 GB at $12**.
- Multiple services with headroom to spare: **8 GB at $24**.
- Windows with a GUI, heavy CI, or a database that wants caching: **16 GB at $48**.

Two things to settle at the same time as your order. Open the ticket for the free doubling right after checkout, with your order number, since the upgrade is manual and the promotion has no published end date. And lock the location before you migrate anything, because moving it later means a new IP.

👉 [Check current Ethernet Servers KVM VPS pricing](https://www.ethernetservers.com/aff.php?aff=3435)
