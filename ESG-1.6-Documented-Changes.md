# Version 1.6
## Bugfixes
* Misc Bugfixes
  * Fixed an issue where the T4 Science Technology “Climate Engineering” made you unable to build the T2 Science Planetary Upgrade “Exoscience Stations”
  * Fixed an issue with the Darkmatter Quest reward Carrier Ship being unbuildable due to a GUI error
  * Fixed an issue with the same ship being granted despite not having the Command Points to fit it in a fleet
  * Fixed an issue where Deployment Capacity was not scaling properly with Garrison Capacity
  * Fixed an issue where the Driftbuds Luxury Resource was not having its intended effect when used with System Development
  * Fixed an issue where the Virtual Artifacts Luxury Resource was not having its intended effect when used with System Development
  * Fixed an issue where Dust Inflation applied to buying heroes, but not to selling heroes
  * Fixed an issue where the Seeker Innate Science Per Anomaly Skill was applying twice
  * Fixed issue where System Development cost for T3 luxuries was 150 industry instead of 125 industry.
  * Fixed an issue where not all Large Weapon Slots had a Module Multiplier of x2
  * Fixed an issue where Dictatorship’s innate doubling of Senator Skills from was not working properly
  * Fixed researching Climate Engineering making you unable to build Exoscience Stations
  * Fixed Dark Matter reward Academy Carrier being unbuildable due to a GUI error
  * Fixed bug where Minor Factions run out of quests to give
 
* Building and Constructible Bugfixes
  * Fixed an issue where “Craft Guilds” would be available for construction on systems with no luxury deposits
  * Fixed an issue where certain Faction Specific buildings prevented OTHER Faction Specific Buildings from being constructed (in the case of invasions/influence conversions)
  * Fixed an exploit with “Arcological Administrations” where queuing up multiple simultaneously would alleviate the escalating Influence price
  * Fixed an issue where “Autonomous Administration” was improperly scaling with Galaxy Size
  * Fixed an issue with “Endless Research Park and EndlessWorld” being constructible before reaching T2 Empire
  * Fixed an issue with various inconsistencies with ship role icons
* Minor Faction Bugfixes
  * Fixed an issue where Minor Factions would run out of quests to give, rendering them unable to be assimilated
  * Fixed an issue where the “Happy Days” Assimilation Quest would sometimes require reaching over 100 Happiness
  * Fixed an issue where the Basryxo T3 Collection Law would look for sterile planets system wide instead of empire wide



* Major Faction Bugfixes
  * Hissho
    * Fixed an issue where Hissho’s “Sykagoja Targeting System” would have no effect
    * Fixed an issue where the Hissho T3 Religious and Militarist Laws were using Vanilla values
  * Horatio
    * Fixed an issue where Price of Perfection would not properly scale with Game Speed
    * Fixed an issue where some splices would give conditional bonuses
    * Fixed an issue where the Horatio Quest Curio was searchable with less than the required 10,000 Dust
  * Unfallen
    * Fixed an issue where the Unfallen Hero Capstone was applying Empire Wide instead of Systemwide
    * Fixed an issue where the Quest Reward “Koyasil Kinetics” was considered outdated when compared to “Basic Ultradense Slugs”
    * Fixed a GUI issue where Unfallen could not see the Alliance Empire Improvement
    * Fixed an issue where various steps in the Unfallen Faction Quest would not trigger properly
    * Fixed Unfallen not seeing the alliance empire improvement
    * Fixed an issue with Unfallen’s Balanced Start where the Guardian was not spawning correctly
  * United Empire
    * Fixed an issue where the T4 Military Module “Juggernaut Plating” was listed as an outdated module when compared to T5 plating
    * Fixed an issue where the Sheredyn Quest Population was not using ESG’s population traits
    * Fixed a Vanilla issue with United Empire’s Upgraded Attackers where they would not properly fill their manpower on the turn they were created
  * Umbral Choir
    * Fixed an issue where Umbral Choir using the “Purge” action would permanently enable instant colonization
    * Fixed an issue where the Faction Trait “Ghost Crew” was improperly applying to manpower modules
  * Vaulters
    * Fixed an issue where the safety-net Titanium Deposit would not spawn on planets with a Titanium Deposit already present
    * Fixed a similar issue where the above would also sometimes spawn on Minor Faction systems
    * Fixed an issue where miscellaneous T4 Empire Techs would have the science cost of a T5 Empire Tech
    * Fixed an issue where the Faction Quest Criteria would scale with Behemoth Defensive power instead of Ship Defensive power
  * Vodyani
    * Fixed an issue where the Fanatical Trait was not working properly
    * Fixed an ESG issue where the Vodyani quest could not be completed if Super Weapons were disabled

