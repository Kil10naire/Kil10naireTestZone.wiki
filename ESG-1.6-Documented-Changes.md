# Version 1.6
_1.6 was originally implemented continuously, so some of its features may be present in the ESG 1.5 Mod_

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
  * Fixed an issue with the Industrialist Law "New Deal" having a lower Influence cost than other laws of its tier
  * Fixed an issue where Governor Heroes were not properly gaining XP when Buildings were completed, and systems were discovered
  * Fixed a GUI issue where the T4 Science Empire Upgrade "Prompt Pioneering" was not displaying as green-colored, like the other food upgrades
  * Fixed an ESG issue where newly built ships would only have 1 Action Point, even if they should have multiple
  * Fixed an ESG issue where the "Consumptive Caretakers" Faction Trait made anomaly reduction/enhancement Free instead of more Expensive
  * Fixed an ESG issue where the Deed to complete 10 Quests was auto-completing upon being unlocked due to various behind the scenes aspects of Balanced Galaxy Generation and related workings. 
    * This was done by, replacing the Deed with the Military Deed "Level a Hero to level 11", and replacing the Military Deed with "Have a ship with at least 1,000 Offensive Power".
  * Fixed an issue where the Deed requiring you to pass laws from 5 different Political Parties was instead requiring 6.
 
* Building and Constructible Bugfixes
  * Fixed an issue where “Craft Guilds” would be available for construction on systems with no luxury deposits
  * Fixed an issue where certain Faction Specific buildings prevented OTHER Faction Specific Buildings from being constructed (in the case of invasions/influence conversions)
  * Fixed an exploit with “Arcological Administrations” where queuing up multiple simultaneously would alleviate the escalating Influence price
  * Fixed an issue where “Autonomous Administration” was improperly scaling with Galaxy Size
  * Fixed an issue with “Endless Research Park and EndlessWorld” being constructible before reaching T2 Empire
  * Fixed an issue with various inconsistencies with ship role icons
  * Fixed an issue where the Industry Cost of System Development was not properly scaling with Game Speed
  * Fixed a Vanilla issue where the Dust gained from Trading Companies was not properly displaying in the Empire Dust breakdown
  * Fixed an ESG issue where the T5 Empire Building "Biofuel Factory" was disabling Population Cloning, even if the system did not have full population
* Minor Faction Bugfixes
  * Fixed an issue where Minor Factions would run out of quests to give, rendering them unable to be assimilated
  * Fixed an issue where the “Happy Days” Assimilation Quest would sometimes require reaching over 100 Happiness
  * Fixed an issue where the Basryxo T3 Collection Law would look for sterile planets system wide instead of empire wide
  * Fixed an issue where Minor Civilizations were providing inflated yields (especially manpower)



