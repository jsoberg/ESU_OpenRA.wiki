The following is a set of possible tactical and strategic rules for the AI to be built.

- [Possible resources for building rules.](https://github.com/jsoberg/ESU_OpenRA/wiki/Online-Resources-for-Strategy-and-Tactics)

- [Observations of Hacky AI behavior](https://github.com/jsoberg/ESU_OpenRA/wiki/Observations-of-Hacky-AI-behavior)

#Possible Rules#
## Strategic ##
### Static ###
1. Never have an empty build queue.
1. As long as Ore refineries exist, Harvesters should never be idle.
1. Ore refineries should be placed as close to resources as possible.
    - Question: In order for optimal resource placement initially, the MCV will have to search a bit for resources, since they are often not always at the exact spot where the MCV is placed. Should we use the MCV to search for the closest resources before building the initial command center, wasting precious time but giving us more optimal resource gathering?
    - Question Response:  My own observation is that there is usually an ore field very close to where the MCV is placed when the game starts.  Since the MCV is slow, moving it just wastes time that could be used for building up infrastructure.  Fast, low cost actors (scouts) should be used to locate other ore fields.  Dogs are great for this purpose (cheap, fast and lethal to infantry).
1. Repair damaged items whenever feasible
1. Try to assume where the opponent will be.
    - It is easy to assume that the player will lie somewhere along the edge of the map, more than likely directly across from where the player is. Scouting these areas first will hopefully save time and allow a strategy against the opponent to be built earlier.
1. Use less important buildings as a buffer.
    - If unnecessary or duplicate buildings are built, they should be placed on the outskirts of the base in order to act as a buffer against an attack. This will give the AI more time to defend the important buildings (Construction Yard, Ore Refineries, Power Plants) in the middle.
    - Alternate approach:  Why not just use defenses as a buffer?  I've found artillery to be excellent for this purpose as it can hit incoming forces well before they get close enough to take out buildings.
1. Spread out locations of power plants.
    - This will make sure that if the base is attacked/ nuked, not all power will be lost at once.

### Tunable ###
1.  Build a new power plant if power drops below XX
1.  Observations that deal with mobile forces should timeout or fade over time; observations about fixed structures need not time out (unless those structures are destroyed)

#### Misc ####
1. Enemy assessment.
    - Number of scouts to use to explore, how quickly to begin scouting, etc.
        - Note: Dogs are cited as being one of the best scouting units [(github.com)](https://github.com/OpenRA/OpenRA/wiki/The-New-Players-Guide-to-OpenRA). While they are relatively weak defensively, they are quick and cheap to build.
1. Amount of money to hold.
    - If funds decrease to $XXXX, automatically buy a unit/building.
        - ex. Harvesters/ Ore refineries can always be produced.
1. Variables for base expansion.
    - When to build another construction yard.
1. Units/buildings to sell if immediate resources are necessary. 
    - Sell defensive structure if not used for XXXX ticks

#### Defense ####
1. Amount of units to leave near base for static defense.
     - Do we pull these if the attack is X% successful to provide mop-up?
     - Artillery is essential for base defense.  Also useful for providing cover to harvesters in ore fields.
1. Amount of time/ resources to spend on defensive buildings (tesla coil, flame tower, etc.)

#### Offense ####
1. Squad size.
1. Squad composition.
    - ex. Random units in squad, long range with infantry, etc.
1. Kill box (lure enemy defenders into kill heavy kill zone)
1. Multi forked attacks
1. Attack when enemy attacks
   - Or...right after an enemy attack is repulsed?
1. Attack timing
    - In some scenarios, a rush is more feasible than in others (see observances page).
1. Every attack should have a goal
    - Goal should drive force size [harvester-small force; construction yard - large force]

## Tactical ##

### Static ###
1. Always protect the construction yard.
    - If there is only one construction yard and it is under attack, put all forces on defending it.
1. Make destroying harvesters/ refineries a priority.
    - Destroying the enemy's economy will often lead to victory.
1. When attacking the enemy base, the Construction Yard should be the main priority
1. Invest a few extra $$ in stealth, as its far more survivable.  A stealth pillbox is much better than a regular pillbox, even though it costs more.
1.  If possible, avoid ore fields where harvesters have been killed.


### Tunable ###
1. When a squad should retreat.
    - Amount of damage to be inflicted before we should retreat to heal, etc.
    - Ratio of enemy to attacking force.  Retreat when sufficiently outnumbered and more than TBD distant from goal
    - Do not retreat if attacking the main goal
1. When to attack.
     - How many squads/units before an attack.
     - Possibly ties in with the "Enemy Assessment" strategic rule from above.
1. Collect stats on weapons that are most effective in the current scenario (max kill; min death, cost).  Build more of those.
