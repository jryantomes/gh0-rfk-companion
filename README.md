# GH0-RFK Companion for KOTOR I

GH0-RFK is a new companion for Star Wars: Knights of the Old Republic. He is a battered GHO information droid, found on Taris, convinced the galaxy is hiding something from him, and certain he is the only one who has noticed.

He comes with a recruitment quest in Javyar's Cantina, his own questline, a spot on the Ebon Hawk, banter with the crew, comments as you travel, his own voice and lines that change with the ending you choose.

[![The GH0-RFK trailer](trailer.jpg)](https://github.com/jryantomes/gh0-rfk-companion/raw/main/trailer.mp4)

[Download the trailer](https://github.com/jryantomes/gh0-rfk-companion/raw/main/trailer.mp4) (1:43, 9 MB). The full quality version is on the [releases page](https://github.com/jryantomes/gh0-rfk-companion/releases).

This is a test build. It still carries developer debug scripts, and there will be bugs.

## Download

Get `ghorfk-holopatcher.zip` from the [latest release](https://github.com/jryantomes/gh0-rfk-companion/releases). `ghorfk-engine-pack.zip` beside it is optional.

## Install

1. Start from KOTOR I 1.03 (Steam, GOG or disc). If you use the K1 Community Patch, install it first.
2. Unzip `ghorfk-holopatcher.zip`, run `HoloPatcher.exe` from that folder, pick your KOTOR folder and install. Leave the option on "GH0-RFK Companion".
3. Start a new game. Several of the mod's changes live in files a save keeps.

### Sleheyron

If you also use Sleheyron, run HoloPatcher a second time after both mods are installed and choose "Sleheyron compatibility (optional)". It adds his line to the ending ceremony, which Sleheyron's own copy of that scene would otherwise hide. Run it once only. Without Sleheyron it refuses and changes nothing.

### Engine pack (optional, Kotor Patch Manager)

`ghorfk-engine-pack.zip` holds two extras for Kotor Patch Manager: a party slot of his own (Party Roster Limit 32, so he stops sharing Juhani's), and reconditioning your own character at the Ebon Hawk's terminal. Its README.txt explains both. The mod works without it.

## Known issues

* With KMRP installed, the mod's galaxy map file makes KMRP's map draw small. Delete `override\galaxymap.gui` to get KMRP's map back.
* KMRP's party screen has nine places, so with KMRP he cannot get a slot of his own.

## Assets from other games

Own these games before you install:

* **Star Wars: The Old Republic.** GH0-RFK's body is PO-12's model from SWTOR, and some outfits are made from SWTOR's.
* **KOTOR II.** The Due Diligence, the ship in his questline, is built from KOTOR II's Goto's yacht.
* **Halo: Combat Evolved.** An Easter egg aboard the Due Diligence uses models from Halo CE.

These games belong to their owners (Electronic Arts, BioWare, Lucasfilm, Obsidian, Bungie, Microsoft). This is an unofficial, free fan mod, not made or endorsed by any of them.

## Credits

* HoloPatcher by NickHugi and the PyKotor contributors, shipped unmodified under the GNU LGPL 3.0.
* Kotor Patch Manager and Lane's KotOR Script Extender by their authors; the engine pack adds to them and does not change them.
* GH0-RFK's voice was made with ElevenLabs.
* HK-47's banter line is his original recording from KOTOR II.
* The trailer was recorded in the game and uses KOTOR's own music.