* Major Faction Bugfixes
  * Hissho
    * Fixed an issue where Hissho’s “Sykagoja Targeting System” would have no effect
    * Fixed an issue where the Hissho T3 Religious and Militarist Laws were using Vanilla values
  * Horatio
    * Fixed an issue where Price of Perfection would not properly scale with Game Speed
    * Fixed an issue where some splices would give conditional bonuses
    * Fixed an issue where the Horatio Quest Curio was searchable with less than the required 10,000 Dust
    * Fixed a Vanilla issue where the Horatio Carrier had a normal weapon slot that could be outfitted with the Heavy Slot Only Module "Blast Effect Battery"
    * Fixed an issue where the previously mentioned bugged module slot could not be outfitted with Boarding Pods
    * Fixed an ESG issue where the GUI for various Ecologist Laws and Quest Rewards were not properly displaying their rewards
  * Lumeris
    * Fixed a GUI issue where the Industry Quest reward was not displaying as a buyout-related Empire Upgrade
    * Fixed an issue where the Inflation-Reducing Constructible was not scaling properly with the re-vamped Inflation scaling, resulting in it being weaker than intended.
    * Fixed a Vanilla issue regarding Lumeris' T3 Collection bonus where the Influence Provided was not displaying properly
    * Fixed an issue where boosting an outpost with dust did not properly add to its growth like it does with other factions
    * Fixed a Vanilla issue where the inflation reduction constructible "Shadow Banking" could be queued up in multiple systems simultaneously 
  * Riftborn
    * Fixed various GUI issues regarding their main population not producing Food
    * Fixed an issue where excess food from Minor Populations was not working properly with Riftborn Population's innate inability to produce Food
    * Fixed an issue where the T2 Economy Building "Cube of the Viceroy" was able to be queued up in multiple systems, despite being a unique building
  * Sophons
    * Fixed a Vanilla issue where the ENFER Systems "Illumination" and "Radiance" would start with no ownership, and thus start mutinous
    * Fixed a Vanilla issue with the Final Step of the Scientist Questline where other Empires researching technologies from the Science and Exploration Tree would count for your quest completion
    * Fixed a Vanilla issue where the ENFER System "Illumination" would start without a colony base, and thus start with negative growth and happiness
    * Fixed a Vanilla issue where any ship being docked would progress the quest step to dock ENFER's scout ship in a friendly system.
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
    * Fixed an issue where the Industry cost of Terraforming was not properly scaling with Game Speed
    * Fixed an issue with the "Stay Ahead Act" where committing suicide (in game of course) before other factions had detected your Home Nexus would prevent anyone from detecting your Home Nexus after that point
  * Vaulters
    * Fixed an issue where the safety-net Titanium Deposit would not spawn on planets with a Titanium Deposit already present
    * Fixed a similar issue where the above would also sometimes spawn on Minor Faction systems
    * Fixed an issue where miscellaneous T4 Empire Techs would have the science cost of a T5 Empire Tech
    * Fixed an issue where the Faction Quest Criteria would scale with Behemoth Defensive power instead of Ship Defensive power
    * Fixed an issue where the T3 Hero Skill involving system manpower was classified as a Fleet Skill
  * Vodyani
    * Fixed an issue where the Fanatical Trait was not working properly
    * Fixed an ESG issue where the Vodyani quest could not be completed if Super Weapons were disabled

* Population Bugfixes
  * Fixed an issue where “On Happy” and “On Anomaly” Population Traits were not granted an additional effect when boosted.
  * Fixed an issue where Militarist Population Traits would sporadically not have their effect
 * Fixed an issue where many Major and Minor Populations were not applying their bonuses correctly

