---
title: "Tenants and their piers"
visibility: embedded
audience: admin
tier: guide
source: handwritten
---

# Tenants and their piers

Every tenant gets two things from you: **a workspace**, opened in the Tenants tool, and
**a pier**, which says where its telescope stands and where its servers answer. Both are
in **Headquarters → Tenants**.

## Opening a tenant

Click **Open a Tenant…** and choose:

- **A group** (a club, a team, a school): it gets a portal of its own. Give the group's name
  and the subdomain of its portal (three characters or more: lowercase letters, digits and
  inner hyphens). Its first account is the portal's owner, who adds the group's other members.
- **An individual**: it gets an account, and works on its personal side, with a short
  Headquarters of its own.

Then the first account: a username and a password. The tenant is asked to change the
password at first sign-in. With a mail server configured, also give an email address: the
tenant confirms it before signing in. Without one, the address is optional and nothing is
sent: hand the account over yourself.

A **label** is yours alone, for your own notes ("Pier 3, contract until 2028").

The new tenant is attached to your observing sites at once. It has no pier yet, so its
servers can't be reached: give it one next.

## Its pier

Select the tenant in the list, then **Add a Pier…**. A pier says:

- **The roof** over it: one of your roofs, or none when the tenant brings a dome of its
  own (which it registers on its side).
- **The computer beside the telescope**, optional: one of the computers on your Map. Its
  address is opened to the tenant too.
- **The addresses** where the tenant's servers answer, one per line: single addresses, or
  ranges of at most 256 addresses (`192.168.10.32/29`). No two tenants share an address,
  and loopback and link-local addresses are refused.

**For a tenant, Arcsecond contacts its pier's addresses and nothing else**: its Alpaca
servers, its live-image proxy and its storages must answer there. A tenant with several
telescopes, or several computers, can have several piers.

Your Map draws the piers as your floor plan: each under its roof, with the computer
inside it, whose it is, its addresses, and the tenant's telescopes standing there.

::: tip
Give each tenant a network of its own, and make its pier's addresses that network's.
Arcsecond keeps the server inside them; your firewall keeps the tenants apart. See
[Your farm's network](./network).
:::

## Moves under a closed roof

While the site's safety says NOGO, may a tenant unpark its mounts and open its covers when
the roof over them reports itself closed? It lets a tenant test in a closed building (a
slew, flats). It's off by default, and yours to allow, tenant by tenant: the **Moves under
closed roof** switch in the list. A tenant's own dome never opens under a NOGO, whatever
the switch says.

## Closing and reopening

**Close** stops a tenant's workspace: a group's portal stops answering its members, an
individual can no longer work here. Its data, its equipment and its piers stay. Tick **Show
closed** to see closed tenants, and **Reopen** one to give it back everything it had.

Close a tenant when its contract ends; delete nothing. Its frames are on its own storage
anyway.

## What else you see of a tenant

The list shows, for each tenant, its accounts (how many), its telescopes by name, its
piers, when someone last signed in, and whether it is open. You don't see its data,
targets or sequences from your portal: see [What the host sees](./what-the-host-sees),
which your tenants read too.
