# Hearth OS updates

Builds of Hearth OS, a fork of LineageOS for the Amazon Fire Max 11 (`sunstone`), and the
update feed that tablets running it read.

There is no source code here:

- `sunstone.json` is the list the tablet's Updater app reads.
- The builds themselves are attached to this repository's [Releases](../../releases).

## Updating a tablet that already runs Hearth OS

Nothing to do by hand. Open **Settings > System > System updates**: a new build appears there, and
the tablet downloads it, checks it and installs it. It only accepts builds signed with the
Hearth OS key.

## Installing Hearth OS on another tablet

This works only on a Fire Max 11 whose bootloader is already unlocked and which already has
the LineageOS recovery installed. A tablet still on Amazon's Fire OS cannot install it, and
this page does not cover unlocking one.

1. Back up anything you want to keep. Step 3 erases the tablet.
2. Download the newest `HearthOS-…-sunstone.zip` from [Releases](../../releases) to a computer
   and check its SHA-256 against the one in `sunstone.json`.
3. Start the tablet in recovery and choose **Factory reset > Format data**.
4. Choose **Apply update > Apply from ADB**, then on the computer run
   `adb sideload HearthOS-…-sunstone.zip`.
5. Recovery warns that the signature could not be verified, because the build is signed with
   the Hearth OS key and not the one your recovery knows. Choose to install anyway.
6. Restart. Later builds arrive through the Updater.

Hearth OS comes with no warranty of any kind. You install it at your own risk.

## What it is built from

Hearth OS is built on [LineageOS](https://lineageos.org) 24.0 (Android 17), which is licensed
under the Apache License 2.0 and includes components under other open source licences; their
source is in the [LineageOS repositories](https://github.com/LineageOS). The Hearth launcher,
Weather and Notes apps included in the builds are original work and are not open source.
