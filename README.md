# Hotspot updater for nbt-aacp

An idea for [valinet/nbt-aacp](https://github.com/valinet/nbt-aacp), with a working prototype: **the NBT updates itself over the phone's hotspot.**

There is no laptop, cable or USB stick, and no app or browser page on the phone. You do everything on the car's screen with the iDrive knob, and the phone only shares its internet.

<img width="400" alt="The list offers a newer version" src="img/choose.png"> <img width="400" alt="Downloading the new version, 24 %" src="img/installing.png">

*Two pictures from the car.*

## To valinet and ghreyy59

Hi [valinet](https://github.com/valinet) and [ghreyy59](https://github.com/ghreyy59),

This comes from the [nbt-wireless](https://github.com/aurimelisprojects/nbt-wireless) project. An email was sent to valinet before it was made public, but it may not have reached him, so this is written here, to both of you.

First of all: big fan here. Without your work, nbt-wireless wouldn't exist. nbt-aacp is in daily use here, and it's great to see how far it has come.

Because nbt-wireless was built on nbt-aacp, it took about three hours to get wireless CarPlay onto the car's screen for the first time. Wireless Android Auto took a lunch break. Both were done with Claude, on the €20 plan.

That's why there's no point in doing the same work twice. **Let's work together and merge the projects.** It would make for happier users: one project to install, and one place to ask for help. And nbt-wireless would be back on the right path: valinet/nbt-aacp.

You already have wireless, so the main thing nbt-wireless can bring is the updater on this page. It's a working prototype.

Help with the marketing is on offer too, so that more NBT owners hear about the merged project. In 16 days, videos about nbt-wireless have had more than 300,000 views on social networks, and people all over the world saw them. In 6 days, it has been downloaded more than 2,500 times from GitHub. Your numbers went up even more: in 12 days, the release that nbt-wireless runs on has been downloaded more than 7,700 times.

By the way, your [Wall of fame](https://github.com/valinet/nbt-aacp#wall-of-fame) has everything except a marketing department. Consider this an application:

> 📣 **Word of mouth** *300,000 views, and a huge community gathered along the way. The whole budget went on a Wi-Fi stick.*

And sorry for any issues from nbt-wireless users that ended up with you.

You're only taking fixes right now, so there's no rush. As soon as you're ready, the code will be shared with you. Let's get in touch and talk.

Happy holidays to you both, to everyone who works on nbt-aacp, and to all its users! 🎄

P.S. 🖕 to MMI boxes and all those aftermarket Android boxes that cost a fortune and still lagged or didn't support something...

## What the driver does

1. Park, and switch on the phone's hotspot.
2. Pick the hotspot. The password is entered once, with the knob.
3. Press **Install** and wait for the download.
4. Restart. The new version is in the other slot, and the old one stays as the way back.

![The whole update: hotspot, password, version, checks, download, installed](img/gif/update.gif)

*The GIFs on this page are drawn by the updater's own screen code on a computer, with a make-believe car and shorter waits.*

## Everything it does

| | |
|---|---|
| **Choose the slot**<br>Automatic takes the slot that isn't running. It warns before replacing the running version.<br><img width="400" alt="Choosing the slot" src="img/gif/slots.gif"> | **Go back to an earlier version**<br>Versions that were replaced are kept on the NBT, so this needs no internet.<br><img width="400" alt="Bringing back an earlier version" src="img/gif/previous.gif"> |
| **The hotspot disappears**<br>The updater waits up to two minutes for the phone, then goes on from where the download stopped.<br><img width="400" alt="Waiting for the hotspot" src="img/gif/lost-hotspot.gif"> | **Something fails**<br>The screen says what happened and whether anything was changed. The QR code leads to a help page.<br><img width="400" alt="A failed update with a QR code" src="img/gif/failed.gif"> |
| **What's new**<br>Shown once, after the restart into the new version.<br><img width="400" alt="What's new" src="img/gif/whats-new.gif"> | **Update history**<br>What was installed, when, in which slot, and what failed.<br><img width="400" alt="The update history" src="img/gif/history.gif"> |
| **Back up to a USB stick**<br>Versions, settings and phone pairings.<br><img width="400" alt="Backing up to a USB stick" src="img/gif/backup-usb.gif"> | **Restore from a USB stick**<br>What is on the NBT now is saved first.<br><img width="400" alt="Restoring from a USB stick" src="img/gif/restore-usb.gif"> |
| **The updater updates itself**<br>It does that first, without restarting the NBT. If the new one doesn't start, the old one comes back.<br><img width="400" alt="The updater updating itself" src="img/gif/updates-itself.gif"> | **About**<br>The installed versions.<br><img width="400" alt="The About screen" src="img/gif/about.gif"> |

### Developer menu

It is hidden: **Advanced → About**, then seven presses on the **Updater** row. It stays under Advanced until you choose **Hide developer menu**. It can't get around the checks: whatever it installs has to be signed too.

| | |
|---|---|
| **Opening it**<br>All eight rows of the menu.<br><img width="400" alt="Opening the developer menu" src="img/gif/developer.gif"> | **Channel**<br>**Test** offers versions that aren't finished yet, **Stable** only normal releases.<br><img width="400" alt="Switching to the test channel" src="img/gif/channel.gif"> |
| **Install with a code**<br>Six digits open one extra signed build, for example a fix that one owner should try.<br><img width="400" alt="Installing with a code" src="img/gif/code.gif"> | **Details**<br>Versions, slots, free space and the last error with its code.<br><img width="400" alt="The details screen" src="img/gif/details.gif"> |
| **Self-test**<br>Checks the updater and changes nothing.<br><img width="400" alt="The self-test" src="img/gif/self-test.gif"> | **Reset the updater**<br>Forgets the hotspot, versions marked bad, or old downloads. The history and the backups stay.<br><img width="400" alt="Resetting the updater" src="img/gif/reset.gif"> |

Two more rows: **Collect logs** (under [More functions](#more-functions)) and **Install while unstable**. After several unexpected restarts the updater refuses to install. That row allows it until the screen is closed.

### Error codes

![Five failures, one after the other](img/gif/errors.gif)

The screen says in words what went wrong, with the code behind it. The code is also in the QR code's address, in the saved history and under **Details → Last error**.

| Code | What the screen says |
|---|---|
| **Connection** | |
| `E01` | No internet connection |
| `E02` | This network does not let us through |
| `E03` | The server did not answer as expected |
| `E05` | Connection lost |
| `E06` | The update was cancelled |
| **Downloaded file** | |
| `E12` | The downloaded file is damaged |
| `E13` | The downloaded installer cannot be used |
| **Signed list** | |
| `E21` | The update list is not signed by us |
| `E22` | The update list cannot be read |
| `E23` | The update list is for another channel |
| `E24` | The update list is older than the last one seen |
| `E25` | The update list has expired |
| `E26` | This updater accepts no list, it has no keys |
| `E28` | Our own list has no address yet |
| **Installing** | |
| `E27` | The disk of the unit cannot be written |
| `E31` | Not enough free space |
| `E32` | The CarPlay program did not take the update |
| `E33` | NBT Plus did not take the update |
| `E34` | Another update is being worked on |
| `E35` | An installed update waits for its restart |
| `E36` | The version that is there now cannot be saved, and no download brings it back |
| **After installing** | |
| `E40` | The backup could not be put back |
| `E41` | The new CarPlay version did not start, the previous one runs |
| `E42` | The unit did not restart by itself, the update is used from its next start |
| **The updater itself** | |
| `E43` | The updater is switched off |
| `E90`, `E91` | The update, or the check, broke off |
| `E99` | The updater failed |

### More functions

| | |
|---|---|
| **Checks before installing**<br>Free space, the hotspot, gear, engine and battery.<br><img width="400" alt="Checks before installing" src="img/gif/checks.gif"> | **Logs**<br>To a USB stick, or to the phone with a QR code.<br><img width="400" alt="Collecting the logs" src="img/gif/logs.gif"> |
| **Settings backup on the phone**<br>A small file with settings and phone pairings, out and back in with a QR code.<br><img width="400" alt="Backup to the phone and back" src="img/gif/phone.gif"> | |

"NBT Plus" on a few screens is an optional add-on. The updater doesn't need it.

## How it works

| Step | What happens on the NBT |
|---|---|
| **Screen** | `native_service` is paused while the updater is open. Its pictures go through `nbt_decoder`, which has to be running, and the knob is read from `input.fifo`. A second process lets the service go on if the updater crashes. |
| **Wi-Fi** | The updater borrows the USB adapter from `nbt_wifi` and joins the hotspot as a client. It gives the adapter back when it closes. |
| **Version** | It reads a small signed list: version, address, size and SHA-256. |
| **Download** | The official installer comes straight from the nbt-aacp release on GitHub, over HTTPS. If the connection drops, the download goes on from where it stopped. |
| **Install** | It checks the SHA-256, takes the files out of the installer and puts them into nbt-aacp's own staging folder. **nbt-aacp's own code installs them** at the next start. |

The updater has its own iDrive plugin and its own two folders. It doesn't replace any nbt-aacp files itself.

## Code

The code isn't public. It will be shared with the maintainers of nbt-aacp as soon as they're ready. It uses the same licence as nbt-aacp, PolyForm Noncommercial 1.0.0. The Wi-Fi client is GPLv3.

From the [nbt-wireless](https://github.com/aurimelisprojects/nbt-wireless) project. Unofficial, and not affiliated with the car's maker, Apple or Google.
