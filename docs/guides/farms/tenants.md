---
title: "Working on a telescope farm"
visibility: embedded
audience: user
tier: guide
source: handwritten
---

# Working on a telescope farm

This installation is a telescope farm. A **host** runs the site: the roofs, the weather
station, the safety of the whole site. You are one of its **tenants**: your telescope
stands on one of its piers, and you run it from Arcsecond as you would at an observatory
of your own.

This page covers signing in, your workspace and your pier, and registering your rig.
Then:

- [Your data on a farm](./tenant-data): where your frames go.
- [The host's site](./the-site): the roof, the weather and the safety, which are the host's.
- [What the host sees](./what-the-host-sees): what stays yours, and what does not.

## Your workspace

The host opens a workspace for each tenant. It is one of two kinds:

- **A group's portal**, for a club, a team, a school: the people of the group share it,
  with roles, as in any observatory on Arcsecond.
- **A personal account**, for an individual. It works on your personal side, with a short
  Headquarters of your own (your data storages and your settings).

Either way, it is yours alone. Other tenants don't see it, and you don't see theirs. A
**Tenant** badge under the Arcsecond logo says you are on a farm.

## Signing in

You don't create an account on a farm: the host creates your first account when it opens
your workspace, and gives you its name and password.

1. Open the address the host gives you (such as `http://10.20.0.10:5555`), at the pier or
   through the host's private network (VPN).
2. Sign in with the account the host gave you.
3. Choose a new password. Arcsecond asks for it at your first sign-in, before anything else.

If your account works in more than one place on the installation (a group's portal and
your personal side, say), Arcsecond asks **Where do you work today?** Pick one. You can
switch later from your profile menu.

In a group's portal, its owners and admins add its other members, from the portal's
settings, as in any observatory.

::: info
If Arcsecond says **No workspace is open for you**, the host has closed your workspace.
Your data is kept: ask the host to reopen it.
:::

## Your pier

A pier is your place on the site. The host sets it up for you:

- **the roof** it stands under, one of the host's roofs, or none if you have a dome of
  your own;
- **the computer beside your telescope**;
- **the addresses** where your servers answer: that computer's address, or a few of them.

Those addresses matter: **Arcsecond contacts your pier's addresses and nothing else for
you.** Your Alpaca servers, your live-image proxy and a storage you keep at the pier must
answer there. Ask the host if an address is missing.

## Registering your rig

You register your equipment in the Control Room's Equipment Registry, as at any
observatory: your telescope, camera, focuser, filter wheel and so on, through Alpaca.

What changes on a farm is the Alpaca server step. Instead of typing an address, you pick
**one of your pier's addresses** from a list, and type the server's port (`11111` for
ASCOM Remote, for example). If the list is empty, you have no pier yet: ask the host for one.

When the Control Room searches the network for Alpaca servers, it shows you your own
servers only.

For webcams and all-sky cameras of your own, run the
[live-image proxy](/guides/operating/live-image-proxy) on your pier's computer, and
register the cameras through it. You can't use the installation's own proxy, nor the
host's cameras.

::: tip
Your telescope's Alpaca server answers only to Arcsecond on a well-run farm: the host's
firewall refuses it to everyone else, other tenants included. If you need to reach it
yourself (from NINA or ASCOM tools on your pier's computer), do it from that computer.
:::

## What you can't do here

Some things are the host's, and Arcsecond doesn't offer them to tenants:

- creating accounts on the installation, or a new portal;
- changing the site, its roofs, weather stations, safety monitors or cameras (you
  read them, and use them in your setups: see [The host's site](./the-site));
- the installation's settings: its licence, its mail server, its backups;
- a storage on the installation's own disks (see [Your data on a farm](./tenant-data)).