* AI Bugfixes
  * Fixed an issue where AI Riftborn would spam Dilation Singularities with no rhyme or reason (they are disabled for AI Riftborn now
  * Fixed an issue where AI Empires would not explore curiosities on higher difficulties
  * Fixed an issue where AI Empires would get stuck in an infinite loop of trying to reduce or improve anomalies
 
 
## General Balance Changes
* Suicide Law (In Game, of course)
  * Added a Concede/Surrender/Give Up button in the form of a law called the “Stay Ahead Act” that kills your Empire and removes you from the game the turn after it is activated.
* Galaxy Generation
  * Increased the number of T2 Luxuries that will Spawn by 50% to reduce hoarding opportunities
  * Updated Starless Systems planet pool to also include Barren, Ice, Lava, and Ash.
  * Updated Starless Systems planet pool to include 4-5 planet systems.
  * Added Balanced Galaxy Generation Setting that aims to reduce the volatility of constellations, smoothing out the play experience
  * Balanced Galaxy Generation normalizes the distribution of Luxury and Strategic Resources, as well as removing a significant number of 1-2 planet systems
  * Added Balanced Start Setting that standardizes Home Systems, smoothing out the play experience
    * Due to an intrinsic issue, Balanced Start does not work with Custom Factions as of late

![balanced start systems](https://user-images.githubusercontent.com/97924925/183302662-4b6ed203-2948-410b-9be1-b6928568a256.png)

* New Food Constructible
  * Added a new constructible that allows you to turn excess food into Major Population to help food factions scale properly, and incentivize other factions to dip into food. 
    * Added a Horatio only version of this constructible that works with Minor Populations that are already present in the system.
    * Unfortunately the following factions are excluded from this, for various reasons: Cravers (deemed too strong), Umbral Choir (deemed too strong), Hissho (deemed too strong), Riftborn (use Industry for Population) and Vodyani (use Essence for Population)

* Game Speed Scaling 
  * Updated Deposit Value to now properly scale with Game Speed (On Fast these deposits are doubled)
  * Buffed Anomaly Reduction and Planet Terraformation Industry Costs to scale with Game Speed (approximately halved on Fast)
  * Changed Civilian Ship Movement to scale with Game Speed (Speed doubled on Fast)
  * Updated Probe Regeneration and Stock to scale with Game Speed (Regeneration and Stock doubled on Fast, excluding turn 1)
  * Updated Minor Faction Diplomacy costs to scale with Game Speed
    * Fast unaffected, as the initial rework was designed for Fast Speed, and is now properly being applied for Normal and slower speeds
  * Updated the per-turn scaling of the Industrialist Law "YIMBY" and the Pacifist Law "Trusted Brokers" to properly scale with Game Speed on Normal and slower speeds
  * Updated Minor Faction Scaling to properly scale with Game Speed (approximately doubled on Fast)
  * Updated Trading Company XP to properly scale with Game Speed (approximately doubled on Fast)
  * Updated the cost of freighters for Trading Companies to properly scale with Game Speed (cost reduced on Fast, updated on slower speeds)
  * Updated the Dust threshold to unlock an additional Trading Company to properly scale with Game Speed (Dust required reduced on Fast)
  * Updated Space Port Capacity to properly scale with Game Speed (increased to a minimum of 10 on Fast)
  * Updated various Probe Related Faction Traits to properly scale with Game Speed in accordance with the previous changes, additionally added a +1/+2 Vision Radius increase
  * Updated Law Enactment cost to properly scale with Game Speed (approximately halved initial Influence Cost on Fast)
  * Updated Initial Dust and Influence endowments to properly scale with Game Speed (Fast values the same, other speeds increased by 2x, 3x, 4x on Normal, Slow, Endless Speeds respectively)
* Riftborn  Game Speed Scaling
  * Updated Population Constructible to create 2 Riftborn Population on Fast
  * Doubled the Industry cost of the base Population Constructible to match the above change
  * Reduced the Faction Quest Reward "Chassis Optimization" effect to -25% Population Constructible Cost, and the Hybrid effect to -12.5%
  * Updated Manpower Conversion Constructibles to properly scale with Game Speed (approximately twice as efficient on Fast)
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
  * Buffed Propaganda to provide a small bonus while anywhere in the build queue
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
  * Buffed the Plating Penetration of Missiles from 10% to 20% so their damage is not as negligible when not completely opted into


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
    * This Law was further changed in accordance with the Anomaly Enhancement Updates, gaining -10% Anomaly Reduction Cost per turn (15% per turn on Republic), up to 50% (60% for Republic). This law also gains +10% Industry, Science, Dust on system per Terraformed Hot, Cold, Temperate Planet.
    * In exchange, this Law lost +2% Science and Industry per Population Type. 
    * Additionally, the Horatio unique variant was removed, as it is no longer needed. 
  * Buffed Ecologist Law “Cool Collections” from +20% Collection Bonus FIDSI and Approval and +15% Population Effects, to +50% Collection Bonus FIDSI and 
Approval and +33% Population Effects
  * Changed T5 Ecologist Law "Roughing It" to lose the Anomoly Reduction Industry Cost reduction per turn, as it was added to the changed All Hands Dictum
  * Nerfed T2 Scientist Law “Probe Deep” Probe Regeneration Speed from +100% to +50% Probe Regeneration Speed
  * Removed Federation Government Trait “No Penalty from Out-of-Power Representatives" and replaced it with “Approval while within Colonization Threshold”
  * Buffed T1 Pacifist Law “Trusted Broker” from +100 Defensive Bombardment Damage per Population to +500 Defensive Bombardment Damage per Population in accordance with the manpower changes
  * Buffed Religious T0 “Righteous Fury” from “+15% Experience Per Turn on Heroes” to “+15% Experience on Heroes”
  * Changed Religious T1 "Blood from Stones" from granting Dust per blockaded Special Node, increased by Heroes on Empire, to "Gain 5x Ownership Bonus from Special Nodes on Systems". Unfallen and Umbral Choir are granted a reduced version that only grants 2x bonus. Vodyani are granted a special version that also includes their bonus Essence per Turn from the original version. 
  * Buffed Dictatorship Innate Government Trait from “+25% Experience Per Turn on Heroes” to “+25% Experience on Heroes”
  * Changed Blockades so they are possible during a Truce
    * Buffed the Food Damage Blockades deal from 5 per CP to 15 per CP
  * Nerfed the incredible scaling of T1 Ecologist Law "Green Fertility Bill" by changing the Food increase from a percentage to a flat value
    * This includes the Horatio Specific Variant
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
* Trade Company Consistency Changes
  * Increased the base dust yields from Population and System level by 300%
    * In accordance with the above change, reduced the benefit of Trade Route length by 60%
     * This was done so Trading Companies are more useful even with suboptimal galaxy generation
  * Increased the Influence Upkeep of a Trade Agreement from a flat 50 to 50 + 35 x (# Trade Companies) + (Empire Pop)
  * Also updated the Trading Company Formula
  * OLD formula
    * System Trade Value = ([System Level] x [System Pop] x 10% + 5) x [System Trade Income Modifier]
    * Trade Route Value = ([HQ System Trade Value] + [Subsidiary System Trade Value]) x (1 + 10% x [Route Length]) x (1 + 10% x [# Freighters])
    * Trade Co Value = 150 + [SUM of all Trade Route Value] x (0.75 + ([Trade Co Level] / 35) ^ 0.75)
  * NEW formula
    * System Trade Value = ([System Level] x [System Pop] x 30% + 5) x [System Trade Income Modifier]
    * Trade Route Value = ([HQ System Trade Value] + [Subsidiary System Trade Value]) x (1 + 4% x [Route Length]) x (1 + 10% x [# Freighters])
    * Trade Co Value = 150 + [SUM of all Trade Route Value] x (0.75 + ([Trade Co Level] / 35) ^ 0.75)
  * Note that hese new formulae do not account for Trading Company Values being adjusted from Luxury and/or Strategic Resource deposits on System(s)
 
* Curiosity Changes
  * Rebalanced the likelihood of finding various rewards to be better in accordance with relative game time
    * Affected Curiosities are: Various T2 and T3 Luxury Resources, Hero XP (Rebalanced to 0 as it was bugged), Various Battle Tactics Cards (some were outright removed as they were moved to the Military Tech Tree)
  * Added several new unique buildings, mostly military related, as discoverable rewards from Curiosities. Effects only modify ships constructed in the system with the new buildings.
    * Defensive Cultural Architecture [280 Industry, 5 Titanium/Hyperium] (+1,000 Defensive Bombardment Damage, +100 Enrollment Rate, +15% Defending Troops Health)
    * Crew Cannery [420 Industry, 5 Titanium/Hyperium] (+15% Ship Manpower Capacity on Ships, +30% Invasion Manpower on Ships)
    * Endless Observer [420 Industry, 5 Titanium/Hyperium] (+15% Vision Range on Ships)
    * Preemptive Identification [840 Industry, 5 Titanium/Hyperium] (-20% Enemy Invasion Manpower Limit)
    * Material Analysis Yards [840 Industry, 5 Adamantium] (+15% Health on Ships)
    * Physics Remapping Facility [840 Industry, 5 Antimatter] (+1 Movement Speed on Ships)
    * Council of Heroes [1,120 Industry, 5 Titanium/Hyperium/Adamantium/Antimatter] (Allows passage of the first law from every Political Party)
    * Cathedral of Heroism [1,120 Industry, 5 Titanium/Hyperium/Adamantium/Antimatter] (Grants +1% FIDSI per Governor on Systems with Governors, -50% Upkeep on System)
    * Smuggler Militias [1,120 Industry, 5 Titanium/Hyperium] (Renders the System it's built on immune to the Economic Penalties from Blockades)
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
* AI Changes
  * Reduced AI Unfallen's vining speed so they can no longer Entwine systems with 1 Vineship in 1 turn
  * Reduced AI Vaulter's colonization bonuses so the Argosy does not have a 0 turn Colonization Cooldown
  * Increased AI Horatio's flat bonuses somewhat, as the AI often times misuses the Splicing mechanic
  * Removed bonus colonization cap from AI, excluding Endless Difficulty where the bonus has been reduced to +2 Overcolonization Cap
  * Removed bonus Behemoth Cap from AI as they cannot use them properly and end up wasting resources by prioritizing them over more important upgrades
  * Reduced the flat FIDSI bonus AI get on Impossible and Endless to make their progression more reasonable
  * Removed the AI's damage reduction against pirates, as it made Pirates a non-threat against AI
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
  * Updated the outpost action that costs manpower and steals growth to be relative to boosting outposts, so if both actions are enacted they balance out 
* Victory Rushing Balance Changes
  * Capped T5 Economy Wonder “Obelisk of All Space Time” required to win at 3, instead of scaling with Galaxy Size
  * Increased the buyout cost for ALL Wonders by 33% to stop people from rushing them so easily
  * Increased the Economy Victory Threshold from its previous value to 1.5 Million, then doubled it to 3 Million because 1.5 Million was still too low 
    * Removed the Galaxy Size Scalar from Economy Victory
  * Reduced the Effectiveness of the Industry to Dust/Science Conversion Infinite System Improvements
  * Reduced “Planet Cracker Laboratory” and “Public 3D Printing” conversion from 50% to 33%
  * Reduced “Urgent AI Research” and “Emergency Labor Policy” conversion from 75% to 66%
  * Faction Specific Industry to Dust/Science Conversion Infinite System Improvements unaffected
  * Upped the T5 Empire Deed's Approval requirement from 85 to 95, as it should be at least some what of a challenge to achieve for awarding a Deed reward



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
* Horatio has undergone extensive tweaks in both Population and Faction Affinity
  * Nerfed T3 Population Collection Bonus from 0.1% FIDSI per Original Empire Population on System to 0.05% FIDSI per Original Empire Population on System
  * Nerfed Faction unique T4 Ecologist Law "All Hands Dictum" from 2% Industry and Science per Splice to 1.5% Industry and Science per Splice
  * Nerfed Faction unique T2 Ecologist Law "Cool Collections" to +33% FIDSI from Population Collection, and +25% from Population Effect
  * Buffed Splicing by reducing Initial Splice Cost to 2, and capping Maximum Splice Cost at 10
  * Added Faction Specific Curios that are ensured to have a Minor Population within them
    * These Curios require Curiosity Detection of T2, T3, and T4
    * There are in total x2 T2 Curiosities, x3 T3 Curiosities, and x4 T4 Curiosities. 
      * The relative power of the Minor Civilization within determines what Tier Curiosity Detection is required to find them.  
* The Quest has been changed as follows:
  * Chapter 1 Industrialist Goal changed from "Build 5 ships with at least 100 defense" to "Build 3 ships with at least 100 defense"
  * Chapter 2 Industrialist Goal changed from "Destroy 2 fleets" to "Destroy 1 fleet"
  * Chapter 3.1 Industrialist Goal changed from "get 3 Systems to SD3" to "get 6 Systems to SD2"
  * Chapter 3.1 Religious Goal changed from "get X+50 influence" to "get X+100 influence"
  * Chapter 3.1 Religious reward changed from +40% experience per turn to +40% experience on heroes
  * Chapter 3.2 Ecologist Goal changed from "spend 1k dust on a curio" to "spend 10k dust on a curio"
  * Chapter 3.2 Religious Goal changed from "search a curiosity with a level 9 hero" to "search a curiosity with a level 8 hero"
![image](https://user-images.githubusercontent.com/49691625/183418731-a6e11d78-5267-4a44-91df-037287c0dd8f.png)

### Lumeris
* Dust Conversion Infinite System Constructible now works anywhere in the Build Queue
* Nerfed Black Tax Act to 20% Dust and 10 Dust Flat
* Reworked White Market from scaling based off of friendly factions, to scaling based off of number of Trading Companies
* Buffed the outpost cost by adding a flat 600 Dust Cost cap, additionally scaled the cost with Game Speed
### Nakalim
* Changed so they get the weaker version of Arcological Administration
* Buffed their Home System by ensuring it starts with a “Friendly Locals” anomaly
* Buffed the Garrison Capacity of Kamdir Martial School so it scales with population, to keep it in line with the other manpower changes
* Updated the starting scout’s empty Module Slots with various Modules befitting the game start
* Buffed the starting law “Cram Exam” by deleting it (as it had no effect) and replacing it with a new law that grants +5 (+10 Republic) Science per Temple on System, and -2 Approval on Planets with Temples
* Buffed the Chapter 4.1 Religious Faction Quest Goal by reducing the required converted systems from its previous value to 3, and removed the Map Size Scalar
### Riftborn
* Changed the Ash planet in Riftborn’s Balanced Start home system to a Desert planet
* Changed the starting Anomaly of a "Signal" to a "Ruins" Anomaly, as finding an additional Population was too powerful
* Nerfed Faction Pact maximum bonus from 30% Industry to 20% Industry
* Changed the “Scrap Kings” constructible to a System Improvement
* Changed the starting Xeno-Industrial Infrastructure and Public Private Partnerships to a Faction Variant that synergizes more with their intended playstyle
* Buffed the Industry cost to colonize Monsoon planets by lowering it to 160, keeping it in line with other Non-Fertile Planets
* Buffed T4 Economy Building “Tower of Temporal Paradox” by adding a +2.5 Dust per Singularities Built on Empire value
* Significantly Changed the Faction Quest
![riftborn quest update 2](https://user-images.githubusercontent.com/97924925/184733319-ea31f14c-b49a-41aa-bb5f-01fd97d55e35.png)
 
### Sophons
* Nerfed Faction Pact maximum bonus from 30% Science to 25% Science
* Buffed the Sophon Faction Quest by making a few of the Goals and Rewards more reasonable
    * Chapter 2.3 Militarist Goal changed from "Enact 1 Militarist Law for 4 Turns" to "Enact 1 Additional Militarist Law for 2 Turns"
      * If you have 0 Militarist Laws enacted upon receiving this Quest Step, you will still only be required to enact 1.
    * Chapter 2.2 Pacifist Reward changed from "80-150 Influence" to "250-400 Influence"
    * Chapter 2.3 Pacifist Goal Changed from "Generate +15 Additional Influence per turn in 2 Systems" to "Generate 40 Influence per turn in 2 systems"
    * Chapter 3 Pacifist Goal Changed from "Guard Radiance for 8 Turns (16 on Normal)" to "Guard Radiance for 4 Turns (8 on Normal)"
      * Additionally changed the reward from Empire Tree Technology Cost Reduction to Economy Tree Technology Cost Reduction
      * Additionally changed the spawn rate for the quest fleets to be in line with the reduced Guard duration requirement
![sophon quest update](https://user-images.githubusercontent.com/97924925/185252461-7b08b1aa-370e-445d-94ff-60c1a9053b25.png)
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
* Reduced the dependence of Vaulters on lucking into higher tiered Strategic Resources by changing Filter Barges to grant a small amount (sub 1 across the board) of Titanium/Hyperium at System Development 2, Antimatter/Adamantian at System Development 3, and Orichalix/Quadrinix at System Development 4
* Removed the penalty for Razing or Pillaging Vaulters Systems, as well as Increased the loot gained from Pillaging Vaulters Systems
### Vodyani
* Can now Un-deplete Planets
* Alms for Essence Infinite System Constructible now works anywhere in the Build Queue
* Changed the cost of the Population Constructible “Holy Proliferation” to cost 1 Industry instead of 1 Flat Turn (in addition to the escalating Essence Cost)
* Changed the Vodyani Scout’s Weapon Slot to a Weapon/Support slot
* Buffed the T4 Modules “All Must x IV” by reducing the Orichalix/Quadrinix cost from 4 to 2 
* Changed the Religious Chapter 1.2 Faction Quest Objective from “reach Cordial with a minor” to “discover 10 new nodes (or 50% of the galaxy)” 
### Minor Faction Balance Changes
* Independent of the previously mentioned Game Speed Scaling changes, increased the growth of Minor Civilizations, as well as increasing their military growth so their fleets are usable more often
  * Further updated the growth scaling of Minor Civilizations, reducing the speed of their growth somewhat, but increasing their maximum fleet capability
    * Additionally, updated Minor Civilizations so they can field their upgraded fleets immediately, rather than needing to wait
  * Updated the assimilation via quest's availability from 50 Diplomatic Relation to 75 Diplomatic Relation in accordance with their increased power
    * In addition to this, the action to gain a fleet from a Minor Civilization was also raised from 50 Diplomatic Relation and 3 Population, to 75 Diplomatic Relation and 5 Population
* Changed the Minor Faction Diplomacy formula to mimic the precedent of the larger diplomacy rework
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
* Changed the Assimilation Goal of "Construct x Buildings" to have a cap of 15, instead of being a scaling 3 per system 
* Minor Factions are now immune to blockades
* Removed bonus Siege Damage from AI Pirates, they now deal Siege damage equivalent to a player-controlled Major Faction
* Changed many of the Minor Population's T3 bonus to something more useful
  * ![Minor Population T3 Changes](https://user-images.githubusercontent.com/79942510/211725761-9513e81c-c0b1-44b4-a7f8-c6683fe2a58c.png)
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