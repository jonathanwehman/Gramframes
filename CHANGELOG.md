# Gram Frames changelog

## 2.3.13
- Settings window: the CowClassic credit no longer draws on top of the Scale slider; it sits to the left of it.

## 2.3.12
- **Big fix: aura icons actually show in real play.** The game's icon buttons start out 0 pixels big, and Gram Frames never sized them, so every debuff, buff and save icon was drawn invisibly. Test mode uses Gram's own icons, which is why it always looked fine. Icons are now sized to your settings.
- If the game blocks the sizing mid-fight (like a /reload in combat), it finishes as soon as combat ends.

## 2.3.11
- `/gf auras` report can't stop halfway anymore: every box line prints, even when the game blocks part of the check.

## 2.3.10
- `/gf auras` now gives a full report on your own Gram frame: the debuff, buff and saves boxes (shown or not, where they sit, how many icons) and any error the game threw while building them. Used to track down debuffs not showing in real play.

## 2.3.9
- When people swap spots in the raid (or you zone in), every frame asks the game to re-read its debuffs and buffs, so a frame never sits on the old person's (or nobody's) debuffs.
- `/gf auras` now also checks debuffs: target someone with a debuff and it tells you how many the game hands Gram Frames, how many are removable, and whether that person's debuff box is up.

## 2.3.8
- **Fix: dispellable debuffs show again.** 2.3.6's new sorting asked the game for details WoW Forever doesn't fill in, so debuffs got dropped. Debuffs are back to the 2.3.5 setup: the ones you can remove come first.
- Those dispellable debuffs now get a border the game colors by type: green poison, purple curse, blue magic, brown disease.

## 2.3.7
- **Ready checks.** When someone starts a ready check, each frame shows a green check (ready), a red X (not ready) or a waiting mark, right in the middle of the frame. It stays up for 8 seconds after the check ends, and anyone who never answered shows as not ready. Turn it off with **Ready Checks** in the frame's look settings.

## 2.3.6
- **Raid debuffs show up.** Boss debuffs from the new raids (Barrow Deeps, Hyjal Summit, Onyxia) now get their own spot first, with a red border, so other debuffs can't push them off the frame.
- **Poison fix.** Each dispel type gets its own spot and its own border color: green poison, purple curse, blue magic, brown disease. Before, they all shared two blue spots, so poison often lost out.
- The game sorts these itself, so they keep working mid-fight in raids where addons can't read debuffs.

## 2.3.5
- Settings menu now credits **CowClassic** (influenced by his UI and addons). Click the line to get his Twitch link (twitch.tv/cowclassic) to copy.

## 2.3.4
- **Fix: small raids show up where your raid frames live.** A raid size you never moved (like a 6-person raid, which uses the 10-man layout) now uses the spot of a raid size you did move, instead of the default spot. Move it once and it keeps its own spot.

## 2.3.3
- `/gt` now opens **Gram Trinkets** (your new trinket bar). Gram Frames is still `/gf` (or `/gramframes`).

## 2.3.2
- **Fix: Blessing of Protection and the other saves now show on the frame.** The gold box was stacking upward from the middle of the frame, so it drew behind the frame above. It now sits on the right side, middle, like the test mode picture.
- `/gf auras` now also lists the buffs on your target (or you) and flags any save Gram Frames doesn't know the spell ID for.

## 2.3.1
- **Weakened Soul / Forbearance fix.** In dungeon and raid fights the game hides most debuffs on players from addons. Gram Frames now also asks the game for the ones it does allow mid-fight: debuffs **you** put on someone (your own Weakened Soul or Forbearance) and debuffs the game flags as important (Forbearance for paladins). Someone else's Weakened Soul still shows whenever the game lets addons see it.
- New `/gf auras` command: prints what the game is letting Gram Frames see for these two debuffs.

## 2.3.0
- **Shields & saves** on every frame. A gold box on the right side shows **Blessing of Protection**, **Divine Shield / Divine Protection** (bubble), **Power Word: Shield**, **Blessing of Freedom** and **Blessing of Sacrifice**, with a timer swipe.
- A red box in the bottom-right corner shows **Forbearance** and **Weakened Soul**, so you know who can't get bubbled/BoP'd or shielded again yet.
- New **Shields & Saves** section on the Party and Raid pages: turn it on or off, hide Forbearance / Weakened Soul, and change the icon size.
- Test mode shows them on a few frames.

## 2.2.18
- Click-casting has a new modifier: **Ctrl + Alt + Shift**. Handy for menus or extra binds while keeping plain left and right click free for heals.

## 2.2.17
- Out of range frames are much lighter: a soft grey wash instead of dark, and the name stays easy to read. Still solid, so the ground doesn't show through.

## 2.2.16
- Out of range frames stay solid now: the bars go darker and the name dims. Before, the whole frame went see-through, so the ground showed through (on grass it looked brown).
- Offline frames are solid too.
- The out-of-range slider is now called **Brightness**.

## 2.2.15
- **Welcome screen**: the first time you log in, pick a look: **Modern** (dark Gram frames) or **Blizzard** (looks like the default raid frames). Shows once; change it later under General → Frame Skin, or type `/gf welcome` to see it again.
- The Gram skin is now called **Modern** in the Frame Skin list.

