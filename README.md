<p align="center"><img src="images/gramframes-banner.png" alt="Gram Frames"></p>

# Gram Frames

Dark, clean raid and party frames for **WoW Forever**, built from scratch for tanks and healers who want full control without the clutter.

**Version 2.3.13 (beta)** · Interface 16001 · type `/gf` in game

What's new: see the [changelog](CHANGELOG.md).

## Install

1. **[Download GramFrames.zip](https://github.com/jonathanwehman/gramframes/raw/main/GramFrames.zip)**
2. Unzip it into `World of Warcraft\_forever_\Interface\AddOns` so you get an `AddOns\GramFrames` folder.
3. Turn off any other raid frame addon you use.
4. Log in, type `/gf`, turn on Test Mode, drag the frames where you want, and lock them.

## Features

### Party and raid, separately
- Party Frames and Raid Frames each have their own tab, spot on screen, size, colors, buffs and debuffs
- 10, 20 and 40-man each get their own setup and switch automatically
- Party: your 4 groupmates (turn on "Show Me" to add yourself), stacked or side by side, hide when solo
- Raid: groups as columns (or rows), or one combined grid

<p align="center"><img src="images/gramframes-party-card.png" width="600" alt="Party frames"></p>

### Looks
- Dark mode: dark health over light-grey missing health, class-colored names (matches EllesmereUI dark mode if you run it)
- Pick your own health and missing-health colors, or use class colors or a healer health gradient
- Pick a bar texture: Blizzard's, any shared through LibSharedMedia, and EllesmereUI's if you run it
- "Match EllesmereUI": takes the dark-mode grey straight from EllesmereUI so everything matches
- Incoming heals: a see-through green piece on the bar shows heals on the way (yours and other healers'), on by default
- Out of range: the frame fades (or the whole box greys out, your pick), real health kept
- Shows DRINKING when someone eats or drinks
- Blizzard round role icons (tank shield, healer cross, DPS sword), leader icon, raid markers, gold target highlight (pick your own color)
- AFK and OFFLINE show on the frame with how many minutes they've been away
- Color pickers for names, health text, frame border and target box, all on the General page
- First login asks: Modern or Blizzard look (change it later under General → Frame Skin, or `/gf welcome`)

### Click-casting with downranking
- Bind any modifier (up to Ctrl + Alt + Shift) + mouse button to a spell, macro, raid marker, target, assist, focus or menu
- Pick spells from a list of your class spells (heals first), with icons
- Choose **Max rank** or any specific rank for cheaper heals
- Don't want click-casting? Turn it off (Click-Casting → Use Click-Casting)

### Mouseover macros
- One click makes a mouseover macro for each of your class's heals, buffs and cures
- Drop them on your action bars, hover a frame and press the key

### Healer Mana
- Every healer's name and mana % beside your frames
- White when fine, blue when getting low, red when nearly out; works in combat

### Buffs and debuffs
- Your HoTs and buffs top right, debuffs bottom left
- Health bar turns purple (curse), green (poison), blue (magic) or brown (disease) when you can remove it
- Colored edge on debuffs you can dispel, stack counts shown
- Uses Forever's built-in aura display, so it keeps working in dungeons and combat

### Tank tools
- Tank panel with each tank and what they're targeting (own spot for party and raid)
- Aggro alerts: bright red border and label when someone else pulls threat

### Lightweight
Each frame only listens for updates about its own player, and one shared timer handles range checks.

## Commands

| Command | What it does |
| --- | --- |
| `/gf` | Opens the options window |
| `/gf test` | Shows fake frames so you can set up without a group |
| `/gf lock` | Locks or unlocks the frames (the pink drag bar hides when locked) |
| `/gf minimap` | Shows or hides the minimap button |
| `/gf welcome` | Opens the welcome screen to pick Modern or Blizzard look |
| `/gf debug` | Prints what the game reports for each frame (handy for bug reports) |

## Screenshots

![Raid frames](images/gramframes-raid.png)
![Options with live party preview](images/gramframes-party.png)
![Click-casting with downranking and raid markers](images/gramframes-clicks.png)

## Font

Nothing to set up. Gram Frames uses the **Expressway** font if another addon has it (EllesmereUI, ElvUI, or SharedMedia). If not, it uses EllesmereUI's own font when EllesmereUI is installed. Otherwise it uses Arial Narrow. Expressway is a paid font, so it isn't included here.

## Bugs

Install BugSack, then send the error (screenshot is fine) to Jon or open an issue here.

## Thank you

Inspired by **CowClassic** and his clean, minimal UI and addons (Cow's Toolkit, Cow's Summons). He's a huge inspiration for every Gram addon. Catch him on Twitch: [twitch.tv/cowclassic](https://www.twitch.tv/cowclassic)

Big thanks to the authors of Cell, ElvUI, HealBot, EllesmereUI and every other frame addon that showed what great raid frames can be. Gram Frames is its own creation, made with a lot of respect for theirs.

Made by Jon (Grahamaton).
