# cloudserver.net black friday: is the $9.00/yr 1GB plan still live, how does $11.99 compare, and what does renewal cost? (Full plan table and renewal notes)

Black Friday landed on November 27, and by Cyber Monday the $11.99/year 1GB plan was still listed, with a public warning that it flips to Out Of Stock once the stock runs out and no end date anywhere on the page. A cheaper tier ran next to it: the same 1GB box for $9.00/year. Neither CloudServer nor the posts that announced either deal says what they renew at, so the honest answer on renewal is that the price for year two is unpublished.

Whether anything is left on December 4 is a stock question, not a calendar question. The annual plans live in a Black Friday category in the billing portal, so the only reliable check is the cart itself: 👉 [see which CloudServer plans are still in stock](https://cloudserver.net/billing/aff.php?aff=344).

> **Quick pick**
> - One site, a VPN endpoint, or a dev box: **1GB at $11.99/year** (or $9.00/year if the flash tier is still live)
> - A small app with a database on the same box: **2GB at $25.99/year**
> - Several sites or a control panel: **4GB at $44.99/year**
> - You want month-to-month with no annual commitment: **Linux KVM 1GB at $4.00/mo**
>
> 👉 [Open the CloudServer store and confirm current availability](https://cloudserver.net/billing/aff.php?aff=344)

## Every CloudServer plan currently on the price list

CloudServer runs two price lists in parallel. The Linux VPS page carries the regular monthly KVM plans, billed month to month with no long-term contract. The Black Friday category carries annual versions of the same memory sizes at a lower effective monthly rate, with less disk on the 4GB tier. Both lists are below, along with the Windows line, which is priced separately.

| Plan | RAM / vCPU / SSD | Bandwidth | Price and term | Order |
| --- | --- | --- | --- | --- |
| BF Flash 1GB | 1GB / 1 / 20GB | 5TB | $9.00/yr | [Order](https://cloudserver.net/billing/aff.php?aff=344) |
| BF 1GB | 1GB / 1 / 20GB | 5TB | $11.99/yr | [Order](https://cloudserver.net/billing/aff.php?aff=344) |
| BF 2GB | 2GB / 2 / 30GB | 10TB | $25.99/yr | [Order](https://cloudserver.net/billing/aff.php?aff=344) |
| BF 4GB | 4GB / 2 / 50GB | 15TB | $44.99/yr | [Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Linux KVM 1GB | 1GB / 1 / 25GB | 5TB | $4.00/mo | [Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Linux KVM 2GB | 2GB / 1 / 50GB | 5TB | $8.00/mo | [Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Linux KVM 3GB | 3GB / 1 / 60GB | 5TB | $12.00/mo | [Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Linux KVM 4GB | 4GB / 2 / 75GB | 5TB | $15.00/mo | [Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Linux KVM 8GB | 8GB / 4 / 150GB | 10TB | $30.00/mo | [Order](https://cloudserver.net/billing/aff.php?aff=344) |
| 4GB Holiday Deal | 4GB / 2 / 75GB | 5TB | $7.50/mo listed (checkout has charged $15.00) | [Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Windows KVM VPS 4GB | 4GB / 2 / 75GB | 5TB | $16.00/mo | [Order](https://cloudserver.net/billing/aff.php?aff=344) |

Every plan above includes one IPv4 address, SSD RAID-10 storage, and a 1Gbps port on the monthly Linux line. Monthly prices were checked on the official price page on December 3; the annual tiers come from the Black Friday listings published November 28 and still posted on November 30.

## $9.00 or $11.99 for the same 1GB box?

The specifications are identical: 1GB RAM, one vCPU, 20GB SSD, 5TB of monthly bandwidth, one IPv4. The flash tier dropped the price by $2.99 a year and nothing else. CloudServer called it a flash sale "available for a limited time only" and never wrote an end date, so if both show up in the cart, take the $9.00 one and put the difference toward year two.

Worth noticing: the annual 1GB comes with 20GB of disk, while the monthly Linux KVM 1GB comes with 25GB. You are trading 5GB of storage for roughly $36 a year. For a static site, a WireGuard endpoint, or a Docker playground, 20GB is plenty. If you plan to keep package caches, logs, or a database on the same disk, price the monthly 1GB instead and keep the 25GB.

👉 [Compare the $9.00 flash tier against the $11.99 annual plan in the cart](https://cloudserver.net/billing/aff.php?aff=344)

## What the annual plans actually save, and what year two might cost

Run the numbers against the monthly list and the annual deals look like this:

- **1GB:** $11.99/yr is about $1.00/mo. The monthly plan is $4.00/mo, or $48.00 a year. Saving: $36.01.
- **2GB:** $25.99/yr is about $2.17/mo. Monthly is $8.00/mo, or $96.00 a year. Saving: $70.01.
- **4GB:** $44.99/yr is about $3.75/mo. Monthly is $15.00/mo, or $180.00 a year. Saving: $135.01.

Those are first-year numbers, and this is the part the deal posts skip. No CloudServer page states that the annual price recurs. Budget as if year two bills at the regular monthly rate: the 1GB becomes $48, the 2GB $96, the 4GB $180. Even on that assumption the annual deal is cheaper in year one by a wide margin, but the "dollar a month" framing only holds for the first invoice. Renewal pricing is confirmed at checkout, not on the promo page, so read the invoice line before you pay.

## The $7.50 "4GB Holiday Deal" that checked out at $15

The Linux VPS page has a featured tile advertising a 4GB plan at **$7.50/mo** against a regular card price of $15.00. When that same 4GB plan was ordered on October 18, the store charged $15.00, and the Order Now link opened a store listing that contained no Holiday Deal plan at all, only the 4GB at $15.00/mo. No end date was published for the promotion.

The practical takeaway is not that the deal is fake. It is that the advertised tile and the billing system have disagreed before. On a 4GB annual plan at $44.99, the gap between what a page promises and what a cart charges is the difference between a good deal and a bad one. Confirm the line item and the billing period in the cart before entering payment details.

👉 [Check the 4GB line item and its billing period before paying](https://cloudserver.net/billing/aff.php?aff=344)

## Test the network before you pay

CloudServer runs two US locations, Los Angeles and New York, and publishes test addresses for both. Ping them from wherever your users or your SSH session sit, because a $12 VPS in the wrong coast is a $12 mistake.

- **Los Angeles:** test IPv4 `23.94.112.150`, looking glass at `lg-lax.cloudserver.net`
- **New York:** test IPv4 `192.210.233.227`, looking glass at `lg-ny.cloudserver.net`

The host nodes are 2× Intel Xeon E5 series with 256GB RAM, four 3.84TB SSD or NVMe drives in software RAID10, and a 10Gbps uplink. On the software side you get full root access, instant provisioning, one-click Linux distributions, and custom ISO support if you need a specific installer or a recovery environment. Use the looking glass to check the route your traffic actually takes; the test IP tells you about latency, the looking glass tells you about the path.

## Windows, refunds, and the parts the promo posts leave out

Windows VPS is a separate product line and the 4GB Windows KVM plan is listed at **$16.00/mo** with 2 vCPU, 75GB SSD RAID-10, 5TB of bandwidth, one IPv4, Remote Desktop and administrator access, self-managed. The Windows licence is not itemized as a separate line on the listings we could see, so ask support what is bundled before you assume the $16 covers everything.

Three things appear in CloudServer's own terms rather than on the deal pages:

1. **Refunds are discretionary.** Payments for activated services, renewals, setup fees, licences, and IP addresses are non-refundable unless a specific refund policy is published or agreed in writing. CloudServer may issue credits or refunds, but doing so creates no obligation to repeat it.
2. **Backups are your job.** The terms put responsibility for independent backups on the customer and treat no backup as guaranteed unless a separate written agreement says otherwise.
3. **Liability is capped.** Aggregate liability is limited to what you paid for the affected service in the month before the claim. That is standard for budget hosting, and it tells you not to run the only copy of anything important on a $12 box.

There is no published free trial. Cancellation happens in the billing portal before the renewal date; miss it and the invoice stands.

👉 [Read the plan list and terms before you commit](https://cloudserver.net/billing/aff.php?aff=344)

## Who should skip CloudServer

- **You need a money-back window.** With refunds at the provider's discretion, a first purchase here is a bet on the plan, not a trial. If you want a guaranteed refund period, buy elsewhere.
- **You need a written renewal price.** Nobody has published one. If your budget requires a fixed multi-year rate, this is not the vendor for that.
- **You need European or Asian locations.** Both data centers are in the US. Traffic from Singapore or Frankfurt will cross an ocean on every request.
- **You want managed support.** These are self-managed servers. The help desk covers platform, billing, provisioning, and infrastructure, not your application stack.
- **You need DDoS protection or a compliance paper trail.** Neither is advertised on the plan pages. Ask before ordering if that matters.

## FAQ

**Is the Black Friday price still available?**
Unconfirmed for December 4. The $11.99 tier was still posted on November 30 with an explicit out-of-stock warning and no end date, and the $9.00 flash tier was described as limited. Stock, not the calendar, decides now.

**Is the $9.00 plan worse than the $11.99 one?**
No. Same 1GB RAM, one vCPU, 20GB SSD, 5TB bandwidth, one IPv4. Only the price and the stock pool differ.

**Will the price go up at renewal?**
CloudServer has not published renewal pricing for any of the annual tiers. Assume the regular monthly rate and you will not be surprised: $48/year for 1GB, $96 for 2GB, $180 for 4GB.

**Can I install Windows?**
Yes, on the Windows KVM line. The 4GB Windows plan is $16.00/mo, self-managed with RDP and admin access. The Linux plans are KVM with custom ISO support, so a self-supplied licence is technically possible, but confirm with support before relying on it.

**Do I get a refund if I cancel?**
The terms say activated services, renewals, setup fees, licences, and IPs are non-refundable unless a specific policy says otherwise. Cancel in the portal before the renewal date.

## The final call

Match the plan to the job and ignore the marketing frame:

- **One site, one VPN, or a box to break things on:** 1GB annual. Take $9.00 if it is in stock, $11.99 if it is not. Twenty gigabytes of disk is the only real constraint.
- **An app plus its database on one machine:** 2GB annual at $25.99. The second vCPU and 30GB of disk matter more than the RAM here.
- **Multiple sites, a panel, or a handful of containers:** 4GB annual at $44.99, and check that 50GB of disk covers your sites before ordering, since the monthly 4GB gives you 75GB.
- **Anything you might cancel in three months:** the monthly 1GB at $4.00. Paying $48 a year to avoid a $12 commitment is not a saving if you leave in month two.

Before you pay, confirm two things in the cart: the actual amount charged, since a featured tile has disagreed with the billing system before, and the billing period, so a monthly plan does not quietly become annual or the reverse.

👉 [Pick your plan on the CloudServer store](https://cloudserver.net/billing/aff.php?aff=344)
