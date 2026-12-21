---
title: "Your farm's network"
visibility: embedded
audience: admin
tier: guide
source: handwritten
---

# Your farm's network

A telescope farm puts one Arcsecond.local server on your network, and around it the
computers of the tenants you host: one beside each telescope, at its pier. Your tenants
work from those computers, or from home through a private network (VPN) you give them.

Arcsecond keeps each tenant inside its own addresses when it contacts the piers. It
cannot decide who reaches what on your network: that is your firewall's job. This page
says which is which, and what to set up.

It adds to [Arcsecond.local on your network](/reference/network/), which lists what
every installation listens on and contacts. Read that first if you have not.

Throughout this page:

- `10.20.0.10` stands for the **server running Arcsecond.local**.
- `10.20.1.0/24`, `10.20.2.0/24`… stand for the **networks of your piers**, one per tenant.
- `11111` stands for the port of a tenant's Alpaca server (the ASCOM Remote default).

Replace them with your own.

## Who talks to whom

| From | To | Port | What for |
| --- | --- | --- | --- |
| Your tenants' browsers (at the pier, or through your VPN) | the server | 5555 | Arcsecond itself, its API and its live updates: everything goes through this one port |
| The server | each pier's Alpaca servers | the port of each server (`11111`…) | Driving the telescopes, cameras, focusers… of that pier |
| The server | a pier's live-image proxy | 8765 | A tenant's webcams and all-sky cameras, only if it registers some |
| The server | each tenant's storage | 445, 22, 21 or 443 | Pushing the tenant's frames: SMB, SFTP, FTP, or S3 and Dropbox over HTTPS |
| The server | your own site equipment | as you set it | The roofs, weather stations, safety monitors and cameras you register |
| The server | the Internet | 443 | As on [any installation](/reference/network/): licensing.arcsecond.io is required |

Nothing else needs to reach the server. Port 8800 answers on the server itself only, and the
database and the message broker publish no port at all.

## What Arcsecond enforces

**For a tenant, the server contacts that tenant's addresses and nothing else.** The
addresses are the ones you give its piers, in the Tenants tool. Arcsecond checks every
address a tenant registers, for an Alpaca server, a storage or a camera proxy, and
checks again each time it connects. A name is resolved first, and every address it
resolves to must be the tenant's. A tenant with no pier reaches nothing.

That holds whatever your network allows. Also:

- No two tenants share an address: a pier's address can't be given to another tenant.
- A tenant's storage is never a disk of the server. Its frames stay on the server only
  until their push to its storage is confirmed.
- Searching the network for Alpaca servers, from the Control Room, shows a tenant its own
  servers only.

Your own site equipment is not restricted: as the host, the server reaches whatever you register.

## What only your firewall can do

### 1. A tenant's Alpaca ports answer the server only

Alpaca has no passwords. Anyone who reaches a pier's Alpaca port can move its telescope,
open its camera shutter or switch off its power box. Arcsecond can't prevent that: only a
rule on your network can.

On each pier network, allow the Alpaca ports (and the live-image proxy, 8765, if the
tenant has one) **from `10.20.0.10` only**, and refuse them from everywhere else, the
other piers and your VPN included.

### 2. Keep the piers apart

Arcsecond never puts one tenant's computer in touch with another's, but nothing in
Arcsecond keeps them from talking to each other directly. Give each tenant a network of
its own (a VLAN, or at least a subnet with rules between them), so that a pier reaches
the server and the Internet, and no other pier.

### 3. Let the server reach the piers, and nothing reach the server but port 5555

The server must open connections to every pier network, on the ports above. In the
other direction, the piers and your VPN need TCP 5555 on the server, and nothing else.

::: tip
Separate pier networks have one more effect: the Control Room's search for Alpaca
servers (a broadcast, UDP 32227) stays on the server's own network and finds nothing on
the piers. That changes nothing for your tenants. When they register an Alpaca server,
Arcsecond offers their pier's addresses to pick from, and they add the port.
:::

## Tenants at home, through your VPN

A routed VPN works like your local network: a tenant who reaches `10.20.0.10:5555`
signs in and works as at the pier. A few things differ.

### Use an address, not `arcsecond.local`

Names ending in `.local` are found by a broadcast on the local network, and broadcasts do
not cross a VPN. Give your tenants the server's fixed address (`http://10.20.0.10:5555`),
or a name your VPN's DNS hands out.

Then declare that same address on the server, once, because it is the one address
written into invitations and password-reset emails. Everyone gets the same links, at the
pier and at home:

```bash
arcsecond setup --lan-host 10.20.0.10
arcsecond restart
```

### What each tenant's VPN should allow

- the server, on TCP 5555;
- its own pier computer, on the port of the remote desktop it uses;
- nothing else on your network.

Arcsecond does not check where a session comes from: anyone who reaches port 5555 sees
the sign-in page. What keeps tenants apart is their accounts and the workspaces you open
for them, and what keeps strangers out is your VPN. So don't publish port 5555 on the
Internet.

### Windows: a VPN that ends on the server

The firewall rule set up for the local network (see
[Access from other computers](/start/network)) covers networks marked *Private*. If the
VPN ends on the server itself, Windows may mark its adapter *Public*, and the rule
does not apply there. `arcsecond doctor` on the server says so. Most farms end the VPN on
their router or firewall instead, where nothing changes on the server.

### Plain HTTP, or your own certificate

Arcsecond.local speaks plain HTTP. The VPN encrypts the way from the tenant's home to
your network; between your VPN gateway and the server, traffic is in clear text on your
network.

Browsers keep a few features for HTTPS pages, so over plain HTTP:

- copying to the clipboard uses an older method, and the geolocation button is off;
- Transient Sky push notifications are unavailable;
- Astro-Frames, an HTTPS site, can't read the installation from a tenant's browser, and says so.

To avoid all of that, put a TLS-terminating reverse proxy of your own in front of the
server, with a certificate for its name, and declare both:

```bash
arcsecond setup --lan-host obs.example-farm.net
```

then set `HOSTED_FRONTEND_SCHEME=https` in `.env` (see
[Environment](/reference/compose/environment#hosted_frontend_scheme)) and run
`arcsecond restart`.

## Checklist

- [ ] The server has a fixed address, declared with `arcsecond setup --lan-host`.
- [ ] Each tenant's pier has its addresses in the Tenants tool, and its own network.
- [ ] On every pier network, the Alpaca ports (and 8765) answer the server only.
- [ ] Piers can't reach one another.
- [ ] The server reaches every pier, its tenants' storages, and licensing.arcsecond.io.
- [ ] Each tenant's VPN reaches the server on 5555 and its own pier, nothing more.
- [ ] Port 5555 is not published on the Internet.

## Check it yourself

- On the server, run `arcsecond doctor`: it checks the port, the firewall rule and the
  outbound destinations.
- From a tenant's VPN, open `http://10.20.0.10:5555`: the sign-in page appears.
- From one pier's computer, try another pier's Alpaca server, for example
  `http://10.20.2.11:11111/management/apiversions` in a browser. It must not answer. If
  it does, rules 1 and 2 above are not in place.
