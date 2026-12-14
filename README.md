# TENGU CRAWLER

A side-view dungeon crawl for the TenguCon 3.0 badge (ESP32-S3). You wake
somewhere deep underground, a tengu in samurai armour with a sword.
Nine floors of coloured doors lie below you, a boss at the bottom of each,
and The Lich waiting at the very end.

## Two ways to play it on the badge

**From the SD card:** copy `tengu_crawler.elf` to the root of the SD card, then
on the badge go to Files -> `tengu_crawler.elf` -> A. That's it. It saves to the
SD card.

**On the badge's main menu:** Tengu Crawler and Tengu Invaders are built into
the Tengu Badge Games firmware, under **Games**. No SD card needed, and it saves
inside the badge. Get it, with the flashing steps (backup first), here:
[github.com/RetroOctopus/tengu-badge-games](https://github.com/RetroOctopus/tengu-badge-games)

**In your browser:** [tengucrawler.retrooctopus.com](https://tengucrawler.retrooctopus.com/), no badge needed.
The browser version also has music and sound effects: a dungeon theme (and one
of its own on the dragon's floor) and a song for every boss, looping for as long
as the fight lasts. The MUSIC and SFX buttons under the screen turn them off.
The badge has no sound.

## Getting started

The first time, the game asks you to pick your buttons (it remembers them).
From there it's walk, jump, swing, block with the sword, smash with its hilt,
and use whatever you find. Smash a foe with the hilt a few times in a row and
it's stunned.

A new adventure begins in the cell where you woke. On the way out, small
notes show you how to jump, block, break free of a web and go through a door.

## The dungeon

Each floor is a string of rooms behind four doors: red, green, yellow and
blue. Clear a room and its doors open. Only one order of doors leads down.
Take the right one and the next room's candles are lit; take a wrong one and
you're in the dark, with no way out but back. Pay attention in the dark rooms:
the dungeon has its own ways of hinting which door you should have taken. And
not every wrong door is a waste of time.

A head hangs over the middle pillar of every room along a floor's path: on
the first floor a skull, then a spider, then a red-eyed skull. When a wrong
door sends you back, it tells you where you are.

Find the last right door and a boss waits behind it. Beat it, and the stairs
lead down. On the last floor, the final door holds a gauntlet of fifty foes
before The Lich himself.

## You're not alone down here

Something else in the dungeon can talk. Watch the wrong rooms, the ceilings
and the doors. What you choose may lead somewhere the Lich never mentions.
Whatever it tells you is remembered for the rest of that adventure, even if
you fall.

## Luna

Before each boss, a girl named Luna waits to trade. She takes your points for
potions, knives, fire flasks, crosses and health, with a fresh stock each
time. She also has a few things you won't find anywhere else: an amulet on the
first floor, and a third relic slot for those who save up. Be kind to her, and
she may have one more thing to offer at the end.

## Relics and emblems

Most bosses leave a relic behind. You wear relics in two slots (Luna sells a
third), and you can swap them in the pause menu's **EQUIPMENT** whenever the
room is clear. Hover over one to read what it does.

Emblems are smaller charms, twelve kinds, worn in four emblem slots of their
own: a longer reach, faster swings, quicker feet, a bigger item bag, thorns,
critical hits, a guard that sometimes takes the blow for you, and more. Some
stack. You earn them by beating the Knight Champion, by beating a floor that
fate made harder, and now and then from the other bosses.

## Floor perks

As each floor begins, fate shows you three perks and spins a roulette between
them. Some help (a longer sword, faster swings, knives that pierce, health
from every few hits) and some make the floor harder (enemies that hit harder,
drops that burst into fire, no items at all, no potions). Whatever it lands on
lasts until that floor's boss falls, and the hard ones pay you in emblems when
it does. Once per game you can turn down what it lands on: three new perks,
and the wheel spins again.

## Bosses

- **The Knight Champion:** a giant black knight with a crimson halberd. Fast
  combos, thrown daggers, and a charge that ends in a blow no guard can stop.
  He has a weak spot on his helmet.
- **The Demon of Flesh:** a melting worm with a three-way mouth and two
  pincers. It rears back before it strikes, rushes along the floor, leaps and
  pounds out fire, and breathes a stream of flame that follows you. As he
  weakens, smaller copies of him split off his body to fight beside him.
- **The Goblin Champion:** a goblin as big as you, with a greatsword longer
  than yours, fought in an arena packed with goblins who won't stay in their
  seats. Rolls, X-slashes and a sliding thrust, and he learns your tricks.
- **The Wizard:** a black robe and a long staff. Soul bullets, a beam you'll
  want two jumps for, a hex that binds you to the floor, and he doesn't care
  for things thrown at him.
- **The Giant Spider:** a leg-charge jab, poison that pools on the floor, webs
  aimed where you're going, and a shadow that follows you from the dark above
  before it drops.
- **The Blood Raven:** a crow-tengu warrior with a bird's skull for a face
  and a naginata. Thrusts and slicing combos, a guard that turns your blade,
  crow wings that carry her out of reach or up into a falling slam, birds
  from her stitched belly, poison smoke from her beak, and from high above,
  beams and blood daggers rain down.
- **Azhurak, the Four-Headed Dragon:** poison, fire, magic and lightning, one
  head for each. Breaths, a sweeping claw and bites when you get too close,
  and from the sky, a lightning storm.
- **The Dark Mage:** three kinds of bullet, spots that bind you, a beam that
  hunts you from above, and he doesn't always come back as one. Nor does he
  always stay down.
- **The Lich:** the last of them. Fireballs, green circles that burst under
  your feet, the dead raised to fight for him, and a staff slam whose
  aftershocks follow. When he's hurt, he climbs to the ceiling and sends his
  servants down.

Every boss you beat heals you to full.

## Hearts and lives

You start with 4 hearts. Every boss you beat adds half a heart to your bar, up
to 8, and one relic adds a whole heart more. A potion heals 3 hearts at the
start, growing to 5 as your bar grows; if your bag is already full of them,
touching another gives half a heart instead.

You start with a spare life and earn another from every second boss. Lose a
life and you go back to the start of the floor, or to Luna's room by the boss
door if you'd already cleared it; lose the last one and the dungeon keeps you.
The game saves as each floor begins and in Luna's room, so you can stop and
continue later. It saves your buttons, the top 5 scores and your adventure:

- **SD card version:** in `TKNIGHT.SAV` on the SD card (the name it had when the
  game was Tengu Knight). It runs on the official firmware build 69d9791; on other
  firmware it still runs but doesn't save.
- **Main-menu version (Tengu Badge Games):** inside the badge, where Files never shows it, so it
  survives a reboot or a new SD card. It's a separate save from `TKNIGHT.SAV`,
  so it starts fresh.

## After the ending: NG+

Beat the game and you can keep going: **New Game+** sends you back to the first
floor with your score, relics, emblems, items and lives, and one more relic
slot. The bosses swap floors, they have more health and fight faster, ordinary
enemies have more health and move faster too, and every blow you take lands
one heart harder than before. Each loop adds another heart. Or end the
adventure and put your score on the board.

## Achievements

Six to earn, kept on the badge for good (see ACHIEVEMENTS on the title screen):
beat the Lich, Luna's ending, the true ending, find all 14 items (over any
number of runs), win without using an item, and win without losing a life.

## Related

- [Tengu Badge Games](https://github.com/RetroOctopus/tengu-badge-games): the
  badge firmware with this game and Tengu Invaders on a Games menu.
- [Tengu Invaders](https://github.com/RetroOctopus/tengu-invaders), a
  Space-Invaders-style game for the same badge.

## Credits and license

Game, code, pixel art and music by RetroOctopus ("Will"):
[RetroOctopus.com](https://retrooctopus.com), [github.com/RetroOctopus](https://github.com/RetroOctopus).
The game is MIT licensed. Original code and pixel art; no assets from other games.

Made for the TenguCon 3.0 badge and its official firmware
([github.com/Maka8295/Badge2026](https://github.com/Maka8295/Badge2026)):
hardware by Jonathan Black; firmware by djnn, Claude and Jonathan, licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
