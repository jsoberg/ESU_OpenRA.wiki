This page gives defined rules that are either being implemented or have been implemented already, appearing in the order which they have been built. These are obtained from the main [AI Rules](https://github.com/jsoberg/ESU_OpenRA/wiki/AI-Rules) page.

1. **Name**: ~~BuildPowerPlantIfBelowMinimumExcessPower~~
    - **In-Game Variable**: MinimumExcessPower
    - **Description**: Build a new power plant if power drops below XX power.
    - **Gene Values**: 0 to 500, increments of 50.
    - ![easy](https://github.com/jsoberg/ESU_OpenRA/blob/master_NoGraphics/wiki_images/easy.png) - Self explanatory and already implemented.

1. **Name**: ~~ShouldProduceScoutBeforeRefinery~~
    - **In-Game Variable**: ShouldProduceScoutBeforeRefinery
    - **Description**: Determines whether we should build a scout before we build our first ore refinery (since we immediately have enough resources to build a barracks/kennel and a scout).
    - **Gene Values**: 0 (refinery first) and 1 (scout first)
    - ![easy](https://github.com/jsoberg/ESU_OpenRA/blob/master_NoGraphics/wiki_images/easy.png) - A simple check after we build our first power plant for what to build next.

1. **Name**: ~~PercentageOfResourcesToSpendOnDefensiveBuildings~~
    - **In-Game Variable**: PercentageOfResourcesToSpendOnDefensiveBuildings
    - **Description**: Determines the percentage of resources to spend on defensive buildings when producing buildings.
    - **Gene Values**: TBD, 0-50% possibly?
    - ![easy](https://github.com/jsoberg/ESU_OpenRA/blob/master_NoGraphics/wiki_images/easy.png) - Just a matter of deciding upon a proportion of resources to spend on static defense.
	
1. **Name**: ~~DefensiveBuildingPlacement~~
    - **In-Game Variable**: DefensiveBuildingPlacement
    - **Description**: Determines where we should place defensive buildings.
    - **Gene Values**: 0- Closest to construction yard, 1 - Distributed among the "most important" structures (refineries, the construction yard, etc.), 2- Random
        - Should defensive building be placed so that they have no overlap, some overlap, majority overlap, etc. Scattering defensive buildings with no overlap, and placing defensive buildings with no real strategy could end up making them effectively worthless [(Barriga et al.)](https://www.aaai.org/ocs/index.php/AIIDE/AIIDE14/paper/viewFile/9050/9026).

1. **Name**: ~~NumberOfScoutsToProduce~~
    - **In-Game Variable**: NumberOfScoutsToProduce
    - **Description**: Number of scouts to produce to search the map for enemies.
    - **Gene Values**: 1 to 10
    - ![easy](https://github.com/jsoberg/ESU_OpenRA/blob/master_NoGraphics/wiki_images/easy.png) - Just a matter of producing as many scouts as the GA decides.

1. **Name**: ~~NormalBuildingPlacement~~
    - **In-Game Variable**: NormalBuildingPlacement
    - **Description**: Where to place normal buildings (not Ore Refineries or Defensive buildings).
    - **Gene Values**: TBD: 0- Farthest from predicted/found enemy locations, 1- Randomly dispersed

1. **Name**: ~~AmountOfResourcesToHaveBeforeNextProduction~~
    - **In-Game Variable**: AmountOfResourcesToHaveBeforeNextProduction
    - **Description**: Amount of resources to have before we execute the next production (unit or building).
    - **Gene Values**: TBD: 0 (build whenever we want) - 500 (have 500 resources on hand before we execute the next build order).
    - ![easy](https://github.com/jsoberg/ESU_OpenRA/blob/master_NoGraphics/wiki_images/easy.png) - Self explanatory, we just need to check available resources before we decide to build next.

1. **Name**: ~~PercentageOfUnitsKeptForDefense~~
    - **In-Game Variable**: PercentageOfUnitsKeptForDefense
    - **Description**: Determines the percentage of units to keep as a base defense (unused for attacks)
    - **Gene Values**: 0 - 50% (percentage of units to keep at base)

1. **Name**: ScoutRecommendationEnumAlgorithm
    - **In-Game Variable**: ScoutRecommendationEnumAlgorithm
    - **Description**: Determines the algorithm used to calculate response recommendation values for scout reports (power plants, defensive strucures, units, ore refineries, combinatorial).
    - **Gene Values**: 0-4 (for respective algorithms stated above).

1. **Name**: ScoutRecommendationImportanceMultiplier
    - **In-Game Variable**: ScoutRecommendationImportanceMultiplier
    - **Description**: Determines the multiplier used to suppress/enhance the scout report recommendation value (up to 2x).
    - **Gene Values**: TBD: thinking 1 - 20 (divided by 10 to be a multiplier of .1 to 2).

1. **Name**: ScoutReportUrgencyAlgorithm
    - **In-Game Variable**: ScoutReportUrgencyAlgorithm
    - **Description**: Determines the algorithm used to calculate the urgency value associated with a scout report (inverse units and defensive structures, builders / units and defensive structures, same as response recommendation).
    - **Gene Values**: 0-2 (for respective algorithms stated above).
    - **Gene Values**: TBD: thinking 1 - 20 (divided by 10 to be a multiplier of .1 to 2).