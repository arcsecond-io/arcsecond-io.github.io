---
title: "External Storages"
visibility: public
audience: astronomer
tier: guide
source: handwritten
---

# External Storages

**External Storages** are data storages you already own — as an astronomer or as an
observatory — attached to Arcsecond.local so that their content is indexed alongside the data
the installation holds itself. There is no limit on the number of storages you can attach.

Attached storages are **read-only** for indexing: Arcsecond.local never modifies anything in
them. Some kinds can also serve as the *destination* of new data on a self-hosted installation,
in which case Arcsecond writes inside a folder of its own on that storage, `Arcsecond/`, and
nowhere else. Credentials are provided once, then stored encrypted — see
[Credentials & Security](./credentials-security).

## Which storages

The table is what the code supports today, not a roadmap.

| Storage | Indexed | Can hold new data | Credentials |
| --- | --- | --- | --- |
| **Amazon S3** | yes | yes | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_S3_BUCKET_NAME` — see [Creating a read-only IAM user](./external-storage-aws) |
| **Dropbox** | yes | no | an app access token, and the root folder |
| **FTP** | yes | no | host, port, user, password, root folder |
| **SFTP** | yes | yes | host, port, user, a password *or* a private key (with its passphrase), root folder |
| **SMB / Windows share** | yes | yes | host, port, share name, domain, user, password, root folder |
| **Local disk** (self-hosted only) | yes | yes | the folder, on a disk made available with `arcsecond disks add` |

::: info What is not available
Azure, Google Drive and observatory archives (ESO, CADC, HST…) were listed as choices in
earlier versions of these pages and of the application. No backend ever existed for them: a
scan of one did nothing, silently. They have been removed from both. Ask us if you need one.
:::

## Amazon S3

Create a dedicated IAM user with a read-only policy on the bucket, and hand Arcsecond its access
key, secret key, region and bucket name. The full click-by-click procedure is on its own page:
[Creating a read-only IAM user for a bucket](./external-storage-aws).

## Dropbox

1. Log in to Dropbox and open the [App Console](https://www.dropbox.com/developers/apps).
2. Create an app, with **Scoped Access** for the API.
3. Choose **Full Dropbox** for the type of access, and give Arcsecond a root folder instead: it
   restricts itself to that folder. (With **App Folder**, the data Arcsecond reads must be placed
   under that app's folder.)
4. Name the app and create it. In its **Settings** tab, scroll to **OAuth2** and click
   **Generate** next to *Generate access token*.
5. Paste that token, and the root folder, into the Dropbox credentials form in Arcsecond.

## FTP

Host, port, user, password and the root folder to index. FTP carries credentials in clear over
the network: on anything but a trusted LAN, prefer [SFTP](#sftp).

## SFTP

Host, port, user and the root folder, plus either a password or a private key — with its
passphrase if it has one. SFTP is the recommended way to reach a server you do not control the
network to, and an SFTP storage can also hold the installation's new data.

## SMB / Windows share

The natural choice for an observatory NAS or a Windows machine sharing a folder: host, port
(445 by default), the share name, the domain if the share is on one, user, password, and the
root folder inside the share. An SMB storage can also hold the installation's new data.

## Local disk

A folder on a disk of the machine running Arcsecond.local, with no network share in between:
the fastest way to index terabytes already sitting on that machine. Arcsecond.local runs in
containers, so the disk must first be made visible to them. The CLI does it:

1. `arcsecond update` (and `arcsecond setup`) asks once whether there is a disk or folder of
   this machine to make available. Or, at any time:

   ```bash
   arcsecond disks add /mnt/astro
   ```

   with the path of the disk or folder: `/Volumes/Astro` on macOS, `D:/astro` on Windows. Add as
   many as you need; `arcsecond disks list` shows them and `arcsecond disks remove NAME` takes
   one away. The CLI restarts what needs to be restarted.
2. In **Attached Storages**, choose **Local Disk**, browse to the folder to attach, **Test**,
   and attach it.

Arcsecond.local reads nothing outside that folder: a path leading elsewhere, or a symbolic link
pointing out of the mounted disks, is refused. As with SMB and SFTP, it only ever writes inside
its own `Arcsecond/` directory, and only when the storage is attached writable.

## What happens once a storage is attached

Arcsecond.local scans and parses the content of an external storage exactly as it does for the
data [stored on the installation itself](./storage):

* FITS and XISF headers are extracted, for searching in the web interface,
* 2D-image and 1D-spectrum previews are generated,
* your list of **follow-up targets** is built from everything the installation holds and every
  storage you attached, each target with its data,
* observing nights are reconstructed when the headers allow it.

![Overview of Observations & Data](/images/observations-data-overview.png){data-zoomable}

::: info
An option to restrict the scan to specific folders is in the works.
:::

## Nights taken before the destination

On a self-hosted installation, the nights taken before a storage became the destination stay
where they were written: on the installation's own disk. Making a storage the destination
changes where the next nights go, and leaves the past ones untouched.

To move them, open **Headquarters › Data Storages** and select the destination. Under the
storages, Arcsecond says how many past nights are on the installation's disk, and offers to
move them there:

* nights move one at a time, oldest first, and only once a night is entirely on the storage
  is it deleted from the installation's disk;
* tonight's frames come first: the move waits while they are pushed;
* a night that cannot move (the storage is unreachable, say) stays where it is, whole, and is
  listed with the reason and a **Retry** button;
* a move can be cancelled at any time: the night being copied stays where it is.

Tonight's night itself is never moved: it stays on the disk it started on, and can be moved
from the next day on.
