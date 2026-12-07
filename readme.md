# Fizzwidget Rocketbank Mobilier
- by Gazmik Fizzwidget
- http://github.com/fizzwidget/bank

## Introduction

There's a lot of stuff for an adventurer to keep track of these days, huh? Especially when you and your pals really get going with those "warband" timeshare deals. That's where this amazing gadget comes in! 

Legitimately acquired Titan memory crystals remember all the fancy swag you're holding or wearing, or dumping in bank storage, and every kind of moolah you could ever want to count. See it all with refurbished mechagnome holo-projectors (and a salvaged Kaheti shadecaster or two for that sweet purple loot). And when your shift is done and it's time for your warbuddy to clock in, totally safe supersonic rocket boosters zip it right to wherever they are, so they can know all about your haul.

Plus: With spare parts from official bank machinery (certified by the Undermine Cartels, the Stormwind Counting House, and the Silvermoon Treasury), it's easy to use, and easy to keep compatible as those systems change!

## Features

- Remembers what items and money each of your characters has in:
    - bags & equipped inventory
    - bank 
    - guild bank
    - warband bank
    
- Item tooltips show how many of that item you have, and where
    - For crafting reagents with quality levels, counts and summarizes all qualities

- Bank panel to show the cached contents of your (and your alts') bank, bags, gold, etc
    - Search field integrated with base UI bank/bag search, searches across characters
    - Open the bank panel with `/bank`, minimap addon compartment, or key binding
    
- Is neither a conspiracy to embezzle from faction governments nor a rocketway construction scheme to exploit settlers looking for housing

## Version History

### v. 12.1.1 - 2026/12/07

- Updated for WoW Patch 12.1.7:
    - Fixed error on login & resulting empty Rocketbank UI
    - Fixed duplicate (and stale from before WoW 12.1.7) warband bank tabs
- Extra scanning of equipped items to reduce chance of inventory scanning as empty

### v. 12.1 - 2026/10/27

- Updated TOC for WoW Patch 12.1.5
- Fixed issues related to Midnight reagents:
    - Less performance impact from caching reagent quality info (on first login, opening bank, etc)
    - Item tooltips for Midight reagents correctly show other qualities of the same item
- Fixed disappearance of equipped inventory (caused by recording those slots as empty due to reading them too early during login since WoW Patch 12.1)

### v. 12.0 - 2026/03/01

- Initial release
