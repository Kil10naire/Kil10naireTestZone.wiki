## Bugfixes
* General
  * Fixed issue where System Development cost for T3 luxuries was 150 industry instead of 125 industry.
  * Fixed an issue where not all Large Weapon Slots had a Module Multiplier of x2
  * Fixed an issue where Dictatorship’s innate doubling of Senator Skills from was not working properly
* Horatio
  * Fixed an issue where the Horatio Quest Curio was searchable with less than the required 10,000 Dust.
* Hissho
  * Fixed an issue where the Hissho T3 Religious and Militarist Laws were using Vanilla values
* Unfallen
  * Fixed an issue with Unfallen’s Balanced Start where the Guardian was not spawning correctly
* United Empire
  * Fixed a Vanilla issue with United Empire’s Upgraded Attackers where they would not properly fill their manpower on the turn they were created
* Vodyani
  * Fixed an ESG issue where the Vodyani quest could not be completed if Super Weapons were disabled.
 

## General Changes

* General Mechanics
  * Removed the Empire Score Value from the Diplomatic Pressure Calculation
    * This was done as Empire Score is not truly indicative of relative Empire Power, and a stronger Empire having negative diplomatic pressure against a weaker one due to how the Score was calculated did not make much sense.
  * On Normal Speed, the universal quest “Seek the Unique” was changed from starting on turn 19 to starting on turn 10. 
  * While a system is actively under siege, the size of its Influence Radius is greatly reduced