* Population Bugfixes
  * Fixed an issue where “On Happy” and “On Anomaly” Population Traits were not granted an additional effect when boosted.
  * Fixed an issue where Militarist Population Traits would sporadically not have their effect

* AI Bugfixes
  * Fixed an issue where AI Riftborn would spam Dilation Singularities with no rhyme or reason (they are disabled for AI Riftborn now
  * Fixed an issue where AI Empires would not explore curiosities on higher difficulties
 
 
## General Balance Changes
* Suicide Law (In Game, of course)
  * Added a Concede/Surrender/Give Up button in the form of a law called the “Stay Ahead Act” that kills your Empire and removes you from the game the turn after it is activated.
* Galaxy Generation
  * Increased the number of T2 Luxuries that will Spawn by 50% to reduce hoarding opportunities
  * Added Balanced Galaxy Generation Setting that aims to reduce the volatility of constellations, smoothing out the play experience
  * Balanced Galaxy Generation normalizes the distribution of Luxury and Strategic Resources, as well as removing a significant number of 1-2 planet systems
  * Added Balanced Start Setting that standardizes Home Systems, smoothing out the play experience
    * Due to an intrinsic issue, Balanced Start does not work with Custom Factions as of late

![balanced start systems](https://user-images.githubusercontent.com/97924925/183302662-4b6ed203-2948-410b-9be1-b6928568a256.png)

* New Food Constructible
  * Added a new constructible that allows you to turn excess food into Major Population to help food factions scale properly, and incentivize other factions to dip into food. 
    * Unfortunately the following factions are excluded from this, for various reasons: Cravers (deemed too strong), Umbral Choir (deemed too strong), Hissho (deemed too strong), Riftborn (use Industry for Population) and Vodyani (use Essence for Population)

* Game Speed Scaling 
  * Changed Deposit Value to now scale with game speed (On fast these deposits are doubled)
  * Buffed Anomaly Reduction and Planet Terraformation Industry Costs to scale with Game Speed (approximately halved on Fast)
* Deeds
  * Reduced the cost of the Military Deed “Annihilator Beam” from 1,000 Industry, 10 Antimatter and Adamantian to 300 industry, 2 Antimatter and Adamantian 
  * Reduced the cost of the Military Deed “Impregnable Shielding” from 300 Industry, 5 Antimatter and Adamantian to 80 industry, 2 Antimatter and Adamantian
  * Buffed the values of the above module from 530 Health, 50 Plate Absorption, 600 Shield Absorption, 3,000 Max Shields, and 300 Shield Regeneration per Second to 100 Health, 150 Plate Absorption, 500 Shield Absorption, 4000 Max shields, and 20% Crew Damage Resistance
* Buildings and Constructibles
  * Nerfed T3 Military Building Sim Camps from 0.1 Industry per Garrison Manpower to 0.05 Industry per Garrison Manpower (In accordance with the manpower changes)
  * Added New T4 Military Building “Recursive Militarization” on T4 Military Technology “Universal Aerodynamics” that grants +0.05 Industry per garrison manpower, +40 Garrison Manpower Per Turn, and costs 5 Adamantian
  * Nerfed T4 Economy Building “Smart Tax Collection”from 25% Dust on System to 15% Dust on System
  * Arcological Administration cost formula changed to (1 + Arcological Admins in Empire) * (1 + Arcological Admins on System) * Gamespeed from 2000 * (1 + Arcological Admins in Empire) * Gamespeed
  * Buffed the Weaker variant of Arcological Administration from 3% FIDS to 5% FIDS
  * Buffed T2 Science Building “Magnetic Shield” to also provide +10 Science per Cold Planet on System
  * Buffed Graviton Shield to also grant +2 Science per Population on Cold (+3 Science per Population on Cold for Sophons)
  * Buffed Propaganda to prove a small bonus while anywhere in the build queue
  * Buffed Non-industry conversions (Alms for Essence, Lumeris Dust Conversion, etc.) to work from anywhere in the build queue
  * T2 Empire Building “Academy Embassy” now grants  bonus  Hero XP on Empire
  * Moved Antimatter Cost from T4 Economy Building “Careful Sweeping” (T4 Economy Tech “Quantized Economics) to T4 Economy Building “Adaptive Taxation” (T4 Economy Tech “Optimized Logistics”
  * Reduced Adamantium Cost of T4 Science Building “Farsighted Crops” from 10 to 5
  * Added Antimatter Cost of 5 to T4 Science Building “Punctuated Evolution Foundation” (much to Kil10naire’s dismay)
* Ships and Modules
  * Increased Max Ship Level to 20 (New max Shields and Health bonus from leveling is now +100%)
  * Capped Science Behemoth’s maximum Tech Cost Reduction to 50%
  * Changed %Shield Regeneration Modules to apply Ship-Wide Only. 
  * Changed Flat Shield Regeneration Modules to apply Flotilla-Wide
  * Buffed the Anti-Depletion Point Modules from -2 Depletion Points per Turn to -10 Depletion Points per Turn
  * Buffed T4 Military Module “Blast Effect Battery” by removing the ability for it to be shot down, as that rendered it useless half the time 
  * Buffed Energy Fighters’ damage multiplier against Small/Medium/large ships from +40%/25%/10% to +100%/50%/25%
  * Buffed all fighters damage independent of the above change by around 20-30%
  * Nerfed T4 Empire Support Module “Antimatter Lock-On” effect to “8% Damage Bonus per target CP on Flotilla”, and it now only stacks ONCE per Flotilla


* Ground Combat
  * Changed Stampede Ground Battle Tactic from -50% Deployment Limit to -25% Troop Health/Damage, +50% Offensive Bombardment Damage Taken
  * Changed Protect System Ground Battle Tactic and its variants from +30% Troop Health, -25% Improvement/Population Destruction, to +30% Troop Health, x0.5 Improvement/Population Destruction, and -50% Offensive Bombardment Damage taken
  * Changed Guerilla Ground Battle Tactic and its variants from -25% Troop Health, +30% Deployment Limit, 10% Troop Damage, and +25% Improvement/Population Destruction, to -25% Troop Health, +30% Deployment Limit.
  * Changed Blitz Ground Battle Tactic and its variants from -25% Troop Health, +30% Deployment Limit, 10% Troop Damage, and +25% Improvement/Population Destruction, to -25% Troop Health, +30% Deployment Limit.
  * Added Raid (Offensive) Ground Battle Tactic , intended to deal economic damage: -25% Troop Health and Damage, +2 Maximum Population and Improvements destroyed
  * Added Rally (Defensive) Ground Battle Tactic, allowing you to protect poorly defended systems and deal with small invasions easily: -30% Troop Health, +30% Troop Damage, +1500 Bombardment Damage
  * Changed Preemptive Bombardment Ground Battle Tactic and its variants from 400-800 Damage, to 750 damage (1000 for Nakalim)
  * Added various Military Empire Upgrades that increase Offensive Bombardment Damage to the Military Tech Tree
  * Lowered Per-Troop Civilian Damage in accordance with the manpower changes:
    * Infantry: 0 (No change)
    * Armor: 0.02 -> 0.005
    * Air: 0.03 -> 0.01

* Technologies and Science
  * Removed the T4 Military Tactics Card “Collateral Damage” from the Tech Tree, instead replacing it with T4 Military Tactics Card “Team Spirit”
  * Increased the Maximum Science Stockpile/Rollover by 50 (specifically from Curiosity Rewards)
  * Increased number of T4 Economy and Trade technologies to reach T5, from 3 to 4
  * Moved the +5 movement speed module from T4 Science Technology “N-Dimensional Topology” to the T5 Science Stage Unlock to keep it consistent with all other T3-T5 stage unlocks.
    * For Vodyani, moved the Empire Upgrade “+2 Movement Speed on Ships” to the T4 Science Technology “Adaptive Habitats”
  * Added an Enhanced Chain Gang constructible that sacrifices 600 Food to grant 600 Manpower
* Anti-Carrier Rushing
  * Increased base Carrier Hull Industry Cost to 1,000 Industry
    * Strategic Cost remains unchanged
  * T0 Scientist Law now has a 30% premium to research techs from tiers not currently unlocked
  * Eliminated science cost increase penalty for researching techs within a tier beyond what was needed to unlock the next tier
    * Increased tech costs on average to offset the above change
![new esg tech costs](https://user-images.githubusercontent.com/97924925/183302655-c7fdced2-7a24-4c18-8d63-37e6618caf64.png) 

* Laws and Diplomacy
  * Ownership Recovery
    * Dictatorship is now granted +50% Ownership Recovery Rate (Autocracy unaffected by these changes)
    * Systems under Hostile Influence have -50% Ownership Recovery Rate
  * Buffed Ecologist Law “All Hands Dictum” to now grant -10% (-15% on Republic) Population Boost cost reduction per turn, up to 50% (60% on Republic)
  * Buffed Ecologist Law “Cool Collections” from +20% Collection Bonus FIDSI and Approval and +15% Population Effects, to +50% Collection Bonus FIDSI and 
Approval and +33% Population Effects
  * Nerfed T2 Scientist Law “Probe Deep” Probe Regeneration Speed from +100% to +50% Probe Regeneration Speed
  * Removed Federation Government Trait “No Penalty from Out-of-Power Representatives" and replaced it with “Approval while within Colonization Threshold”
  * Buffed T1 Pacifist Law “Trusted Broker” from +100 Defensive Bombardment Damage per Population to +500 Defensive Bombardment Damage per Population in accordance with the manpower changes
  * Buffed Religious T0 “Righteous Fury” from “+15% Experience Per Turn on Heroes” to “+15% Experience on Heroes”
  * Buffed Dictatorship Innate Government Trait from “+25% Experience Per Turn on Heroes” to “+25% Experience on Heroes”
* Heroes and Skills
  * Changed Scavenger Capstone Skill to generate +2 of all Luxury Resources used in System Development 
  * Changed Eusocial Senator skill from x0.5 Positive Treaty Influence Cost (useless) to +0.5 Approval per Population on Empire, +30/50 Influence on Happy/Ecstatic Systems
  * Buffed Generic Hero Capstone from +1 Deposit Value to +2 Deposit Value
  * Buffed “The Joy Initiative” Counselor Capstone Perk from 100% Happiness to 120% Happiness
    * This was done so Dictatorships could make better use of the “We Can Do It Law” (Grants bonus FIDSI for each approval point above 100%)
* Luxury Resources
  * Changed Benthic Gems to grant +2 or +3% FIDSI per System Level on Happy/Ecstatic, with an additional +5 Approval per System Level
  * Changed Superspuds to grant +4 FIDSI and +0.5 Luxury Deposit Value
  * Nerfed Virtual Artifacts from +100% Garrison Capacity to +15% Garrison Capacity per System Level
  * Much to the chagrin of whoever previously wrote these patch notes, Nerfed Hissho Specific Approval Luxuries as follows:
    * Nerfed Transvine from +10/15 FIDS on Loyal/Devoted to +5/10 FIDS on Loyal/Devoted
    * Nerfed Lost Cities from +1.5/2.5 FIDS per Pop on Loyal/Devoted to +0.5/1 FIDS per Pop on Loyal/Devoted
    * Nerfed Benthic Gems from +5/7.5% FIDS per System Level on Loyal/Devoted to +2 or 3% FIDS per System Level on Loyal/Devoted
* Temperate Tag Changes
  * Temperate is now the tag associated primarily with Dust (Cold = Science, Hot = Industry, Temperate = Dust)
    * As a result, many Dust foci are changed to follow this pattern
    * The T2 Economy Planet Upgrade “Dust Specialization”, the hero skill “Person of Means”, and the T4 Economy Building “Borer’s Guild Bourse” now all grant their bonus dust on Temperate instead of Sterile
    * Additionally, the Sophon Pacifist Questline Reward grants 100% Dust on Temperate instead of Sterile
    * Gas Warm Planet now has the Temperate tag instead of being a unique case of an untagged planet
  * Rebalanced Temperate Planet FIDS
    * Toxic 8 Dust, 3 Food, 2 Industry, 2 Science -> 16 Dust, 2 Food, 2 Industry, 2 Science
    * Steppes 5 Dust, 4 Food, 2 Industry, 3 Science -> 12 dust, 4 food, 1 Industry, 3 Science
    * Savannah 5 Dust, 4 Food, 3 Industry, 2 Science -> 12 dust, 4 food, 3 Industry, 1 Science
    * Monsoon 4 Dust, 6 Food, 2 Industry, 2 Science -> 8 dust, 6 food, 2 Industry, 2 Science
* Trade Company changes
  * Luxury yields lowered by 33%
  * Increased base dust by 50
  * Lowered the cost of Subsidiaries and HQs to 280 and 560 respectively (on normal speed)
  * Reduced the base cost of freighters so they scale less exponentially
  * Moved Trading Companies and Subsidiaries from T3 Economy Tech “Commercial Frameworks” to T2 Economy Tech “Astrofinance”
  * Reduced Industry Cost of T3 Economy Building “Solar Security Operations Base” to 560 Industry
  * Added a few additional Empire Improvements on various Economy Technologies
    * T3 Economy Diplomacy “Mutual Agreements” that allows for proposing Science and Trade Agreements, added to T3 Economy Technology “Commercial Frameworks”
    * T4 Economy Empire Improvement “Dust Memory Tracing” that grants +50% Trace Speed on Trading Company HQ, and +15% Trace Speed on Subsidiary added to 
    * T4 Economy Technology “Galactic Security Charter”
    * T4 Economy Empire Improvement “Statistical Logistics Improvement” that grants +100% Food and Industry from Trade Routes on system, and -30% cost on Trade Company Improvements (ships and efficiency) added to T4 Economy Technology “Galactic Security Charter” 
    * T4 Economy Diplomacy “Strongarm Economics” that grants the ability to enforce Science and Trade Agreements as long as Pacifists are the leading party in the Senate, added to T4 Economy Technology “Galactic Security Charter”
 
* Curiosity Changes
  * Rebalanced the likelihood of finding various rewards to be better in accordance with relative game time
    * Affected Curiosities are: Various T2 and T3 Luxury Resources, Hero XP (Rebalanced to 0 as it was bugged), Various Battle Tactics Cards (some were outright removed as they were moved to the Military Tech Tree)
* Market Changes
  * Rebalanced the various prices for items so they will not crash to zero and obliterate the economy as easily, as long as people are participating in the market
  * Changed Titanium specifically so it does not start with a 1 Dust Sell Price
  * Increased the regularity in which higher tiered Luxuries Spawn, so purchasing them is a more viable strategy
* Additional Mod Integration
  * Automation Overhaul
    * The author of Automation Overhaul, Captain_Brian, has allowed us to merge his mod into ESG (though it has been modified slightly)
    * Automation is now much more intelligent when deciding what building to build next
    * New automation policy to automatically move population
    * [Original Mod's Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2787602157)
  * Integrated AI Changes from the “Better AI Empires Mod” (Full Details in the original mod’s description)
    * [Original Mod's Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2602129157)
* Miscellaneous
  * Increased the Overpopulation Penalty from 3.5 Approval to 5 Approval
  * Buffed Privateering Fleets no longer apply standard Approval Penalties for Razing Systems
  * Changed many tooltips to be more descriptive and/or not bugged 
  * Updated Approval Tooltips to provide Approval Thresholds (Mutinous, Unhappy, Content, Happy, Ecstatic, etc.)
  * Updated Hacking Related Tooltips to be disabled when Penumbra DLC is disabled
  * Updated Gas Giants to be able to spawn with a wider array of anomalies
  * Removed the Empire Score Value from the Diplomatic Pressure Calculation
    * This was done as Empire Score is not truly indicative of relative Empire Power, and a stronger Empire having negative diplomatic pressure against a weaker one due to how the Score was calculated did not make much sense.
  * On Normal Speed, the universal quest “Seek the Unique” was changed from starting on turn 19 to starting on turn 10. 
  * While a system is actively under siege, the size of its Influence Radius is greatly reduced
* Victory Rushing Balance Changes
  * Capped T5 Economy Wonder “Obelisk of All Space Time” required to win at 3, instead of scaling with Galaxy Size
  * Increased the buyout cost for ALL Wonders by 33% to stop people from rushing them so easily
  * Increased the Economy Victory Threshold from its previous value to 1.5 Million, then doubled it to 3 Million because 1.5 Million was still too low 
    * Removed the Galaxy Size Scalar from Economy Victory
  * Reduced the Effectiveness of the Industry to Dust/Science Conversion Infinite System Improvements
  * Reduced “Planet Cracker Laboratory” and “Public 3D Printing” conversion from 50% to 33%
  * Reduced “Urgent AI Research” and “Emergency Labor Policy” conversion from 75% to 66%
  * Faction Specific Industry to Dust/Science Conversion Infinite System Improvements unaffected


## Major Faction Balance Changes
### Cravers
* The Craver Behemoth Module that grants Science per Depletion Point on system now scales with gamespeed
* Buffed Cravers by removing the “Dubious Breeders” Faction Trait
* Increased Craver T4 Science Behemoth Module “Craver Terraformation” Science per Depletion Point from 0.5 to 1.0
### Hissho
* Buffed Hissho by changing their starting ships from 1 Colonizer and 1 Explorer to 2 Explorers
* Removed the strategic cost from Hissho’s unique version of T4 Economy Building “Xhiyun Cartel” to keep it in line with the versions from other factions
* Removed Strat Cost from T2 Empire Building “Colonial Rights” to keep it in line with the versions from other factions
* Effect Changed to: “+5 Influence per System Level” 
* Faction Pact bonus changed to “+1% Garrison Capacity per turn, scaling up to +30%”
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
![Hissho Quest Change Picture](https://user-images.githubusercontent.com/97924925/183302659-9100a31c-73b9-4d3e-9bd5-c14322cd8140.png)

### Horatio
* Changed the scout’s starting weapon to an engine
### Lumeris
* Dust Conversion Infinite System Constructible now works anywhere in the Build Queue
### Nakalim
* Changed so they get the weaker version of Arcological Administration
* Buffed their Home System by ensuring it starts with a “Friendly Locals” anomaly
* Buffed the Garrison Capacity of Kamdir Martial School so it scales with population, to keep it in line with the other manpower changes
* Updated the starting scout’s empty Module Slots with various Modules befitting the game start
* Buffed the starting law “Cram Exam” by deleting it (as it had no effect) and replacing it with a new law that grants +5 (+10 Republic) Science per Temple on System, and -2 Approval on Planets with Temples
* Buffed the Chapter 4.1 Religious Faction Quest Goal by reducing the required converted systems from its previous value to 3, and removed the Map Size Scalar
### Riftborn
* Changed the Ash planet in Riftborn’s Balanced Start home system to a Desert planet
* Nerfed Faction Pact maximum bonus from 30% Industry to 20% Industry
* Changed the “Scrap Kings” constructible to a System Improvement
* Changed the starting Xeno-Industrial Infrastructure and Public Private Partnerships to a Faction Variant that synergizes more with their intended playstyle
* Buffed T4 Economy Building “Tower of Temporal Paradox” by adding a +2.5 Dust per Singularities Built on Empire value
* Significantly Changed the Faction Quest
![Riftborn Quest Change Picture - Copy](https://user-images.githubusercontent.com/97924925/183302869-737cbc09-2c92-4103-a89f-6d94d8205986.png)
 
### Sophons
* Nerfed Faction Pact maximum bonus from 30% Science to 25% Science
### Unfallen
* Unfallen have received extensive innate changes
* Buffed their Senator Skill from a flat 50/150/300 Health Restored per level and 100 Health Restored to 1/10/20% Health Restored per shot absorbed 
* Buffed their Capstone from +33% Racial Population Bonuses to +50% Racial Population Bonuses
* Buffed the same Capstone to apply to Collection Bonuses on the System the hero is assigned to
* Buffed Heart’s Ward by changing the cost from Antimatter to Hyperium
* Changed the starting Political Party from Pacifist to Ecologist
* Changed the starting hero “Lunabarxes” from a Seeker to a Counselor, and from a Pacifist to an Ecologist
* Changed the Population’s Politics from Pacifist, Anti-Industrialist, and Ecologist to Pacifist TO Ecologists, Anti-Industrialist, and Militarist to Scientist
* Buffed the Vineship by reducing its Industry cost from 350 to 300
* Buffed Vined systems for allies by adding a -20% Siege Damage bonus to Vined Systems (also works for Unfallen)
* Buffed Unfallen by Nerfing how annoying vines are by removing the Diplomatic Pressure from having a system vined during Cold War
* Buffed Vines by allowing you to vine Pirate Systems as long as the Pirates aren’t actively hostile towards you
* Changed Vine Destruction to scale with Game Speed (2x as quickly on Fast)
* Changed the Chapter 3.1 Ecologist Faction Quest Reward to an Empire Upgrade of +2 Population Slots on Planets with Anomalies
* Changed the Chapter 3.1 Scientist Faction Quest Reward to an Empire Upgrade that grants +5 and 1% Science per total Collection Bonus Tiers
### Umbral Choir
* Can now Un-deplete planets
* Buffed the Faction Variant of T1 Economy Building “Xeno-Industrial Infrastructure” and T1 Science Building “Public-Private Partnerships” to grant +20 Industry and Science, respectively
* Buffed the T1 Empire Building “Sustainable Farms” by adding the +10 Food per Tag that every other variant had
### Vaulters
* Nerfed the quest reward “Open Source Defense” from 50 Science per Defensive Building to 30 Science per Defensive Building
* Buffed the Argosy by moving the slot upgrade to T2 Science Technology “Pev-Scale Accelerators”
* Buffed the Argosy Portal Upgrade by also granting it an innate Level 1 Fleet Cloaking
* Buffed Vaulter colonization chaining by reducing the dust required to colonize
* Nerfed the effects of T3 Strategics Quadrinix and Orichalix on System Development from 7.5% to 6% per System Level
* Changed the Bereaved Quest Population’s bonus from its previous value to +60 Garrison Manpower on Strategic and +6 Manpower
* Reduced damage of Vaulter’s Military Quest Reward “Hellraiser Torpedoes” to be more in line with other modules of a similar tier (50% reduction)
* Faction Pact bonus changed to “+1% Garrison Capacity per turn, scaling up to +30%”
### Vodyani
* Can now Un-deplete Planets
* Alms for Essence Infinite System Constructible now works anywhere in the Build Queue
* Changed the cost of the Population Constructible “Holy Proliferation” to cost 1 Industry instead of 1 Flat Turn (in addition to the escalating Essence Cost)
* Changed the Vodyani Scout’s Weapon Slot to a Weapon/Support slot
* Buffed the T4 Modules “All Must x IV” by reducing the Orichalix/Quadrinix cost from 4 to 2 
* Changed the Religious Chapter 1.2 Faction Quest Objective from “reach Cordial with a minor” to “discover 10 new nodes (or 50% of the galaxy)” 
### Minor Faction Balance Changes
* Removed the ability for Minor Factions to migrate to nearby systems
* Updated curios to include ALL Minor Factions instead of a subset of various ones
* Removed the “Increase Militarist Support in Systems” Assimilation Quest because it was too unreasonable to complete
* Added instead a “Build 4 Defensive Buildings” Assimilation Quest in its stead
* Removed all Garrison Per Turn Manpower Traits as they were generally useless, replacing them with Empire Manpower instead
* Changed Illo’s population bonus from its previous value to +2 Science, and an additional +1 Influence on Hot
* Changed Sowers’ population bonus to +1 Food, l +3 Industry on Fertile
* Changed Tikanan’s population bonus to +60 Garrison Capacity, +6 Manpower on Fertile
* Changed Bhagaba’s population bonus to +2 Influence, +2 Influence on Fertile
* Changed Amblyr’s population bonus to +2 Industry on Temperate, +2 Dust
* Changed Amblyr’s population political affinity from Pacifist to Industrialist TO Anti-Militarist
* Changed Harmony’s population bonus to +2 Science on Strategic Deposits, +0.2 Strategic Deposit Bonus (The Strategic Deposit Bonus scales with game speed)
* Changed Harmony’s T2 population collection to +55 Science, +25% Strategic Deposit Value on Systems with Harmony 
* Changed Gnashast’s population bonus to +100 Defensive Bombardment Damage, +0.2 Luxury Deposit Bonus (The Luxury Deposit Bonus scales with game speed)
* Changed Gnashast’s T2 population collection to +100 Defensive Bombardment, +25% Luxury Deposit Value on Systems with Gnashast
* Changed Kalmut’s population bonus to +2 Industry, +1 Bandwith
## Additional Miscellaneous Changes
* Custom Faction Changes
  * Anti-Depletion population bonus reverted to -1 Depletion per Turn
  * Garrison Manpower per Turn Population Traits removed
  * New Population Traits for extra deposit value (Strategic or Luxury)
  * UE +100% Influence and 0.1 Influence to Industry made into its own trait
## Art Changes
* Nakalim and Craver variants of buildings were denoted as variants
* The following modules gained new/recolored icons:
  * Ransacker Module
  * Final Tier Ark FIDSI Modules
  * Heart's Ward
  * Hardened Shield Generators
  * Cloak II
  * EMP Disruption Field
  * Basic Node Analyzer
  * Advanced Node Analyzer
  * Antimatter Regenerator
  * Quadrinix Regenerator
  * Antimatter Re-Shield
  * Quadrinix Re-Shield
* The following empire improvements gained new/recolored icons:
  * 4D Spreadsheets
  * Influential Traders
  * Militarized Social Networks
  * Exploratory Non-Detection Systems
  * Opulent Frontiers
  * Pre-Planned Unpacking
  * Automated Prefabs
  * Mercenary Contracting
  * Letters of Marque
  * Home-Cooked Rations
  * Premium MREs
  * Predictive Groceries
  * Advanced Culinary Tourism
  * Prompt Pioneering
  * Environmental Optimization
  * Applied Happiness Program
  * Vulnerability Assessor
  * Tactical Expertise
  * Battlefield Analysis
  * Agile Command
  * Lethal Squadrons
  * Aurigan Expansion
  * Factory of Faith
  * Cloth of Austerity
  * Insatiable Maw
  * Artificial Hive Minds
  * Black Tax Authority
  * Scavenger Contracting
  * Safer Streets
  * Pay It Forward
  * Greased Wheels Association
  * City Planner
  * Undergoround Comprehension
  * Studies of Those Enhanced by Dust
  * Ecosystem Perfection
  * Economical Adaptation
  * Perfection of the Perfected
  * Patriotic Shipyards
  * Reuse and Recycle
  * Strategic Privacy
  * Sensor Suite
  * Void Familiarity
  * Echo Condensation
  * Happy Nappers
  * Burning Metal
  * Happy Haunting
  * Dispatch Engines
  * Relentless Assault
  * Improved Commercial Drives
  * Chassis Optimization
  * Martial Outlook
  * Integrated Shells
## Lore Changes
* Riftborn Xeno-Industrial Infrastructure renamed to Hadeo-Industrial Infrastructure
* Riftborn Public-Private Partnerships renamed to Glacial-Sanitization Laboratories
* Sophon Graviton-shielded Laboratories renamed to Anti-Radiation Campuses
* Craver Xenotourism Agencies renamed to Xenobiological Incentives
* Craver Epigenetic Crop Seeding renamed to Alternative Food Programs
* Craver Pulvis Production renamed to Expendable Dust Expertise
* Craver National Museum renamed to Conquest Announcement Networks
* Craver Body Language Institute renamed to Body Language Programming
* Craver Punctuated Evolution Foundation renamed to Evolutionary Analysis Pens
* Craver Intergalactic Lectures renamed to Integalactic Hostages
* Craver Hazardous Mining Facility renamed to Hazardous Mining Hives
* Craver Pocket Laboratory renamed to Collaborative Research Academies
* Craver Dust Bonanza renamed to Dust-Consuming Collectors
* Craver School of Geniuses renamed to Aerial Drone Deployments
* Generic Skilltree Capstone renamed to Applicable Efficiencies
* Scrap Kings renamed to Theoretical Shipyards Bill
