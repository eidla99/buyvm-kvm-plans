# BuyVM KVM: Which slice do you actually need, what does "unmetered" include, and which limits only show up in the wiki? (Full plan and price table)

BuyVM's KVM slices start at **$24 a year for 512 MB** and **$3.50 a month for 1 GB**. The 4 GB slice at **$15 a month** is the first plan on the page that comes with a dedicated CPU core, which makes it the natural stopping point for anything that needs steady cycles rather than a fair share of somebody else's. Below is every plan on the price page, what the add-ons do to your actual monthly bill, and the restrictions documented in the wiki that the sales page never mentions.

> **Quick pick:** most readers → Slice 1024 at $3.50/month. Only need a tiny always-on node for DNS, a monitoring probe or a small proxy → Slice 512 at $24/year. Need a core nobody else schedules against → Slice 4096 at $15/month.
> 👉 [Check current slice availability and pricing](https://my.frantech.ca/aff.php?aff=7343)

## All ten BuyVM KVM plans

Prices below are what the product page lists today. Slice 512 is quoted per year only; there's no monthly figure for it on the page, and the ~$2/month you'll see quoted elsewhere is a third party dividing $24 by twelve.

| Plan | CPU | RAM / SSD | Bandwidth | Price & billing | Order |
| --- | --- | --- | --- | --- | --- |
| Slice 512 | 1 core, fair share, 3.50+ GHz | 512 MB / 10 GB SSD | Unmetered | **$24.00 / year** | [Order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1 core, fair share | 1 GB / 20 GB SSD | Unmetered | **$3.50 / month** | [Order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 1 core, fair share | 2 GB / 40 GB SSD | Unmetered | **$7.00 / month** | [Order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 4096 | 1 core, **dedicated** | 4 GB / 80 GB SSD | Unmetered | **$15.00 / month** | [Order Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| 8 GB | 2 cores, 3.50+ GHz | 8 GB / 160 GB SSD | Unlim. 1000 Mbps | **$30.00 / month** | [Order the 8 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| 12 GB | 3 cores | 12 GB / 240 GB SSD | Unlim. 1000 Mbps | **$45.00 / month** | [Order the 12 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| 16 GB | 4 cores | 16 GB / 320 GB SSD | Unlim. 1000 Mbps | **$60.00 / month** | [Order the 16 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| 20 GB | 5 cores | 20 GB / 400 GB SSD | Unlim. 1000 Mbps | **$75.00 / month** | [Order the 20 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| 24 GB | 6 cores | 24 GB / 480 GB SSD | Unlim. 1000 Mbps | **$90.00 / month** | [Order the 24 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| 28 GB | 7 cores | 28 GB / 560 GB SSD | Unlim. 1000 Mbps | **$105.00 / month** | [Order the 28 GB plan](https://my.frantech.ca/aff.php?aff=7343) |

Every plan includes one IPv4 address and a /48 IPv6 block. The four smaller slices run a fair share of a physical core; the six larger plans are listed by memory size and add cores as you go up. Only Slice 4096 carries the "Dedicated CPU" label.

## What KVM gets you that a container doesn't

KVM is kernel-level virtualization. Each slice boots its own kernel on virtualized hardware, so you can load a custom ISO, run FreeBSD or OpenBSD, or install Docker without negotiating with the host's kernel. OpenVZ-style containers share one kernel across every tenant, which is where the compatibility problems start: kernel modules you can't load, versions you can't change, and a neighbour's runaway process showing up in your latency graph.

BuyVM's own answer to "what can I run" is "anything, you can run all major operating systems, custom ISOs, your choice of BSD distribution, firewalls, VPNs." Docker gets an explicit yes in the FAQ. There are 100+ prebuilt templates including the full TurnKey Linux lineup, OpenVPN-AS, cPanel and file-sharing appliances, plus manual installs from ISO.

Management runs through Stallion, the in-house panel: start/stop/reboot, real-time CPU, RAM, bandwidth and disk graphs, failover and floating IPs, IPv6 and Anycast assignment, reverse DNS, and the snapshot list. It's SolusVM API compatible, so existing automation scripts usually port over. The product page also leans on two claims worth repeating because they're specific: no overselling, and full disk encryption supported out of the box.

## The add-ons that change your monthly number

The base price is rarely the whole bill. Three extras matter.

**Automatic backups** cost 10% of the plan's base price, which works out to **$0.50/month on the 512 MB and 1 GB slices**. They run nightly and keep seven days. On an annual Slice 512 that's roughly $6 a year on top of the $24.

**DDoS-filtered IPs** are **$3.00/month per protected IP**, available in every location, filtering ICMP, SYN, spoofed SYN, UDP and reflection attacks across layers 4 through 7. BuyVM runs the filtering themselves and quotes 500+ Gbps of capacity at 700+ million packets per second. If you're putting anything public-facing online, this is cheaper than most hosts charge for a quarter of it.

**Block Storage Slabs** are **$1.25/month per 256 GB**, and you can detach one from a service and attach it to another in the same facility without a reboot. A Slice 4096 plus 1 TB of block storage comes to **$20/month**, which is the combination worth pricing out if you're storing media or backups rather than serving them from the boot disk.

Snapshots are free: **five per location** on every plan, useful as a rollback point before a major upgrade or as a template for spinning up identical instances.

One inclusion worth flagging: every KVM slice comes with a **free DirectAdmin license**, plus Blesta and Softaculous. The license is restricted to BuyVM IP addresses only, no exceptions, so it's useless if you point the hostname elsewhere. DirectAdmin also wants at least 1 GB of RAM, which rules out the 512 MB slice in practice.

👉 [See the current slice pricing before you size your add-ons](https://my.frantech.ca/aff.php?aff=7343)

## Limits that only appear in the wiki

This is the part that separates a smooth first week from a support ticket. All of it comes from BuyVM's own documentation, not from reviews.

**Disks are IDE by default.** Every KVM VPS is provisioned with IDE-based disks because not all operating systems play well with the VIRTIO bus, Windows in particular. I/O can feel slower than the SSD label suggests. If you're installing Windows, the VIRTIO driver floppy is mounted automatically at boot so you can pull drivers off it.

**512 MB slices have a network problem out of the box.** Default kernel buffer sizes on a 512 MB instance are too small, and throughput suffers. The wiki gives the fix: set `net.core.rmem_max` and `net.core.wmem_max` to 16777216 along with the matching `tcp_rmem` and `tcp_wmem` values in `/etc/sysctl.conf`, then run `sysctl -p`. It persists across reboots. Skip this and you'll conclude the network is slow when it's your buffers.

**Swap and pagefile abuse gets you suspended.** Excessive IO from oversized or overused swap results in suspension, and repeat abuse means termination with no credit and no refund. Size swap sanely.

**You can upgrade, never downgrade.** The FAQ is blunt about why: "Downgrading can lead to data loss if the drive shrink fails."

**Windows has a memory floor.** Server 2012 or newer needs a 1 GB slice minimum. Templates are sysprepped, so you create the administrator account yourself, and you must open the console to finish setup and then manually enable Remote Desktop from Computer Properties. Pick Intel PRO/1000 as the NIC in the panel and upgrade to the PRO/1000MT driver once the OS is installed. Licensing is your responsibility; the product page doesn't state that a Windows license is included.

**DHCP is unreliable.** If networking doesn't come up automatically, configure it by hand: netmask 255.255.255.0, gateway the first three octets of your IP plus .1. DNS resolvers differ per facility (Las Vegas 205.185.112.68 and .69, New York 199.195.255.68 and .69, Luxembourg 107.189.0.68 and .69).

## Locations, stock, and the Miami question

The product page's FAQ lists three facilities: Las Vegas, New York, and Luxembourg, which appears on the page as Roost. The wiki's IPv6 documentation goes further and includes a Miami gateway (2605:6400:40::1, /48 mask), and third-party stock trackers list Miami plans as a separate location. Treat Miami as existing but not advertised on the main price page. If you need it specifically, check the order form or ask before paying.

Stock is the more practical issue. When a price-tracking page was checked on 14 November 2026, the location field for one of the 1 GB configurations read **Sold out**. BuyVM limits overselling to keep performance predictable, which means popular plans in popular facilities disappear for stretches. The restock pattern on third-party trackers shows the same plan flipping between in stock and sold out repeatedly within a single day. If you see availability for the facility you want, order it then.

## Who should skip BuyVM

Three groups, honestly.

Anyone who wants managed hosting. This is unmanaged infrastructure; support runs through tickets in the billing portal, and nobody is going to configure your stack for you. Anyone who needs a phone number and a guaranteed response window for a production system that pays salaries. And anyone who needs a specific facility online this afternoon, because the plan you want may simply be out of stock.

If you need on-demand scaling, hourly billing, or a managed database sitting next to your instance, a mainstream cloud is the better fit and you'll pay for it. BuyVM's own comparison table, using a 4 GB / 1 core configuration, puts its slice at $15/month against $20 for Linode, $37.44 for AWS, $40 for DigitalOcean and $40 for Vultr. Those are the vendor's own figures, and the AWS line excludes bandwidth and disk, so the real gap there is wider than the table shows. Take the direction, not the decimals.

👉 [Compare the slices on BuyVM's order page](https://my.frantech.ca/aff.php?aff=7343)

## FAQ

**Can I install Windows?**
Yes, from a template. Server 2012 or newer requires at least a 1 GB slice, you'll finish setup through the console, and you have to enable Remote Desktop manually afterward. Bring your own license.

**Does Docker work?**
The official FAQ says "Yes, Docker works here!" Custom ISOs and BSD are supported too.

**Is the bandwidth really unmetered?**
The slices are listed as Unmetered with no per-gigabyte charge; the larger plans specify a 1000 Mbps port. There's still an acceptable use policy governing abuse, so "unmetered" means no meter, not no rules.

**Can I downgrade later?**
No. Upgrades only.

**How much do backups cost?**
10% of the base price, or $0.50/month on the 512 MB and 1 GB slices. Nightly, seven-day retention, restored from the Backups & Snapshots tab yourself.

**How much IPv6 do I get?**
A /48 block per instance, with gateways published per facility in the wiki.

## Picking one

If you're running a DNS secondary, an uptime probe, a small WireGuard endpoint or a jump box, take the **Slice 512 at $24/year** and add nothing. Set the sysctl buffers the day you provision it.

For a personal site, a small app server, a mail relay or a Docker host with a handful of containers, **Slice 1024 at $3.50/month** is the sensible default, and backups bring it to $4.00.

Once CPU contention starts showing up in your graphs, or you're running a game server, a build agent or anything with a database that cares about scheduling, move to **Slice 4096 at $15/month**. That's the first tier where the core is yours. From there the 8 GB and 12 GB plans make sense for multi-tenant workloads and heavier virtualization, and the sizing is linear enough that you can pick by memory without much deliberation.

Two things to confirm before you pay: whether the facility you want is actually in stock on the order form, and whether the plan bills monthly or annually. Slice 512 is annual only, everything else on the page is monthly, and there's no separate renewal rate listed for any of them.

👉 [Start with the slice that matches your workload](https://my.frantech.ca/aff.php?aff=7343)
