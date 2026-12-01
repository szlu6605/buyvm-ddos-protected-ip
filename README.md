# BuyVM DDoS Protected IP: What Does $3/Month Per IP Actually Buy, Can It Shield a Server at Another Provider, and How Do You Set It Up?

BuyVM sells DDoS-protected IPv4 addresses for **$3.00 per month per IP**, in every location it operates. The filtering behind those addresses is rated at **3.5 Tbps and 700+ million packets per second**, and that figure describes a pool shared by every protected customer in the same location, not capacity set aside for one account. There is also a prerequisite that decides whether the rest of this article applies to you: you need an active BuyVM VPS to bind the address to. The protected IP is an addon, not a standalone product.

What follows covers the money (including the $50/month option for protecting your own IP block), which floods are filtered automatically and which need a support ticket, the five steps that make a protected IP your server's primary address, and the setup people use when the machine they actually want to protect sits at a different hosting provider.

> **Most readers need one thing:** a single protected IP at $3.00/month, ordered at checkout or from the product upgrade page in the "Path.net DDoS Protection" field. If your VPS is already running and its IP just got nullrouted, order the addon from the upgrade page; bind time runs from five minutes to a few hours depending on the time of day.
> 👉 [Add a DDoS protected IP to an existing BuyVM VPS](https://my.frantech.ca/aff.php?aff=7343)

## Which VPS do you attach it to?

The protected IP needs a host, so your real entry cost is the cheapest VPS you're willing to run plus $3. BuyVM's plan pages list two families: fixed KVM and OpenVZ slices named by RAM, and a separate Slice line that advertises unmetered bandwidth without publishing a number. The fixed plans publish transfer allowances from 500 GB up to 5 TB. There is also a storage VPS line and block storage, which matter if you're storing backups rather than filtering traffic.

Prices below are the plan-page rates as published in late September 2026. BuyVM restocks stock daily and some product pages show an out-of-stock notice, and the store can quote a different figure than the plan page for the same plan, so treat the cart total as the number that counts.

| Plan | vCPU | RAM | Disk | Price | Order |
| --- | --- | --- | --- | --- | --- |
| OpenVZ 128 | 1 | 128 MB | 15 GB | $1.25/mo or $15/yr | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 512 | 1 | 512 MB | 10 GB SSD | $2.00/mo or $24/yr | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 128 | 1 | 128 MB | 15 GB | $2.08/mo or $25/yr | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 256 | 2 | 256 MB | 30 GB SSD | $3.50/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1 | 1 GB | 20 GB SSD | $3.50/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 256 | 2 | 256 MB | 30 GB | $5.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 512 | 2 | 512 MB | 50 GB SSD | $5.95/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 1 | 2 GB | 40 GB SSD | $7.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 512 | 2 | 512 MB | 50 GB | $10.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| OpenVZ 1024 | 4 | 1 GB | 100 GB SSD | $12.95/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |
| KVM 1024 | 4 | 1 GB | 100 GB | $20.00/mo | [ Order](https://my.frantech.ca/aff.php?aff=7343) |

BuyVM's own documentation for the GRE tunnel setup uses a KVM VPS, and KVM is the line the company describes as fully virtualised with its own kernel. If you're building a relay rather than hosting a site, the tunnel mostly moves packets, so CPU and port matter more than disk size.

## What the $3.00 per month actually buys

Every DDoS-protected IP is filtered by **Path Network** (path.net), and BuyVM states the filtering capacity as 3.5 Tbit/s and over 700 million packets per second. The company is explicit that this is "not dedicated to you but is a pooled resource all protected customers share in each location." Read that as the total the location's filter can absorb, not a per-customer ceiling.

The packet-per-second number is the one that decides whether small attacks hurt you. A 200 Gbps flood made of tiny packets is a much harder problem than the same volume in large ones, which is why BuyVM's published case study leans on both figures.

The uptime commitment is **99.9%**, and it comes with a carve-out worth reading before you buy: the SLA **does not cover downtime caused by application layer floods**. Filtering at the network layer and keeping an HTTP service responsive under a layer 7 flood are different jobs, and the second one is partly a ticket-driven process (more on that below).

If you already own a block of IPs, BuyVM will protect it rather than making you renumber: **$50/month per /24**, and blocks smaller than a /24 aren't accepted. For anyone running a small hosting operation or a couple of racks elsewhere, that's the more interesting price on the page.

👉 [Price a protected IP alongside a KVM VPS](https://my.frantech.ca/aff.php?aff=7343)

## Which floods are filtered, and which need a ticket

The network-layer filtering is automatic once the IP is bound. BuyVM's wiki lists coverage of TCP SYN+ACK, FIN, RESET, ACK, ACK+PSH and TCP fragments; ICMP and UDP floods including UDP fragmentation; reflection and amplification traffic over DNS, NTP, Chargen, SSDP/UPnP and SNMP; spoofed and non-spoofed sources; mixed SYN+UDP and ICMP+UDP floods; Ping of Death, Smurf and Teardrop; and tool-driven traffic from HOIC, LOIC, Slowloris/Pyloris, Sockstress and similar.

There's also a longer list covering SSL abuse (SYN floods against SSL, malformed SSL, renegotiation and exhaustion attacks), DNS cache poisoning attempts, SIP request floods, brute force and connection floods, and traffic aimed at known Apache, Windows and OpenBSD vulnerabilities.

Here's the part that marketing pages blur. The KVM product page says the filtered IPv4 addresses protect against "Layer 4 - 7 DDoS attacks," while the wiki is more careful: **some protection, specifically parts of the HTTP layer 7 filtering, requires a support ticket to enable**. BuyVM also says it can place custom rules if you can show a flood getting through. So the honest version is: L4 filtering is on by default, and application-layer filtering is partly self-service, partly a request.

## How to order it and make it the main IP

Ordering happens in one of two places: during checkout, or later from the product upgrade page. Either way you enter a quantity in the **Path.net DDoS Protection** field (some pages label it just "DDOS protection"). The price is $3.00 per IP per month with no separate setup fee mentioned anywhere in the documentation.

Once provisioned, the address shows up in the Stallion control panel under the server's **Networking** tab, with the type displayed in red as **DDoS Protected**. That label is your confirmation the addon actually attached.

To make it the address your server uses by default:

1. Open Stallion, select the server, click **Networking**.
2. Activate the DDoS Protected IP and turn off the unprotected one if you don't need both.
3. Open the **Main IP Address** dropdown, select the protected IP, and click **Save Changes**. This makes the address get handed out over DHCP.
4. Reboot the VPS, or restart its networking.
5. Run `curl ipinfo.io` and check that the protected IP appears. On Windows Server 2016 the same command works in Command Prompt; on Windows 2012 you may need to open ipinfo.io in a browser instead.

If you order the IP outside of the initial checkout, expect anywhere from five minutes to a few hours for it to bind, depending on the time of day. Ordering at checkout binds it automatically.

👉 [Start an order and add the protected IP at checkout](https://my.frantech.ca/aff.php?aff=7343)

## Can a BuyVM protected IP shield a server at another provider?

Yes. BuyVM's wiki says the protected addresses are available "on your slice for you to use locally, or to tunnel to another machine," and that's the setup a lot of people are actually searching for: cheap filtering in front of a box they don't want to move.

The pattern is a GRE tunnel. BuyVM's VPS holds the protected IP and forwards clean traffic down the tunnel to your server at another provider, which replies back through the same path. BuyVM publishes a GRE tunnel document in its wiki.

One detail from a 2024 ServerFault thread is worth knowing before you buy two IPs. A user running a BuyVM KVM VPS with two protected IPs tried building a separate GRE tunnel per address. Both stopped working. The fix was to keep a **single** `gre1` tunnel and add two NAT rules on the BuyVM VPS so the second protected IP also lands on the same backend:


iptables -t nat -A POSTROUTING -s $GRE_TUNNEL_GATEWAY_IP/30 ! -o gre+ -j SNAT --to-source [second protected IP]
iptables -t nat -A PREROUTING -d [second protected IP] -j DNAT --to-destination $GRE_TUNNEL_BACKEND_IP


That's a user's working configuration, not official documentation, and it's from 2024. Test it with non-critical traffic before you move a production site behind it.

The cost argument here is straightforward: one $3 IP plus the cheapest VPS you can run a tunnel on is a small monthly bill to stop nullroutes on a machine hosted somewhere that charges far more for filtering, or doesn't offer it at all.

## Firewall rules and application filters you control yourself

Stallion includes a per-IP filtering interface that most people never open. Path: your VPS → **Networking** tab → the gear icon next to the IP → **Configure DDOS Protection**. Inside are two tabs.

**Firewall Rules** let you allow or block incoming traffic by source address, protocol, and source or destination port, with an optional description per rule. Two behaviours matter: the rules apply **per IP** and only work on a path.net-protected address, and **more specific rules take precedence over broader ones**. BuyVM's recommended starting point is to deny everything and then allow only the traffic you need, which is the right order of operations if you're being targeted.

**Application Filters** are prebuilt profiles for protocols that are painful to filter generically. The current list:

- TeamSpeak 3
- OpenVPN (UDP)
- Half-Life 2 / Source servers
- FiveM servers (marked BETA)
- RAKNET, which covers Rust, Minecraft Bedrock and Geyser
- TCP SYNPROXY, for any TCP application

Some of these, Minecraft and HTTP layer 7 among them, need a ticket to switch on. If your game server is the thing getting hit, ask before you assume the filter is live.

## How the cost compares

BuyVM publishes its own comparison table. It's vendor material, not an independent benchmark, so treat the framing accordingly, but the order-of-magnitude differences are the useful part:

| Option | Cost | What the vendor says happens |
| --- | --- | --- |
| BuyVM protected IP | $3.00/month | Always-on filtering, service stays up during attacks |
| No protection | $0 | Attacked IPs typically get nullrouted; offline for hours, days or months |
| Third-party protection | $1,000+/month | Days to deploy, DNS changes to propagate, added latency |
| Own mitigation hardware | $10,000+/month | Data centre upgrades, trained staff, ongoing licensing |

The case study attached to that table: a BuyVM customer running a popular Minecraft community absorbed an attack of close to **200 Gbps and 57.6 million packets per second**, and the community stayed online through it without lag and without any nullroutes. Also vendor-reported, but it's a specific number rather than a slogan, and it lines up with the pooled capacity figure.

## Which setup fits you, and what to check before paying

Pick by situation:

- **Your BuyVM VPS got nullrouted.** One $3.00 protected IP, set as the Main IP. That's the whole job.
- **The server you care about lives at another provider.** BuyVM VPS + one protected IP + a GRE tunnel, following the single-tunnel approach above rather than one tunnel per IP.
- **You own a /24 or larger.** $50/month per /24, no renumbering.
- **You need HTTP layer 7 or Minecraft-specific filtering.** Open a ticket first and confirm what can be enabled, because not all of it is self-serve.

Before you pay, confirm four things: that you have an active VPS for the IP to bind to, how many protected IPs you actually need (one covers a single service, and extra addresses only help if you're splitting traffic or tunneling), whether you want the address as your primary or just as a tunnel endpoint, and that the cart total matches what you expected, since the store and the plan page don't always agree.

👉 [Order a DDoS protected IP from BuyVM](https://my.frantech.ca/aff.php?aff=7343)
