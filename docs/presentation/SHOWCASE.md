<p align="center"><img src="images/banner-en.png" alt="HiTechCloud DNS Hosting for HostBill"></p>

# HiTechCloud DNS Hosting for HostBill: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

DNS Hosting from HiTechCloud, sold and managed inside HostBill.

Download: [PowerPoint](hitechcloud-hostbill-dns-en.pptx) · [PDF](hitechcloud-hostbill-dns-en.pdf)

## Managed DNS as a product you can invoice

| Before | With this project |
| --- | --- |
| DNS plans are activated by hand after each payment | Create places the order and pays it from your credit |
| A failed payment can turn into a second order | Running Create again only pays the open invoice |
| Customers ask support to add each record | Zones and records are edited on the service page |

## What the HostBill module does

<img src="images/features-en.png" alt="Automatic ordering; DNS zones; DNS records; Renewal; Clear suspension; Protected actions">

## From paid invoice to a working DNS service

<img src="images/flow-en.png" alt="Account activated → Order sent → Credit payment → DNS ready">

## Files and required plugin

| Part | What it does |
| --- | --- |
| class.hitechcloud_dns.php | Hosting module: lifecycle functions and product options |
| lib/DnsGroup.php | Actions and product keywords of this group |
| user/ + templates/clientarea/ | Controller and template of the HiTechCloud widget on the service page |
| hitechcloud-hostbill-core | Required plugin: credentials, HTTP client, product import, cron sync, API log |

## Install on HostBill

1. Install and configure hitechcloud-hostbill-core
2. Unzip into the HostBill root and activate hitechcloud_dns
3. Add an App connection and run Test connection
4. Import the products of this group from the core plugin

```bash
unzip hitechcloud-hostbill-dns-<version>.zip \
  -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_dns
# Settings > Apps > add connection
#   host: ote.hitechcloud.vn (test)
#   password: API token (empty = core token)
```

## Check these before you sell

- **Core plugin required.** Install hitechcloud-hostbill-core first: HostBill on PHP 8.1 to 8.4
- **Terminate is a request.** Cancellation goes out for end of period or immediately and is reported as a request
- **No admin action buttons yet.** Service actions are in the client widget. The admin account page shows the link to the service only
- **No suspend in the API.** The HiTechCloud service keeps running and stays billed to you, even when HostBill shows it as suspended

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-hostbill-dns-en.pdf)
