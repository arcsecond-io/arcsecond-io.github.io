---
title: "Setting up a farm"
visibility: embedded
audience: admin
tier: guide
source: handwritten
---

# Setting up a farm

This page is for the host: what makes an installation a farm, and what to set up before
opening the first tenant.

## Choosing farm mode

The first run of a fresh installation asks four things, in this order: your account,
**what the installation is**, its observing site, and its licence. To the second question,
answer **a telescope farm**.

You answer it once. A farm is licensed and priced apart from an observatory, so neither
the installation's pages nor its admin can change the answer afterwards: to change it,
write to Arcsecond. A farm becomes an observatory again only while it hosts no open tenant.

**Headquarters → Settings** shows the answer, read only, at the top of the licence
section.

## Your portal

As the host, you work in the installation's own portal. A **Farm** badge under the
Arcsecond logo says so. Your portal holds what runs the site:

- in **Headquarters**: Tenants, the Site Board, the Map (your floor plan), the Schedule,
  Data Storages (for your backups) and Settings;
- in the **Control Room**: the Equipment Registry, for the site's equipment, and the Safety
  Configuration, for the site's safety.

There is no Data Grand Central, and no observing tool (Observer Console, Night Scheduler,
Calibration Manager…): **the host has no telescope.** If you observe too, open a tenant for
yourself, and work there like any other tenant.

## The observing site

The site you give at the first run is the farm's. Every tenant is attached to your sites,
and to no other, as soon as its workspace opens. Add or remove a site later, and every
tenant follows. Tenants read the site, and can't change it.

## The site's equipment

Register the site's equipment in the Control Room's **Equipment Registry**:

- **roofs and domes**, the ones over your piers;
- **weather stations** and **safety monitors**, which make the site's verdict;
- **all-sky cameras** and **webcams**.

Through Alpaca, your portal registers the device kinds of a site only: domes, safety
monitors and observing conditions. Telescopes, cameras and the rest are the tenants'.

Tenants read your equipment and can name it in their setups (the roof over their pier, the
site's weather). Only you change it and command it.

## Settings

In **Headquarters → Settings**:

- **Licence**: the farm's.
- **Email configuration**: with a mail server, a tenant's first account confirms its address
  before signing in, and password resets work. Without one, nothing is sent: you hand over
  the account yourself.
- **Registration**: a farm takes none. Nobody creates an account on their own; you open
  tenants instead (see [Tenants and their piers](./opening-tenants)).

## Backups

The database is yours to keep, with every tenant's records in it. Arcsecond dumps it every
hour on the server's disk. In **Headquarters → Data Storages**, attach a storage of your
own (a NAS, an S3 bucket, an SFTP server) and click **Use for backups**: every new dump is
copied there too, off the server. Until you do, a warning says the backups stay beside the
database. See [Backups](/guides/operating/backups) for restoring one.

Your tenants' frames never come to your storages: each tenant keeps its own.

## The network

Before the first tenant, read [Your farm's network](./network): the firewall rules
Arcsecond can't apply for you, and how tenants reach the server through your VPN.
