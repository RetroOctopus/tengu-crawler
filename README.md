# Tengu Crawler

A dungeon action game I made for the TenguCon 3.0 badge (ESP32-S3). You're a
tengu in samurai armour who wakes up deep underground with nothing but a sword.
Below you are nine floors of coloured doors, a boss at the bottom of each one,
and the Lich waiting at the very end.

You can play it in your browser at
**[tengucrawler.retrooctopus.com](https://tengucrawler.retrooctopus.com/)**
with a keyboard or a controller. The browser version has my music and sound
effects too, and every boss has its own song. The badge doesn't have a
speaker, so it's silent there.

## Putting it on your badge

The easy way: copy `tengu_crawler.elf` to the root of the SD card, then go to
Files, pick `tengu_crawler.elf` and press A. It saves to the SD card as
`TKNIGHT.SAV` (the game used to be called Tengu Knight). Saving needs the
official firmware, build 69d9791. On other firmware it still runs, it just
won't save.

If you'd rather have it on the main menu, it's built into my
[Tengu Badge Games](https://github.com/RetroOctopus/tengu-badge-games) firmware
along with Tengu Invaders. That version saves inside the badge, separately from
the SD card save, so it starts fresh. Back up your badge before flashing; the
steps are in that repo.

## How it plays

The first time you start, it asks you to pick your buttons and remembers them.
You press each choice twice, so a stray press can't set it. In the browser a
controller works straight away: D-pad or stick to move, A and B going by their
labels, X or Y to jump, L or R to switch items, and minus or plus for the menu.
The keyboard and the controller are set up separately under BUTTONS.

LANGUAGE on the main menu switches the whole game between English and Japanese
(日本語).

After that it's walk, jump, swing, stand still to block, and smash with the
hilt. A few hilt smashes in a row will stun most enemies. A new game starts in
the cell where you woke up, and a few notes on the way out show you the basics.

Every floor is a chain of rooms, each with four doors: red, green, yellow and
blue. Clear the room and the doors open, but only one of them leads on. Pick
right and the next room's candles are lit. Pick wrong and you're in the dark,
and the only way out is back to the floor's first room. The dark rooms drop
hints about which door you should've taken, and some wrong doors are worth the
detour. The DOORS row at the top of the screen keeps the right doors you've
found on the floor, so a wrong turn doesn't make you forget them. The head
hanging over the middle pillar tells you where you are on the floor.

At the end of the right path there's a boss. Beat it and you heal to full and
head downstairs. The last floor has a gauntlet of fifty enemies before the
Lich himself.

Something else down there can talk, too. Keep an eye on the wrong rooms, the
ceilings and the doors. What you choose might lead somewhere the Lich never
mentions, and it remembers for the rest of that run, even if you die.

### Luna

Before every boss, Luna sets up shop. She trades your points for potions,
knives, fire flasks, crosses and health, with fresh stock each time, and she
has a few things nobody else sells, like the amulet on the first floor and a
third relic slot if you save up. Be nice to her. She might have one more thing
for you at the end.

### Relics, emblems and fate

Most bosses drop a relic. Nothing goes on by itself: put relics and emblems
on under EQUIPMENT in the pause menu whenever the room's clear. You can wear
two relics (three with Luna's slot). Hover over one to see what it does.

Emblems are smaller charms. There are twelve kinds and four slots for them:
longer reach, faster swings, faster feet, a bigger bag, thorns, crits, a guard
that sometimes eats a hit for you, and so on. Some of them stack. You get them
from the Knight Champion, from beating a floor that fate made harder, and now
and then from the other bosses.

At the start of each floor, fate spins a wheel between three perks. Some help
(a longer sword, knives that pierce, health back every few hits) and some make
the floor harder (enemies hit harder, no items, no potions). It lasts until
that floor's boss is dead, and the hard ones pay out emblems when it is. You
get one reroll per game.

### Bosses

- **Knight Champion:** a giant black knight with a crimson halberd. Fast
  combos, thrown daggers, and a charge you can't block. Go for the helmet.
- **Demon of Flesh:** a melting worm with a three-way mouth. It lunges, leaps,
  pounds out fire and breathes flame that follows you, and when it's hurt,
  smaller copies split off and join in.
- **Goblin Champion:** fought in an arena full of goblins who won't stay in
  their seats. Rolls, X-slashes, a sliding thrust, a lunge from the walls, and
  he learns your tricks. Hurt him badly and he'll kneel for a rage potion.
- **The Wizard:** soul bullets, a beam you'll want two jumps for, and a hex
  that pins you to the floor. He really doesn't like things being thrown at
  him, and halfway through he hides in an orb that turns your blows back on
  you.
- **Giant Spider:** poison that pools on the floor, webs aimed where you're
  going, and a shadow on the ceiling right before it drops on you. Its brood
  comes down with it, some of them a lot bigger than the rest.
- **Blood Raven:** a crow-tengu with a bird skull for a face and a naginata.
  She guards, flies out of reach, slams down from above, spits poison smoke
  and rains blood daggers.
- **Azhurak:** a four-headed dragon (poison, fire, magic and lightning). Breath
  attacks, claws and bites up close, and a lightning storm from the sky.
- **The Dark Mage:** bullets, binding spots and a beam that hunts you from
  above. He doesn't always come back as one, and he doesn't always stay down.
- **The Lich:** fireballs, green circles that burst under your feet, the dead
  raised to fight for him, and a staff slam with aftershocks. Hurt him enough
  and he goes up to the ceiling and sends his servants down.

### Hearts, lives and saving

You start with 4 hearts and get half a heart for every boss, up to 8, and one
relic gives you another whole heart. Potions heal 3 hearts early on and up to 5
later. If your bag's already full of them, picking up another gives you half a
heart instead.

You start with a spare life and get another every second boss. Die and you go
back to the start of the floor, or to Luna's room if you'd already cleared it.
Run out of lives and that's it. The game saves at the start of each floor and
in Luna's room, so you can quit and pick it up later. It also keeps your
buttons and the top 5 scores.

### NG+

Beat the game and you can go again with everything you've got, plus one more
relic slot. The bosses swap floors and get tougher and faster, normal enemies
get more health and speed with up to six on screen at once, and every hit you
take does an extra heart per loop. In NG+ fate only deals challenges: slow
swing, random relics, two sealed slots, no guard, short blade, swarm, and the
old ones like no potions. Once you've got every emblem, emblem drops turn into
a blue protection heart, a lucky potion or an auxiliary potion instead.

You can also set a quick item in the pause menu, then hold DOWN in a fight to
jump straight to it.

### Achievements

Six of them, saved on the badge for good: beat the Lich, get Luna's ending, get
the true ending, find all 14 items (over as many runs as you like), win without
using an item, and win without losing a life.

## Also by me

- [Tengu Badge Games](https://github.com/RetroOctopus/tengu-badge-games): the
  badge firmware with this game and Tengu Invaders on a Games menu.
- [Tengu Invaders](https://github.com/RetroOctopus/tengu-invaders): a Space
  Invaders-style game for the same badge.

## Credits and license

Made by RetroOctopus ("Will"): [RetroOctopus.com](https://retrooctopus.com),
[github.com/RetroOctopus](https://github.com/RetroOctopus). MIT licensed. All
original, nothing taken from other games. The Japanese text uses the
PixelMplus12 font by the M+ FONTS PROJECT (M+ FONT LICENSE).

Made for the TenguCon 3.0 badge and its official firmware
([github.com/Maka8295/Badge2026](https://github.com/Maka8295/Badge2026)):
hardware by Jonathan Black; firmware by djnn, Claude and Jonathan, licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
