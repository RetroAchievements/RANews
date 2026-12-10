---
issue: 2026-11
order: 202611-12
layout: article
author: RANews
title: Community News
toc: true
---

## Recomps and decomps Integration with RetroAchievements

Over the last few months, we've seen a lot of questions and confusion about whether recomps/decomps are allowed on RetroAchievements. To clear things up: developers are welcome to integrate with existing RA sets in casual mode starting today, with no approval process whatsoever required.

If you're a recomp/decomp developer interested in adding RA support to your project, here's all we ask:
- **Casual mode only**. Please do not submit hardcore unlocks.
- Use our existing set for the original game as-is.
- Send a clear, unique, and identifiable User-Agent header in your network requests with the following format:

```
Shipwright/9.3.1 (Windows 11)
```

We're still working through what we'll do for hardcore mode, and we'll share more details on that when we're ready. We have no ETA on hardcore mode support - our policy is currently evolving on this. If you'd like to speculatively prepare for hardcore support, our compliance doc can be found [here](https://docs.retroachievements.org/general/hardcore-compliance-requirements.html).

In the meantime, if you're building a recomp/decomp and want to add casual mode support for RetroAchievements, go for it. We look forward to seeing what you come up with!

## Devember 2026

Devember is an annual event for both devs AND players where the community bands together to get through the outstanding tickets for inactive developers that have built up. This helps to improve overall site quality and make earning achievements a better experience for everyone, and those who take part also get an event badge, how's that for rewards!

We especially need the help of players to clear these tickets. Remember, save states CAN be created in hardcore mode! If you are playing a game, see if there are any achievements with tickets and grab a save state before it unlocks. This is a huge help in resolving the tickets.

We currently have well over 4,000 tickets on achievements with inactive developers to work on, and quite a few novel things to do in this edition. Most of these additions are there to reward users putting in the effort to improve long term maintainability of sets, through building Save Stage Packages (which can be built by anyone), and through refactoring old sets up to robust standards.

