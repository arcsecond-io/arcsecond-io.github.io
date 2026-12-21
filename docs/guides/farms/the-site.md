---
title: "The host's site"
visibility: embedded
audience: user
tier: guide
source: handwritten
---

# The host's site

On a farm, the site is the host's: its observing site, its roofs, its weather stations,
its safety monitors, its all-sky cameras and webcams, and the safety of the whole site.
You read all of it and use it in your setups. You change none of it.

## The observing site

Your workspace is attached to the host's observing site, and to no other. Its location,
horizon and time zone are the host's: you read them, and Arcsecond uses them for your
nights, but you can't edit them or add a site of your own.

## The roof over your telescope

If your pier stands under one of the host's roofs, your setup names that roof, and only
that one. The roof is the host's to open and close:

- your sequences, procedures, exposure chains and fail-safe **never move it**;
- your setup **waits for it**: a night under a closed roof waits until the host opens it;
- when the host runs a task on the roof (opening it, closing it), you watch it live in your
  Control Room, but you can't command it.

If you have a dome of your own, it is yours: register it like the rest of your rig, and
your setup drives it as at any observatory. The site's NOGO still closes it, and it never
opens while the NOGO lasts.

## Weather and safety

The host's weather stations and safety monitors make the **site's verdict**: GO, or NOGO
when the weather turns or a monitor says unsafe.

- **The host's NOGO binds every telescope on the site, yours included.** Your sequence
  stops, and your rig is put through its fail-safe once (parked, covers closed), whether a
  sequence was running it or you were driving it by hand.
- **Your own safety decisions bind your setups only.** A rule of yours, on a device of your
  own, never stops anyone else's telescope, nor the roof.

You read the host's safety sets in your Safety Configuration, with their verdicts, as read
only. They are the host's to change.

### Moving under a closed roof

During a NOGO, may your mount unpark and your covers open while the roof reports itself
closed (to take flats, or test a slew)? That is the host's choice, tenant by tenant. You
read it in your safety settings. Ask the host if you need it changed.

## The site's cameras

The host's all-sky cameras and webcams are listed with the site's equipment, but their
live image is the host's: Arcsecond streams it to the host, not to you. For a view of your
own, register cameras of your own, through a proxy on your pier's computer: see
[Registering your rig](./tenants#registering-your-rig).

## See also

- [Working on a telescope farm](./tenants)
- [Built-in safety](/guides/observing/built-in-safety) and
  [Safety configuration](/guides/observing/safety-configuration)
