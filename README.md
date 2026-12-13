## About me

I'm a full-stack developer in Alberta. I started out writing scripts and mods for video games as a teenager and have been programming for close to twenty years. These days I run my own infrastructure end to end and write most of the software that drives it, almost all of it AGPL-3.0.

Most of my work is mirrored here from my own Forgejo at [git.zephyrex.dev](https://git.zephyrex.dev).

## What I'm working on

### Infrastructure as code

My network is declared in NetBox and applied with OpenTofu. These are the pieces I had to write to make that work.

- **NetBox plugins** that make NetBox the source of truth for things it doesn't model natively: [services and app installs](https://github.com/JamesonRGrieve/netbox-services), [Proxmox guests](https://github.com/JamesonRGrieve/netbox-guests), [pfSense and OPNsense](https://github.com/JamesonRGrieve/netbox-pf), [AI model placement](https://github.com/JamesonRGrieve/netbox-ai), [DHCP](https://github.com/JamesonRGrieve/netbox-dhcp), [ZFS](https://github.com/JamesonRGrieve/netbox-zfs), [Cloudflare](https://github.com/JamesonRGrieve/netbox-cloudflare) and more, plus an [MCP server](https://github.com/JamesonRGrieve/netbox-mcp) so agents can read it.
- **OpenTofu providers** for the devices and services those records describe: [Proxmox VE/PBS/PMG](https://github.com/JamesonRGrieve/tofu-proxmox), [OPNsense](https://github.com/JamesonRGrieve/tofu-opnsense), [OpenWrt over ubus](https://github.com/JamesonRGrieve/tofu-openwrt-ubus), [Aruba switches](https://github.com/JamesonRGrieve/tofu-aruba-aos), [ERPNext](https://github.com/JamesonRGrieve/tofu-erpnext), [Authentik](https://github.com/JamesonRGrieve/tofu-authentik), [Stalwart mail](https://github.com/JamesonRGrieve/tofu-stalwart) and others.

### Frappe and ERPNext apps

Apps for running small businesses on ERPNext:

- [frappe-public-site-router](https://github.com/JamesonRGrieve/frappe-public-site-router) serves several businesses' websites from one Frappe site, each on its own domains.
- [frappe-auction](https://github.com/JamesonRGrieve/frappe-auction), [frappe-3d-print-quote](https://github.com/JamesonRGrieve/frappe-3d-print-quote) and [frappe-rebuilds](https://github.com/JamesonRGrieve/frappe-rebuilds) for selling and quoting through the website.
- Payment gateways for [Square](https://github.com/JamesonRGrieve/frappe-payment-square) and [Helcim](https://github.com/JamesonRGrieve/frappe-payment-helcim), and syncs with [Square](https://github.com/JamesonRGrieve/frappe-square-sync) and [eBay](https://github.com/JamesonRGrieve/frappe-ebay-sync).
- CRM add-ons: [lead heat](https://github.com/JamesonRGrieve/frappe-crm-heat-tracking), [multi-company](https://github.com/JamesonRGrieve/frappe-crm-multi-company) and [Messenger conversations](https://github.com/JamesonRGrieve/frappe-meta-messaging).

### Application framework

- [ServerFramework](https://github.com/JamesonRGrieve/ServerFramework) generates database models, GraphQL and REST endpoints, MCP tools, SDKs and tests from Pydantic models.
- [ClientFramework](https://github.com/JamesonRGrieve/ClientFramework) is the Next.js front end that goes with it, built from smaller pieces like [auth](https://github.com/JamesonRGrieve/auth), [zod2gql](https://github.com/JamesonRGrieve/zod2gql) and [zephyrex-ui](https://github.com/JamesonRGrieve/zephyrex-ui).

### Agentic AI

I wrote most of AGInfrastructure, an agentic AI framework, and its front ends: [AGInterface](https://github.com/JamesonRGrieve/AGInterface), a modular chat for agentic systems, and [AGInteractive](https://github.com/JamesonRGrieve/AGInteractive), its modular interface.

### Tabletop and Foundry VTT

- [zephyr-cartography](https://github.com/JamesonRGrieve/zephyr-cartography): road, river and terrain painting inside Foundry VTT, with its own [asset pack](https://github.com/JamesonRGrieve/zephyr-cartography-assets).
- [ttrpg-pdf-to-foundry-converter](https://github.com/JamesonRGrieve/ttrpg-pdf-to-foundry-converter) turns RPG books you own into Foundry compendiums, entirely in the browser.

### Hardware and cars

- [Modularack](https://github.com/JamesonRGrieve/Modularack), a fully 3D-printable rack system in 10, 14.5 and 19 inch widths.
- Parts and tools for the Mitsubishi 3000GT and Dodge Stealth: [climate control repair pieces](https://github.com/JamesonRGrieve/3shub-dcc-repair), [plugs and covers](https://github.com/JamesonRGrieve/3shub-scad-plugs-covers) and a [VIN storyteller](https://github.com/JamesonRGrieve/frappe-3s-vin-storyteller).
- [OpenFlowbench](https://github.com/JamesonRGrieve/OpenFlowbench), an open-source flow bench for fuel injectors.

## Languages

Python, Go, TypeScript (Next.js, React) and PHP, with OpenSCAD for printed parts.
