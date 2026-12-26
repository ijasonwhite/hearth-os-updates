# Hearth OS updates

The update feed for Hearth OS, a fork of LineageOS for the Amazon Fire Max 11 (`sunstone`).

There is no source code here. This repository only tells a tablet running Hearth OS which
build is the newest and where to download it:

- `sunstone.json` is the list the tablet's updater reads.
- The builds themselves are attached to this repository's Releases.

A tablet only installs a build signed with the Hearth OS key, so nothing published here can
be installed on a stock tablet, and nothing else can be installed over Hearth OS from here.

Hearth OS is built on [LineageOS](https://lineageos.org), which is licensed under the Apache
License 2.0 and includes components under other open source licences.