The event lasts through January 15th, more details can be found [here](https://retroachievements.org/forums/topic/38407).

# Playtest Team Updates

The Playtester team has a new team lead! Welcome {% rauser Cnat %} who has taken over. After discussing it with the former lead {% rauser TimeCrush %}, who has decided to step down, {% rauser Cnat %} will now be the contact point for anything related to Playtesting, and will also look into how to improve the process further. We would like to extend our gratitude to {% rauser TimeCrush %}, who has been leading the team for years and has brought the team to new heights during his time. Thank you for all the hard work!

## Developer Compliance

### Set Updates

| Set                            | Achievement                                                              | Description                                                                                                                                                                                 | Update                                                        |
| ------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| {% ragamepic 1580, 049930, %}  | {% raachpic 27293, 27766, Top Secret Information %}                      | Watch the introduction                                                                                                                                                                      | Demoted for Unwelcome Concept: Zero Effort Without Purpose    |
| {% ragamepic 10263, 040160, %} | {% raachpic 51095, 52469, Paddle Pacifist %}                             | Complete the "Paddle Battle" Mini-Game without winning or losing any coins.                                                                                                                 | Demoted for Unwelcome Concept: Zero Effort Without Purpose    |
| {% ragamepic 1717, 061329, %}  | {% raachpic 65588, 68859, Break Time at the Halfway Hut %}               | Get a beer and relax a minute before taking on the back nine                                                                                                                                | Demoted for Unwelcome Concept: Zero Effort Without Purpose    |
| {% ragamepic 11662, 072157, %} | {% raachpic 75104, 80445, Hidden Warp IV %}                              | Find the warp to Gorugo                                                                                                                                                                     | Demoted for Unwelcome Concept: Secret Achievement             |
| {% ragamepic 11662, 072157, %} | {% raachpic 75105, 80445, Hidden Warp V %}                               | Find the warp to Kabuki                                                                                                                                                                     | Demoted for Unwelcome Concept: Secret Achievement             |
| {% ragamepic 10835, 144955, %} | {% raachpic 84128, 91432, New Horizons await you in the Distance %}      | Play 3 Hours in a single Session.                                                                                                                                                           | Demoted for Unwelcome Concept: Zero Effort Without Purpose    |
| {% ragamepic 11371, 047338, %} | {% raachpic 142439, 156333, 99 of 1 Item %}                              | Have 99 items in your first inventory slot                                                                                                                                                  | Demoted for Unwelcome Concept: Pointless Excessive Grinding   |
| {% ragamepic 14646, 064262, %} | {% raachpic 212658, 235278, True Mastery %}                              | Win 7 rounds with the opponent never scoring more than 1 goal per match ( 1P Hard settings)                                                                                                 | Demoted for Unwelcome Concept: Requires Complete Perfection   |
| {% ragamepic 19175, 114462, %} | {% raachpic 271107, 246820, All Full %}                                  | Have 9 keys, 9 potions, and 99999 gold at the same time.                                                                                                                                    | Demoted for Unwelcome Concept: Pointless Excessive Grinding   |
| {% ragamepic 4928, 105968, %}  | {% raachpic 321061, 357571, Ripped Pants Just Wasnt Enough %}            | Have Spongebob lose all His Health                                                                                                                                                          | Demoted for Unwelcome Concept: Playing Poorly Without Purpose |
| {% ragamepic 15626, 115804, %} | {% raachpic 354664, 440592, Endurance: Le Mans 1000 Km %}                | Win a 74 lap race on Circuit de la Sarthe 2005 (S Rank only)                                                                                                                                | Demoted for Unwelcome Concept: Pointless Excessive Grinding   |
| {% ragamepic 27462, 117166, %} | {% raachpic 490648, 715359, Unit Conversion Is Real 2401 %}              | Join the other Mario on a wondrous journey through the Unit Converter mode, Official Home of Not Speaking Metric™.                                                                          | Demoted for Unwelcome Concept: Zero Effort Without Purpose    |
| {% ragamepic 27462, 117166, %} | {% raachpic 492444, 715360, The More You Know, the Stronger You'll Be %} | Luigi's Cheat Sheet I - Convert 342.15 degrees Kelvin to degrees Celsius in Unit Converter mode.                                                                                            | Demoted for Unwelcome Concept: Zero Effort Without Purpose    |
| {% ragamepic 27462, 117166, %} | {% raachpic 492445, 715361, Break My Chains, Set Me Free %}              | Luigi's Cheat Sheet II - Convert 133.2 grams to carats in Unit Converter mode.                                                                                                              | Demoted for Unwelcome Concept: Zero Effort Without Purpose    |
| {% ragamepic 27462, 117166, %} | {% raachpic 492446, 715362, Failing Teachers Since '83 %}                | Luigi's Cheat Sheet III - Convert 2,735.6 cat years to hamster years in Unit Converter mode.                                                                                                | Demoted for Unwelcome Concept: Zero Effort Without Purpose    |
| {% ragamepic 27462, 117166, %} | {% raachpic 492447, 715363, The Memes Are Old, but So Are We %}          | Help Mario and Luigi *remember* their true passion in either mode. Hint: They may be the only REAL reason they set out to save the Princess. What are they that make her so interesting...? | Demoted for Unwelcome Concept: Zero Effort Without Purpose    |

## Site Updates

### RAWeb 2026.11.27

**New Features**
- The notifications icon has been changed to an envelope (this is more honest about what it does). Clicking it now opens your inbox.
- The reset progress confirm dialog for an achievement will now warn you if resetting the achievement will also wipe one of your badges.

**Bug Fixes**
- Active Players on the home page now shows the right Rich Presence text for players with two or more games open (eg: Poring Clicker).
- If you've opted out of subsets everywhere, loading a subset's hash now also loads the base game's achievements.

**Highlights for Developers**
- Ticket lists now support grouping: [All tickets example](https://retroachievements.org/tickets?group=game) - [GBA tickets example](https://retroachievements.org/tickets?group=game&filter%5Bsystem%5D=5)
- Dev stats have been adjusted to now factor in ticket claims.
- Editing a demoted achievement that was once published will no longer overwrite its logic version history.
- Promoting a set one achievement at a time no longer awards masteries for the partially-promoted set.
- The close ticket dialog will now suggest close reasons if we think we know ahead-of-time what the reason might be.
- The tickets icon in the navbar is now clickable and opens your tickets inbox.
- Ticket signals no longer say "probably not a bug" when the reporter's hash has no recent unlocks (ie: a translation patch).

[Full release notes](https://github.com/RetroAchievements/RAWeb/releases/tag/2026.11.27)

## Emulator Updates

### RALibretro 1.8.5

It is available from the Downloads page.
Fix issue where Stella core no longer recognizes games.
Fix dimension calculations for vertically rotated arcade games when Preserve Aspect Ratio is on.
No longer default to ROM path for custom save states.

[Full release notes](https://github.com/RetroAchievements/RALibretro/releases/tag/1.8.5)

### RAIntegration 1.5

Adds support for unpromoted leaderboards and array notation in memory notes.
The default font has been updated to Segoe UI and all grids referencing addresses or memory notes now use a fixed-width font.

[Full release notes](https://github.com/RetroAchievements/RAIntegration/releases/tag/RAIntegration.1.5.0)
