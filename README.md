# Battle Pass earn-moment prototype · Tiers 51–60

Open `index.html` in any browser. There's no build step and nothing to install.

The page is the Tier 51–60 reward track from the Figma frame. It implements the
"Battle Pass earn-moment specification, Tiers 51-60".

Use the **Prototype** bar under the track to:
- switch between **Free User** and **Pass Owner** (switching resets the track to Level 50)
- **Earn Tier N**, or earn 3 tiers at once to test banner stacking and the "+N more" counter
- turn **Sound** and **Reduce motion** on or off

The cue log in that bar lists each cue that fired.

## Playtest failure points and how the prototype closes them

This table maps each failure point in Priya Ramanathan's playtest notes (*Earn-Moment Playtest Notes: Missed Premium Rewards*) to the behaviour that answers it. Line numbers point into `index.html`. To test, use the **Prototype** bar under the track.

| Failure point (sessions) | What the prototype does | Where in `index.html` | How to test it in the Prototype bar |
|---|---|---|---|
| **FP1** Premium cards look like free cards (PT-2026-12, 20, 22) | A Free earn changes only the Free card. The Premium card on the same tier keeps its lock icon and nothing else: no glow, pill or animation. Earned Premium cards get a gold glow and a gold corner star. Earned Free cards get a blue glow and no star. | `earnNext()` at line 686 (Premium is earned only for a Pass Owner, line 695); locked card at line 504; corner star at line 497; earned glows at lines 140–143 | Pick **Free User**, then **Earn Tier 51**. The Free card shows Claim and the Premium card under it stays locked. Switch to **Pass Owner** and earn again: the Premium card turns gold with a star, and the Free card turns blue with no star. |
| **FP2** Nothing signals the paid track on earn (PT-2026-03, 04, 07, 12, 14, 20, 22) | Premium banners get a gold border on a violet panel, a gold "Premium Battlepass" label with a star, a 0.4 s pop, two gold screen-edge pulses and a 3 s glow loop. They also play a 1.1 s rising chime and two haptic pulses. Free banners get a blue bar, a 0.35 s slide, a 0.3 s tick and no haptics. The edge pulse and haptics still work with the sound off. Banners have no timer, and scrolling the track never dismisses them. | Cues in `fireCues()` at line 584 (edge pulse line 590, `playPremium()` line 554, `haptics()` line 568, `playFree()` line 548); banner animations at lines 203–209; edge pulse at line 294; scroll handler at line 759 only updates the arrows; `dismiss()` at line 677 runs only from Claim, View, the banner body, X or Esc | Pick **Pass Owner**, then **Earn Tier 51**: you see the gold pop and edge pulse and hear the chime. Turn **Sound** off and earn again: the edge pulse and gold label still show. Scroll the track with the arrows: the banners stay until you press Claim, View or X. |
| **FP3** Buyers cannot name the premium items they unlocked (PT-2026-03, 04, 14, 15, 18) | Line 1 of every banner names the reward, its tier and its rarity, next to a thumbnail of the reward's card. Line 2 says "Premium Battlepass", so the player knows the item came with the pass. At most two banners show at once, and a "+N more" counter queues the rest, so no earn is skipped. Names come from the Store Display Name column. Tier 57 uses the fallback "Premium Reward", never "TBD" or "Pending". | Banner markup at lines 607–612; track labels at line 411; two-banner limit at line 648; "+N more" at line 671; display names at lines 381–405 | Pick **Pass Owner**, then **Earn 3 tiers**. The Tier 51 Premium and Free banners show with "+4 more" under them. Press X on each banner in turn: every earned reward appears by name. Keep earning to reach Tier 57 and check its fallback name. |
| **FP4** Labels and icons get cut off on TV (PT-2026-09) | Banners sit top centre, 8% from the top and 56% of the screen wide, inside the 90% title-safe area (96 px side margins at 1920 wide). Nothing is anchored to a corner. The reward name is 44 px and the label and buttons are 32 px at 1080p, never below 28 px for the name. The close button is 56 px. On narrow windows, View and Claim wrap below the label instead of clipping. | `#banners` position and width at lines 182–183; type sizes at lines 191–192; close button at line 260 | Open the page at 1920×1080 (or full screen), pick **Pass Owner**, then **Earn Tier 51**: the banners sit centred, well inside the edges. Narrow the window: the text shrinks and the buttons wrap, but nothing is cut off. |

Line numbers match the current `index.html`. If the file changes, search for the function or selector named in the table.