## 2.2.14
- New **Frame Skin** option on the General page: **Gram** (the dark look, your own colors) or **Blizzard** (Blizzard's raid bar texture, class colors, Friz Quadrata font, name in the top-left like the default raid frames).
- Your own colors, font and texture are kept, so switching back to Gram brings them back.

## 2.2.13
- Click-casting can be turned off: **Click-Casting → Use Click-Casting**. When it's off, left click targets and right click opens the menu.
- New **Mouseover Macros** page: makes a macro for each of your class's heals, buffs and cures that casts on whoever your mouse is over. Click **Make** to put one on your cursor and drop it on an action bar, or **Make All Class Spells** to make them all (then /macro to drag them).
- Choose whether a macro casts on your target when you're not over a frame, and whether macros are saved for this character or your whole account.

## 2.2.12
- **Incoming heals**: a see-through green piece on the health bar shows heals being cast on someone (yours and other healers'), so you can see who's already getting healed.
- New option on the Party and Raid pages under **Heals**: Show Incoming Heals (on by default).
- Test mode shows incoming heals on a couple of frames.

## 2.2.11
- Test mode shows a color key under the frames: purple = Curse, green = Poison, brown = Disease, blue = Magic.

## 2.2.10
- Disease is now a darker brown, so it's easy to tell apart from the debuff icons.
- Test mode shows all three: a cursed (purple), a poisoned (green) and a diseased (brown) frame.
- Main picture shows curse, poison and disease bars, plus healer mana.

## 2.2.9
- When someone has a curse, poison, magic or disease you can remove, their health bar turns that color: **purple** for curse, **green** for poison, blue for magic, brown for disease. The debuff icon still shows.
- New options on the Layout page under Debuffs: **Color Bar (Curse, Poison, Magic)** and **Only Ones I Can Remove** (turn that off to color the bar for every curse/poison, even if you can't cleanse it).
- Test mode shows a cursed (purple) and a poisoned (green) frame.

## 2.2.8
- The font sorts itself out, with no setup: Expressway if another addon has it (EllesmereUI, ElvUI, SharedMedia), otherwise EllesmereUI's font, otherwise Arial Narrow.
- No more chat message or BugSack error about a missing font.

## 2.2.7
- Fixed a BugSack error about Expressway.ttf when the font isn't installed. Gram Frames now uses Expressway from EllesmereUI or ElvUI first, and only checks its own Media\Fonts folder once.

## 2.2.6
- When a tank is **LOSING** aggro, a red glow now pulses around their frame so you can't miss it.
- Main picture: the party row shows AFK too.

## 2.2.5
- Colors, font and bar texture moved to the **General** page. Set them once and they're used by party and raid frames. Your party frame colors carry over.
- My Target Color and My Target Thickness are on the General page too.

## 2.2.4
- The box around the person you have targeted is gold now instead of white. Pick any color and thickness under My Target Color / My Target Thickness.
- Aggro is always bright red: the border and the AGGRO / LOSING / YOU label.
- **AFK** shows on the frame with a minute timer (AFK 3m). **OFFLINE** shows its minutes too (OFFLINE 12m). Turn AFK off under Icons → Show AFK.
- More color pickers: Name Color → Pick a color, Health Text Color, and Border Color.

## 2.2.3
- New screenshots and CurseForge art showing the current look.
- Cleaned up the Role Icon Style labels.

## 2.2.2
- Role icons use Blizzard's round set (shield, cross, sword in a gold ring). The small set is still under Icons → Role Icon Style.
- Healer gradient color stays right for out-of-range players.

## 2.2.1
- Dark mode matches EllesmereUI: dark health over light-grey missing health. With **Match EllesmereUI** on, both colors come straight from EllesmereUI's dark mode.
- New **Health Color** and **Missing Health Color** pickers (turn off Match EllesmereUI to use your own).
- **DRINKING** shows on a frame while that player eats or drinks (Icons → Show Drinking).
- Out of range is a plain fade again, with real health kept. The grey-out box is still an option under Out of Range.

## 2.2.0
- New **Out of Range** section: fade the frame or grey out the whole box, with color and dimming options.
- Raid markers sit inside the frame (so the frame above can't cover them), with a **Raid Marker Size** slider.
- New click-casting action: **Raid Marker**. Bind a click to put a marker on someone (click again to take it off).

## 2.1.8
- Health bars use health percent, which stays right for groupmates at any distance. Fixes far-away players showing an all-red bar.

## 2.1.7
- Health keeps updating for out-of-range players.
- DPS role icons show for everyone (Icons → Hide DPS Icon to turn them off).

## 2.1.6
- `/gf debug` prints what the game reports for each frame (handy for bug reports).

## 2.1.5
- Range fading fixed: far-away players fade, players in another phase fade, offline players get a steady dim look.

## 2.1.4
- **Bar Texture** picker: Blizzard textures, anything shared through LibSharedMedia, and EllesmereUI's textures if you run it.
- **Match EllesmereUI** takes the dark-mode colors from EllesmereUI.
- Texture and color changes apply instantly, even in combat.

## 2.1.3
- Groupmates the game can't see no longer show an all-red bar.

## 2.1.2
- Party frames show your 4 groupmates, not you (Party Frames → Show Me to add yourself).

## 2.1.1
- New wording: Gram Frames is described as its own creation, with a thank-you to the frame addons that inspired it.

## 2.1.0
- Party Frames and Raid Frames are separate tabs, each with its own spot on screen, size, colors, buffs and debuffs. 10, 20 and 40-man each get their own setup.
- Tank panel has its own spot for party and for raid.
- Pick your own bar and background colors in any mode.
- Click-casting: class spell list with icons and a separate Rank dropdown for downranking.
- Healer Mana built in.
- Debuffs use Forever's built-in aura display, so they keep working in dungeons and combat.
- Hide When Solo, Hide Frame Bar, role icon size, rounded switches.