### General Balance Changes
  * Buffed Generic Hero Capstone from +1 Deposit Value to +2 Deposit Value
  * Moved the +5 movement speed module from T4 Science Technology “N-Dimensional Topology” to the T5 Science Stage Unlock to keep it consistent with all other T3-T5 stage unlocks.
    * For Vodyani, moved the Empire Upgrade “+2 Movement Speed on Ships” to the T4 Science Technology “Adaptive Habitats”
  * Added an Enhanced Chain Gang constructible that sacrifices 600 Food to grant 600 Manpower
  * Moved Antimatter Cost from T4 Economy Building “Careful Sweeping” (T4 Economy Tech “Quantized Economics) to T4 Economy Building “Adaptive Taxation” (T4 Economy Tech “Optimized Logistics”
  * Reduced Adamantium Cost of T4 Science Building “Farsighted Crops” from 10 to 5
  * Added Antimatter Cost of 5 to T4 Science Building “Punctuated Evolution Foundation” (much to Kil10naire’s dismay)
  * Nerfed T4 Empire Support Module “Antimatter Lock-On” effect to “8% Damage Bonus per target CP on Flotilla”, and it now only stacks ONCE per Flotilla
### Dictatorship Changes
* Buffed Religious T0 “Righteous Fury” from “+15% Experience Per Turn on Heroes” to “+15% Experience on Heroes”
* Buffed Dictatorship Innate Government Trait from “+25% Experience Per Turn on Heroes” to “+25% Experience on Heroes”
* Buffed “The Joy Initiative” Counselor Capstone Perk from 100% Happiness to 120% Happiness
  * This was done so Dictatorships could make better use of the “We Can Do It Law” (Grants bonus FIDSI for each approval point above 100%)
### Trading Company Changes
* Moved Trading Companies and Subsidiaries from T3 Economy Tech “Commercial Frameworks” to T2 Economy Tech “Astrofinance”
* Reduced Industry Cost of T3 Economy Building “Solar Security Operations Base” to 560 Industry
* Added a few additional Empire Improvements on various Economy Technologies
  * T3 Economy Diplomacy “Mutual Agreements” that allows for proposing Science and Trade Agreements, added to T3 Economy Technology “Commercial Frameworks”
  * T4 Economy Empire Improvement “Dust Memory Tracing” that grants +50% Trace Speed on Trading Company HQ, and +15% Trace Speed on Subsidiary added to 
  * T4 Economy Technology “Galactic Security Charter”
  * T4 Economy Empire Improvement “Statistical Logistics Improvement” that grants +100% Food and Industry from Trade Routes on system, and -30% cost on 
  * Trade Company Improvements (ships and efficiency) added to T4 Economy Technology “Galactic Security Charter”
  * T4 Economy Diplomacy “Strongarm Economics” that grants the ability to enforce Science and Trade Agreements as long as Pacifists are the leading party in the Senate, added to T4 Economy Technology “Galactic Security Charter”
### Anti-Carrier Rushing
* Increased base Carrier Hull Industry Cost to 1,000 Industry
  * Strategic Cost remains unchanged
* T0 Scientist Law now has a 30% premium to research techs from tiers not currently unlocked
* Eliminated science cost increase penalty for researching techs within a tier beyond what was needed to unlock the next tier
  * Increased tech costs on average to offset the above change
    * Full Changes if you are interested: ![](https://cdn.discordapp.com/attachments/198510428307849216/1005615921907384400/new_esg_tech_costs.png)


### Victory Rushing Balance Changes
* Doubled the amount of dust required for an Economy Victory from 1.5 Million to 3 Million
* Reduced the Effectiveness of the Industry to Dust/Science Conversion Infinite System Improvements
* Reduced “Planet Cracker Laboratory” and “Public 3D Printing” conversion from 50% to 33%
* Reduced “Urgent AI Research” and “Emergency Labor Policy” conversion from 75% to 66%
    * Faction Specific Industry to Dust/Science Conversion Infinite System Improvements unaffected

## Additional Mod Integration
* Integrated AI Changes from the “Better AI Empires Mod” (Full Details in the original mod’s description)
 [Original Mod's Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2602129157 )


## Major Faction Changes
Cravers
Increased Craver T4 Science Behemoth Module “Craver Terraformation” Science per Depletion Point from 0.5 to 1.0

### Hissho
* Quest has been reworked and rebalanced as follows:
  * Chapter 1.1 Religious Goal changed from “Assimilate a Minor” to “Become Cordial with a minor”
  * Chapter 1.2 Religious Reward changed from Gouge of Tonatsi Behemoth Module to the building that grants 40 Influence on system
  * Chapter 2 Religious Reward changed from the building that grants 40 Influence on system to a flat 250 Influence reward
  * Chapter 3.2 Religious Goal changed from “Have 3 Hot Planets” to “Search a curio with 5k dust”
  * Chapter 3.2 Religious Reward changed from 5 Kei to Gouge of Tonatsi Behemoth Module
  * Chapter 1.2 Militarist Goal changed from “Conquer 1 system” to “Conquer or Raze 1 system”
  * Chapter 1.2 Militarist Reward changed from the T4-ish beams to the 50 mp cap/pop building
  * Chapter 2 Militarist Goal changed from “Win 3 Battles with a Behemoth” to “Win 6 Battles”
  * Chapter 2 Militarist Reward changed from the 50 MP cap/pop building to a Weapon Module Relative to T4 Beams
  * Chapter 3.2 Militarist Reward changed from 5 Keii to Gouge of Tonatsi Behemoth Module
  * ![](https://cdn.discordapp.com/attachments/198510428307849216/1005615898897428621/Hissho_Quest_Change_Picture.png)
* Removed the strategic cost from Hissho’s unique version of T4 Economy Building “Xhiyun Cartel” to keep it in line with the versions from other factions
* Removed Strat Cost from T2 Empire Building “Colonial Rights” to keep it in line with the versions from other factions
* Effect Changed to: “+5 Influence per System Level” 
* Faction Pact bonus changed to “+1% Garrison Capacity per turn, scaling up to +30%”

### Riftborn
* Changed the Ash planet in Riftborn’s Balanced Start home system to a Desert planet.

### Unfallen
* Nerfed the Science per Collection Bonus from the Scientists Questline from 10+1% Science per Collection Bonus to 5+1% Science per Collection Bonus
### Vaulters
* Reduced damage of Vaulter’s Military Quest Reward “Hellraiser Torpedoes” to be more in line with other modules of a similar tier (50% reduction)
* Faction Pact bonus changed to “+1% Garrison Capacity per turn, scaling up to +30%”




## Minor Faction Changes
* Kalmut 
  * Changed their innate bonus to +2 Industry and +1 Bandwidth 



