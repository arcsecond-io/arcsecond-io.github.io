---
title: "Running the site"
visibility: embedded
audience: admin
tier: guide
source: handwritten
---

# Running the site

The site is yours to run: its roofs, its safety, and every telescope standing on it
when the weather turns. This page covers the site's verdict, the roofs, and the Site Board.

## The site's verdict

Your weather stations and safety monitors make the site's verdict, as at any observatory:
set its rules in the Control Room's **Safety Configuration**
(see [Safety configuration](/guides/observing/safety-configuration)).

On a farm, the verdict reaches further:

- **Your NOGO binds every telescope on the site.** Every tenant's sequence stops, and every
  tenant's rig is put through its fail-safe once per NOGO episode (parked, covers closed),
  whether a sequence was running it or someone was driving it by hand. A tenant's own dome
  is closed too.
- **A tenant's decisions bind its own setups only.** A tenant's own sensor, or its own
  rule, never stops another tenant, nor closes your roof.
- **Your safety sets are yours.** Tenants read them, with their verdicts, and can't change
  them. They get none of their own copies.

## The roofs

Your roofs are yours to open and close. Nothing a tenant runs moves them: under your roof,
a tenant's sequences, procedures, exposure chains and fail-safe wait for it. Open and
close them from the Control Room's **Equipment Registry**, where each roof has its controls.

When you run a task on a roof, the tenants under it watch it live in their Control Room.
They can't command it.

A tenant's setup can name your roof over its pier, and no other.

## The Site Board

**Headquarters → Site Board** shows the whole site at a glance, refreshed every 15 seconds:

- **for each of your roofs**: its shutter, and every tenant's telescope under it;
- then **the tenants' rigs under a dome of their own**.

For each telescope: whose it is and its pier, whether its mount is parked, tracking or
slewing, what holds it (a sequence, someone at the Observer Console…), and the sequence
that runs on it.

It reads what the server last heard from each device. A mount silent for five minutes
reads as unknown: its computer may be off, or its Alpaca server down.

::: info
The Site Board watches; it doesn't act yet. Stopping and parking a tenant's telescope from
the board is planned. Until then, the site's NOGO is what secures every rig, and a word to
the tenant does the rest.
:::

## The site's cameras

Your all-sky cameras and webcams stream to your portal. Tenants see them listed with the
site's equipment, but their live image is yours: Arcsecond doesn't stream them to tenants.

## The Schedule

Your Schedule is the site's calendar: maintenance, closures, your own bookings. Tenants
don't see it: a group tenant keeps a Schedule of its own, in its portal.
