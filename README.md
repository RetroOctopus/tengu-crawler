# TENGU CRAWLER

A side-view dungeon crawl for the TenguCon 3.0 badge (ESP32-S3). You wake
somewhere deep underground, a tengu in samurai armour with a sword.
Four floors of coloured doors lie below you, a boss at the bottom of each,
and The Lich waiting at the very end.

## Two ways to play it on the badge

| File | How you get it | Saves to |
|---|---|---|
| `tengu_crawler.elf` | Run it from the SD card. Nothing on the badge changes. | the SD card |
| `tengu_crawler_firmware_update.bin` | Flash it once; **Tengu Crawler** then sits at the bottom of the badge's main menu. No SD card needed. | inside the badge |

### SD card (`tengu_crawler.elf`)

Copy `tengu_crawler.elf` to the root of the SD card, then on the badge go to
Files -> `tengu_crawler.elf` -> A. That's it.

### On the main menu (`tengu_crawler_firmware_update.bin`)

This is the official TenguCon 3.0 badge firmware with Tengu Crawler added at the
bottom of the main menu. Everything else is unchanged: chat, IR blaster, nametag,
badge swap, LEDs, Phrack, Matrix, Files, Wi-Fi, sponsors and the scavenger hunt.
The update replaces only the firmware, so your nametag, chat settings, saved IR
codes and hunt progress stay as they are.

Tested on one badge (mine) so far. Flashing is at your own risk; step 1 is a
backup so you can always go back.

You need esptool (`pip install esptool`) and a USB-C cable. Find the badge's port:
`COM3` or similar on Windows (Device Manager, Ports), `/dev/ttyACM0` on Linux,
`/dev/cu.usbmodem...` on macOS. Keep the badge switched on and **don't press its
buttons while esptool is working**. If the badge isn't found: hold BOOT, tap
RESET, release BOOT, and try again.

1. **Back up your badge** (the whole 16 MB flash, a few minutes):

   ```
   esptool --chip esp32s3 -p PORT read-flash 0 ALL my-badge-backup.bin
   ```

   If it stops with "Packet content transfer stopped", add `--no-stub` after
   `-p PORT` (slower, but reliable).

2. **Flash the update:**

   ```
   esptool --chip esp32s3 -p PORT write-flash 0x10000 tengu_crawler_firmware_update.bin
   ```

   esptool checks what it wrote ("Hash of data verified"). Tap RESET, and
   Tengu Crawler is at the bottom of the main menu.

3. **To undo,** write your backup back:

   ```
   esptool --chip esp32s3 -p PORT write-flash 0x0 my-badge-backup.bin
   ```

   or flash the official `release/badge2026.bin` from
   [github.com/Maka8295/Badge2026](https://github.com/Maka8295/Badge2026)
   (a full image: it resets your settings).

`tengu_crawler_firmware_full.bin` is the whole flash image, only for a badge
that was erased or is running other firmware. It resets the badge's settings and
is written at `0x0` instead. Most people want the update.

## Getting started

The first time, the game asks you to pick your buttons (it remembers them).
From there it's walk, jump, swing, block with the sword, smash with its hilt,
and use whatever you find.

## The dungeon

Each floor is a string of rooms behind four doors: red, green, yellow and
blue. Clear a room and its doors open. Only one order of doors leads down.
Take the right one and the next room's candles are lit; take a wrong one and
you're in the dark, with no way out but back. Pay attention in the dark rooms:
the dungeon has its own ways of hinting which door you should have taken. And
not every wrong door is a waste of time.

Find the last right door and a boss waits behind it. Beat it, and the stairs
lead down. On the last floor, the final door holds a gauntlet of fifty foes
before The Lich himself.

## You're not alone down here

Something else in the dungeon can talk. Watch the wrong rooms, the ceilings
and the doors. What you choose may lead somewhere the Lich never mentions.

## Luna

Before each boss, a girl named Luna waits to trade. She takes your points for
potions, knives, fire flasks, crosses and health, with a fresh stock each
time. She also has a few things you won't find anywhere else: an amulet on the
first floor and a tengu's feather fan, the hauchiwa, on the second. Be kind to
her, and she may have one more thing to offer at the end.

## Floor perks

As each floor begins, fate shows you three perks and spins a roulette between
them. Some help (a longer sword, faster swings, knives that pierce, health
from every few hits) and some make the floor harder (enemies that hit harder,
drops that burst into fire, no items at all). Whatever it lands on lasts
until that floor's boss falls.

## Bosses

- **The Knight Champion:** a giant black knight with a crimson halberd. Fast
  combos, thrown daggers, and a charge that ends in a blow no guard can stop.
  He has a weak spot on his helmet.
- **The Demon of Flesh:** a melting worm with a three-way mouth and two
  pincers. It rears back before it strikes, rushes along the floor, leaps and
  pounds out fire, and breathes a stream of flame that follows you. As he
  weakens, smaller copies of him split off his body to fight beside him.
- **The Blood Raven:** a crow-tengu warrior with a bird's skull for a face
  and a naginata. Thrusts and slicing combos, a guard that turns your blade,
  crow wings that carry her out of reach or up into a falling slam, birds
  from her stitched belly, poison smoke from her beak, and from high above,
  beams and blood daggers rain down.
- **The Lich:** fireballs, green circles that burst under your feet, the dead
  raised to fight for him, and a staff slam whose aftershocks follow. When
  he's hurt, he climbs to the ceiling and sends his servants down.

Each of the first three leaves something behind that makes you stronger.

## Hearts and lives

You start with 3 hearts. Every boss you beat adds half a heart to your bar, the
Raven's skull adds a whole one, and the bar tops out at 6. Potions heal; if your
bag is already full of them, touching another gives half a heart instead.

You start with a spare life and earn another for every boss. Lose a life and
you go back to the start of the floor; lose the last one and the dungeon
keeps you. The game saves as each floor begins, so you can stop and continue
later. It saves your buttons, the top 5 scores and your adventure:

- **SD card version:** in `TKNIGHT.SAV` on the SD card (the name it had when the
  game was Tengu Knight). It runs on the official firmware build 69d9791; on other
  firmware it still runs but doesn't save.
- **Main-menu version:** inside the badge, where Files never shows it, so it
  survives a reboot or a new SD card. It's a separate save from `TKNIGHT.SAV`,
  so it starts fresh.

## After the ending: NG+

Beat the game and you can keep going: **New Game+** sends you back to the first
floor with your score, relics, items and lives, and every blow you take lands one
heart harder than before. Each loop adds another heart. Or end the adventure and
put your score on the board.

## Achievements

Six to earn, kept on the badge for good (see ACHIEVEMENTS on the title screen):
beat the Lich, Luna's ending, the true ending, find all 13 items (over any number
of runs), win without using an item, and win without losing a life.

## Source

The source, build scripts and firmware changes are at
[github.com/RetroOctopus/tengu-knight](https://github.com/RetroOctopus/tengu-knight).

## Related

- [Tengu Invaders](https://github.com/RetroOctopus/tengu-invaders), a
  Space-Invaders-style game for the same badge.

## Credits and license

Game, code and pixel art by RetroOctopus ("Will"):
[RetroOctopus.com](https://retrooctopus.com), [github.com/RetroOctopus](https://github.com/RetroOctopus).
The game is MIT licensed. Original code and pixel art; no assets from other games.

The firmware is based on the official TenguCon 3.0 badge firmware, build 69d9791
([github.com/Maka8295/Badge2026](https://github.com/Maka8295/Badge2026)): hardware
by Jonathan Black; firmware by djnn, Claude and Jonathan. Licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); the modified firmware is
shared under the same license.
