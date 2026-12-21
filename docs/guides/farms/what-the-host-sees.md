---
title: "What the host sees"
visibility: embedded
audience: user
tier: guide
source: handwritten
---

# What the host sees

Your workspace is yours: your data, your targets, your sequences. The host runs the site,
and sees what it needs to run it. Here is the line between the two, said plainly.

## Other tenants

Other tenants see nothing of yours, and you see nothing of theirs: not your workspace,
not your telescope, not your pier. Arcsecond never contacts another tenant's computers for
you, nor yours for them.

## The host, in Arcsecond

In its own portal, the host sees:

- **In its list of tenants**: your workspace's name and the label it gave you, how many
  accounts it has, your telescopes by name, your pier and its addresses, when someone last
  signed in, whether your mount may move under a closed roof (its choice), and whether
  your workspace is open or closed.
- **On its site board**, for each telescope on the site: its name, whose it is, its pier,
  whether it is parked, tracking or slewing, what is driving it, and the name and state of
  the sequence it runs.
- **On its floor plan**: the piers, whose each one is, its addresses and computer, and the
  telescopes standing there, by name.

It does not see, in Arcsecond, your frames, your datasets, your targets and target lists,
the content of your sequences, your notes, your storages or your members.

The host does not drive your telescope either. The one thing on the site that moves it
without you is the site's NOGO, which puts every rig through its fail-safe (see
[Weather and safety](./the-site#weather-and-safety)).

## The host, as the owner of the server

The host also runs the machine Arcsecond is installed on. Whoever administers a server
can read what is on it, whatever the application shows. On a farm, that is:

- **the database**, with every workspace's records: accounts, datasets, nights, sequences,
  targets, and the thumbnails of your procedures. The host backs it up, so its backups hold
  the same;
- **your frames while they wait on the server**, before their push to your storage is
  confirmed, and the zips of your downloads, for a day at most.

Your frames themselves are on your storage, out of the server's reach once pushed.

::: tip
This is how hosting works anywhere. It is why the host's word matters as much as the
software's: what you agree with the host about your data is part of your setup.
:::

## See also

- [Your data on a farm](./tenant-data)
- [Working on a telescope farm](./tenants)
