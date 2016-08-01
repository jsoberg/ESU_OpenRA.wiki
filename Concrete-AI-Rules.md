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

