# BuyVM Windows Server: Which Plan Runs It, What $5 Really Covers, and Why Every Listed Template Is Past End of Life (Full Plan Table)

BuyVM runs Windows Server on its KVM slices and does not charge a licence fee for the template. The cheapest plan that qualifies is **Ryzen KVM 1GB at $5.00/month**, with 1 GB RAM, 20 GB NVMe and unmetered traffic on a 1 Gbps port; the $3.00 512 MB slice can't use the Windows templates because BuyVM's minimum is 1 GB of RAM.

Two details the public pages handle badly will shape your order more than the price does. Every Windows version BuyVM lists (2008, 2012, 2016) is past end of life, and $5.00 is a base price that excludes DDoS protection and backups.

## Quick pick: Ryzen KVM 1GB, $5.00/month

> **Most readers:** Ryzen KVM 1GB at $5.00/month. Enough for one light Windows instance: a small internal app, a jump box, a monitoring agent, a licensing server.
> **Need a dedicated CPU core?** Ryzen KVM 4GB at $20.00/month is the first tier that gets one.
> **Running Linux instead?** The $3.00 512 MB slice is the value pick.

👉 [See the current Ryzen KVM plans and live prices](https://my.frantech.ca/aff.php?aff=7343)

One constraint belongs up front: Windows and the BSD family are available only on KVM services at BuyVM, per the company's own operating system pages. The current lineup is KVM throughout, so this only matters when you're reading old forum threads about OpenVZ slices that couldn't install either.

## All seven Ryzen KVM plans

| Plan | CPU | RAM | Storage | Price/month | Order |
| --- | --- | --- | --- | --- | --- |
| Ryzen KVM 512MB | 1 vCPU, shared | 512 MB | 10 GB NVMe | $3.00 | [Order the 512 MB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Ryzen KVM 1GB | 1 vCPU, shared | 1 GB | 20 GB NVMe | $5.00 | [Order the 1 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Ryzen KVM 2GB | 1 vCPU, shared | 2 GB | 40 GB NVMe | $10.00 | [Order the 2 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Ryzen KVM 4GB | 1 dedicated core | 4 GB | 80 GB NVMe | $20.00 | [Order the 4 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Ryzen KVM 8GB | 2 dedicated cores | 8 GB | 160 GB NVMe | $38.00 | [Order the 8 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Ryzen KVM 16GB | 4 dedicated cores | 16 GB | 320 GB NVMe | $75.00 | [Order the 16 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Ryzen KVM 32GB | 8 dedicated cores | 32 GB | 640 GB NVMe | $145.00 | [Order the 32 GB slice](https://my.frantech.ca/aff.php?aff=7343) |

Every plan includes 1 Gbps unmetered traffic, one IPv4 address and a /48 IPv6 block, and bills monthly. The 512 MB to 2 GB tiers sit on fair-share cores; the 4 GB tier and above get dedicated cores, which is the single biggest factor in how a Windows guest feels under load.

These figures match an official price adjustment BuyVM circulated in October 2026, which also lists larger KVM slices (12 GB at $56, 20 GB at $95, 24 GB at $115, 28 GB at $130) that weren't in stock when the lineup was last audited. Check the cart for what's actually orderable.

That notice breaks out "revised price for existing services" separately from "new services": a 1 GB slice renewing at $4.50 for old customers now starts at $5.00 for new ones. There is no first-year teaser rate that jumps at renewal. You pay the listed number from the first invoice.

## Which plan actually runs Windows?

1 GB of RAM is the hard floor. Below that, BuyVM won't provision a Windows template, so the $3.00 plan is a Linux-only option in practice.

The more practical question is disk. The $5 plan ships 20 GB of NVMe, and Windows Server plus a year of cumulative updates plus your own software eats through that quickly. VMHeaven, a host that sells Windows VPS specifically, recommends 40 GB or more for exactly this reason and marks its 20 GB plan as unsuitable for Windows despite it being technically orderable. Treat 20 GB as a floor for a throwaway test box, not for anything you'll maintain.

If you want more breathing room without paying for a dedicated core, Ryzen KVM 2GB at $10.00 doubles storage to 40 GB and RAM to 2 GB. If Windows is going to do real work (SQL Server Express, a build agent, anything with a GUI session open all day), the shared core on the cheap tiers becomes the bottleneck before RAM does, and the jump to Ryzen KVM 4GB at $20.00 buys a dedicated core and 80 GB.

One Windows-side limit applies on every host, BuyVM included: Windows Server licenses two concurrent RDP sessions for administration. More simultaneous users need the Remote Desktop Session Host role and RDS CALs from Microsoft.

## The version problem: every template on the site is EOL

This is the part that should decide whether you order at all.

BuyVM's Windows family page currently lists three templates:

| Template | Edition | Architecture | End of life |
| --- | --- | --- | --- |
| Windows Server 2016 | Server | 64-bit | Listed as "Unknown" |
| Windows Server 2012 | Server | 64-bit | 2023-10-01 |
| Windows Server 2008 | Server | 64-bit | 2020-01-14 |

There is no 2019, 2022 or 2025 template documented anywhere on that page. An independent audit published in late October 2026 reached the same conclusion, noting that the site still shows Server 2008 R2 and 2012 R2 and that the copy looks outdated, while confirming that sysprepped Windows templates are included at no licence charge on KVM slices of 1 GB or more.

The operating system overview page reinforces the impression. It still carries the line "We're almost free of Windows 2003!", which tells you the Windows section hasn't been rewritten in a long time. That's evidence the page is stale. It is not evidence that newer templates exist.

What that means in practice:

- **Don't assume you'll get Server 2022.** Nothing in BuyVM's public documentation says so, and no source confirms a 2019 or 2022 build is deployable.
- **Open a pre-sales ticket before you pay.** Ask which Windows builds are provisioned right now and what licence state the template arrives in. A specific question gets a specific answer; "do you support Windows" gets a link to the outdated page.
- **Treat an EOL template as a security decision.** Server 2012 and 2008 receive no security updates. Put one on a public IPv4 with RDP exposed and you're running an unsupported OS on the open internet. Firewall it to your own address at minimum.
- **Plan to patch or upgrade yourself.** If your requirement is a supported, current Windows Server, that requirement isn't met by anything BuyVM documents today, and you should confirm otherwise with support before committing.

## What $5 doesn't include

The base price is real, but it isn't the whole bill. Three add-ons change the monthly number:

| Monthly configuration (1 GB slice) | Cost |
| --- | --- |
| Base plan | $5.00 |
| + DDoS protection ($3/month per IPv4) | $8.00 |
| + nightly backups (10% of plan price) | ≈$8.50 |
| Alternative: 4 GB slice with a dedicated core | $20.00 |

DDoS protection is a paid extra at $3.00/month per IPv4, not something bundled into every plan. Nightly backups cost 10% of the plan price, so about $0.50 on the 1 GB tier. Block storage runs $1.25/month per 256 GB, and each location includes 5 free snapshots.

For a $5 box, $8.50 all-in is still cheap. Just don't budget $5 and get surprised at checkout.

👉 [Price the 1 GB slice and add protection or backups in the cart](https://my.frantech.ca/aff.php?aff=7343)

## Stock, billing and refunds before you commit

Small slices go out of stock often. That's the most common practical complaint about the Ryzen line, and it applies hardest to the 512 MB and 1 GB tiers, which are the two people buying for Windows care about. If the plan you want shows unavailable, the honest options are waiting or stepping up a tier.

Billing is monthly only. There's no hourly billing, so a test box you keep for three days costs the same as one you keep for thirty.

According to the terms summary in the same audit, refunds run to 3 days and apply to card and PayPal payments. BuyVM publishes no uptime SLA, which matters if you need a contractual guarantee rather than a good track record.

Support is ticket-based: 24-hour coverage on weekdays, weekend tickets typically answered within about two hours, plus a community Discord. Payment methods include card, PayPal, cryptocurrency and Alipay. Port 25 is opt-in with a zero-tolerance spam policy, and Tor relays or exits and BGP sessions are allowed if you open a ticket first.

One piece of context worth knowing: community threads on LowEndTalk and LowEndSpirit reported in 2025 that BuyVM was joining Cloudzy. Ownership changes are a reason to re-read the terms at renewal, not a reason to panic.

👉 [Start a 1 GB order and check the 3-day refund terms](https://my.frantech.ca/aff.php?aff=7343)

## How BuyVM compares with other Windows VPS options

| Provider | Windows versions listed | Licence model | Entry price | Locations |
| --- | --- | --- | --- | --- |
| BuyVM | 2008, 2012, 2016 (all EOL) | Template included, no licence charge | $5.00/month (1 GB RAM, 20 GB) | Bern, Las Vegas, Miami, New York |
| VMHeaven | 2022, 2019 | Microsoft evaluation licence, bring your own key | €4.99/month (2 vCPU, 4 GB, 20 GB) | Amsterdam, Frankfurt |
| EDIS Global | 2025, 2022, 2019 | Evaluation images | €14.69/month Europe (2 vCPU, 4 GB, 45 GB, 4 TB) | Around 50 locations globally |

The licence model is where BuyVM separates itself. VMHeaven states plainly that its price covers the server only, that Windows runs on a time-limited evaluation licence, and that an expired evaluation makes Windows shut itself down at intervals until activated with your own key. EDIS Global ships evaluation images too. BuyVM's templates carry no licence charge according to the audit that checked them, though you should confirm the exact licence state with support, since BuyVM's own pages don't spell it out.

Version currency runs the other way. Both competitors name 2019 and 2022 explicitly, and EDIS adds 2025. BuyVM names only EOL builds. If a supported Windows version is a compliance requirement rather than a nice-to-have, that gap decides the purchase on its own.

Entry prices aren't directly comparable across currencies, and the specs differ anyway: $5.00 buys 1 GB of RAM at BuyVM, while €4.99 buys 4 GB at VMHeaven on an unlicensed evaluation copy with half the disk. Compare the total after licence and add-ons, not the headline number.

## Who shouldn't buy this

- **Anyone who needs Windows Server 2022 or 2025 in a supported, compliant state.** Nothing BuyVM documents delivers that today.
- **Anyone who needs an SLA.** None is published.
- **Anyone who wants hourly billing** for short-lived test machines.
- **Anyone who needs a dedicated core but won't spend $20.** The shared tiers are fine for light work and frustrating for sustained CPU load.

## FAQ

**Does Windows cost extra at BuyVM?**
No. BuyVM's operating system page states that all operating systems, Windows included, are free and installable from the Stallion control panel in a browser. The independent audit confirms the templates carry no licence charge on KVM slices of 1 GB or more.

**Can I run Windows on the $3 plan?**
No. 1 GB of RAM is the minimum for a Windows template. The 512 MB slice is a Linux-only option.

**Can I install Windows 10 or 11?**
BuyVM's operating system pages list Windows Server editions only. Desktop Windows isn't documented, so ask support rather than assuming. The same applies to any specific build you need.

**Can I switch to Linux later?**
Yes. Operating systems are reinstalled from the control panel, and every OS in the catalogue is free. A reinstall wipes the disk, so take a snapshot first.

**Where are the servers?**
Four locations are confirmed: Bern (Switzerland), Las Vegas, Miami and New York. Availability varies by plan and location, so check what the cart offers for your chosen slice.

## Pick by scenario, then confirm two things

- **One light Windows instance, lowest cost:** Ryzen KVM 1GB at $5.00/month. Budget $8.50 if you want DDoS protection and backups.
- **Windows doing real work:** Ryzen KVM 4GB at $20.00/month for the dedicated core and 80 GB of disk.
- **Linux only:** the $3.00 512 MB slice is enough for a small site or a tunnel endpoint.

Before you pay, do two things: open a ticket asking which Windows build is currently provisioned and what licence state it arrives in, and confirm the slice you want is in stock at the location you want. Both answers can change your order, and neither is visible on the marketing pages.

👉 [Compare the Ryzen KVM lineup and place your order](https://my.frantech.ca/aff.php?aff=7343)
