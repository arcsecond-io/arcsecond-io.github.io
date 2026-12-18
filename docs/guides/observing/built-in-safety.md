---
title: "Built-in Safety"
visibility: public
audience: astronomer
tier: guide
source: handwritten
---

# Built-in Safety

**You are in charge. Arcsecond protects the observatory while you are not watching.** It never takes control away
from you, and it never reopens anything on its own. A few protections still act without being asked, and this page
explains each one, so that nothing the observatory does comes as a surprise.

What you set up yourself, the condition sets and the procedures they run, is described in
[Safety Configuration](./safety-configuration). This page covers what comes with Arcsecond whatever you configure.

::: danger
None of this replaces the observatory's own protections, such as limit switches and a rain sensor wired to the dome.
Arcsecond can only act on devices that answer it.
:::

## Who is in charge

The person who holds the control of a setup in the [Observer Console](./observer-console) commands it. A running
sequence holds its devices too, even for that person: to take over, pause the sequence. The one exception is a
command that stops or closes something, such as parking, closing the dome or aborting. The person in control can always
send it, and the sequence holding the device is aborted.

Any member can press **Emergency Stop** on any setup, and a visitor can press it on the setup they control. It
launches the site's Fail-Safe Shutdown.

When you log out while something of yours is still running or connected, Arcsecond asks what should become of it
before letting you go.

## How conditions are watched

Every condition set is evaluated every 30 seconds. A NOGO makes Arcsecond first abort the work running on the
affected setups, so that nothing keeps commanding a device that is being closed. Then the set's procedure runs.

A reading that stops arriving is not taken as good news. When an outdoor reading, such as the wind or the safety
monitor, is missing or too old, the condition fires as if it were dangerous, and the log says so. If missing readings
are the only reason for a NOGO, a running sequence is ended and its rig left safe. If you are observing by hand, you
get a warning instead, and nothing is closed on you.

Sun Avoidance is the one set you cannot turn off: it keeps every telescope at least 15° away from the Sun.

## What a shutdown always does

Some tasks of a procedure can fail, and you choose whether a failure aborts the rest. An aborted procedure still runs
its parks and its closes, whatever failed before them, because these are what leave the observatory safe. A slew sent
to a mount that is already parked is skipped instead of failing.

When Arcsecond makes a rig safe on its own, it always goes in the same order. It stops guiding and tracking, parks the
mount, lets the camera warm up, and closes the cover and the dome. Each step is attempted even if the one before it
failed.

## Making sure the dome closed

Arcsecond does not take a close command as proof. After a shutdown, it watches until the dome reports itself closed.
If the dome refuses, does not answer, or is still not closed after 5 minutes, Arcsecond sends one e-mail to the dome's
owner, or to the admins and owners of the observatory. It then tries again every minute, for as long as needed, until
the dome reports itself closed.

It stops trying only if the dome is opened through Arcsecond, or if its device is removed from the registry. An
opening made by hand, with the dome's own controls or software, does not stop it. That is why the e-mail warns that
the dome may start moving at any time. If you go into the building after such an e-mail, open the dome from Arcsecond,
or cut its power.

On a self-hosted installation, these e-mails are only sent once an e-mail server is set in the observatory's
[Settings](/guides/team/#settings). Until then, they are only written in the logs.

## Roll-off roofs

A roll-off roof slides over the telescopes, and can hit a tube that is not parked. In the
[Equipments Registry](./equipment-registry), set the enclosure's kind to roll-off roof: an enclosure registered as a
dome closes whatever the mounts do. On a telescope farm, a new enclosure is a roll-off roof unless you choose
otherwise.

Arcsecond closes a roll-off roof only once every mount under it reports itself parked, whoever owns them. It sends the
mounts you command to park first. A mount that does not answer is not known to be parked, so the roof stays open. After
4 minutes, Arcsecond sends the e-mail described above, then keeps trying.

The **Close Shutter** button of the Observer Console does not wait for the mounts. When you close the roof by hand, you
decide.

## Nothing opens under a NOGO

While a condition set says NOGO, opening a dome is refused, whoever sends the command: you, a sequence, or a target of
opportunity. Unparking a mount and opening a cover are refused too. The **Safety Configuration** header lets you allow
them when the dome over the telescope reports itself closed, so that you can test in a closed building. On a telescope
farm, the host decides this for each tenant.

A NOGO caused only by the Sun's altitude, as when Night Bounds says it is daytime, refuses nothing. A dome is often
opened in daylight for maintenance.

If a dome is opened anyway, with a hand paddle or the dome's own software, Arcsecond notices it on its next check of
the episode. It parks the telescopes under the dome and closes it again. On a telescope farm, the host's roof is left
to the host.

## During a sequence

A sequence that the [Night Scheduler](./night-scheduler) runs on its own is watched more closely than you would be.

When conditions turn bad, the sequence is interrupted and the rig made safe. At dawn the same happens, recorded as the
normal end of the night rather than as an error. Twilight sky flats are the exception: they declare in advance how high the Sun may
be while they run, and dawn does not interrupt them. Weather and Sun Avoidance still do.

Lost guiding spoils frames but endangers nothing, so it never closes the dome. When the guide star is lost, guiding
stops correcting the mount and searches for the star where it was. Meanwhile the sequence starts no new frame. It also
waits while the guiding error is above 2.5″, measured through the guide camera's pixel scale. The frame being taken
finishes. Once guiding is good again, and a star found again has held for a few frames, the night goes on. If it is
not good again within 10 minutes, the sequence stops, with the reason in its log, and the mount is parked. The dome is
left to the weather conditions, and the camera stays cold, so that you can resume the sequence when the sky allows.

If a meridian flip fails, the rig is made safe as usual, dome included.

If opening the dome, opening the cover or unparking fails or is refused, the night stops there: a sequence never
exposes through a closed dome. **Resume** is refused while a NOGO stands.

**Disconnect All** leaves the safety monitor and the weather station connected, so that the conditions stay watched.

## What safety never does

Safety never reopens. Once closed, the observatory stays closed until someone reopens it, with the **Reopen** procedure
or by hand.

Safety never overrides you. What you command by hand is yours, unless a NOGO forbids it as described above. And every
GO and NOGO is kept in the **Decisions Log** of [Safety Configuration](./safety-configuration), with the conditions
that caused it and what was done.
