---
title: "Your data on a farm"
visibility: embedded
audience: user
tier: guide
source: handwritten
---

# Your data on a farm

On a farm, the installation keeps none of your files for long. Your frames go to **a
storage of your own**, and the server holds them only until they are safely there.

## Add a storage first

Before your first night, attach a storage in **Headquarters → Data Storages** (on your
personal side, if your workspace is a personal account). It can be:

- **a disk at your pier**: a share (SMB) or an SFTP or FTP server on your pier's computer,
  or on a NAS at one of your pier's addresses;
- **a cloud storage** of your own: an Amazon S3 bucket, or a Dropbox folder.

A share or a server (SMB, SFTP, FTP) must answer at one of your pier's addresses: one
elsewhere on the host's network, or at another tenant's address, is refused, as Arcsecond
contacts your pier's addresses and nothing else for you. So is a folder on the
installation's own disks, which are the host's. S3-compatible services other than
Amazon's are refused too, unless their address is one of your pier's.

Your first writable storage becomes your **default destination**: new frames go there, in
an `Arcsecond/data` folder. With several, choose the destination in the table.

::: warning
Without a destination, Arcsecond doesn't start your exposures: sequences that expose,
exposures from the Observer Console and exposure chains are refused, with "Add a storage
of your own in Data Storages and make it your default destination, then start again."
:::

## How your frames travel

1. Your camera's frames land first in the server's cache.
2. Arcsecond pushes them to your destination, and checks they arrived.
3. Once confirmed, they leave the server. **Local retention** reads "Until pushed": nothing
   stays behind.

If your storage is unreachable (your pier's computer is off, say), your frames wait on the
server, and leave it as soon as the push goes through. Arcsecond checks your storage's
address again before every push and every scan.

The previews Arcsecond makes of your frames go beside them, on your storage.

## What stays on the server

A few things live on the server, and are therefore in the host's hands too:

- **The records**: your datasets, nights, sequences, targets and their history are rows in
  the installation's database, which the host runs and backs up.
- **The thumbnails of your procedures** (plate solving, autofocus, guiding, polar
  alignment) are kept in the database, with those records, and never expire.
- **Downloads**: when you download several files at once, the zip is made on the server's
  disk and deleted within a day.

Database backups are the host's: you don't see them, and your storage never receives them.

## Nights from before the farm

If this installation was an observatory before it became a farm, your past nights may
still be on the server's disk. **Data Storages** then offers to move them to your
destination, never to anyone else's. Each night leaves the server once it is on your storage.

## See also

- [Working on a telescope farm](./tenants)
- [External storages](/guides/data/external-storages): attaching SMB, SFTP, S3 and Dropbox storages
