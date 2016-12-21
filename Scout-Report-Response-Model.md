In order to determine when and where to attack an enemy, we are going to utilize reported scout information in order to come up with an attack.

Rough Report/Response Model:

# New Scout Report Function

- Scout observes enemy base from a certain position
    - Scout looks at defining enemy elements from its position.
- Based on these elements, the scout provides two metrics:
    - **Risk**
        - Based on the observed enemy defensive structures and units.
        - Exact information will be provided, so that a strategy can built around the type of risk (anti-air, anti-infantry, etc).
    - **Reward**
        - Based on observed infrastructure that has no defense
        - Power plants, construction yard, ore refineries, etc.
    - Higher reward with lower risk means an attack should be urgent so that we can take advantage of the enemy's poor state, vice-versa would mean we need a good offense before going through with an attack.

    - **Report Structure**
        - Reports will be stored in a grid map, that puts each report into a cell which associates it with a given area on the map that it is being reported in. Then, when we begin to look where we should attack, we can get aggregate data on a given area of the map and areas surrounding it.

        - Visual example (actual grid size will be decided later)
            - ![](http://i.imgur.com/e5lGCcb.png)

# Old Scout Report Function

**Scout Report Function:**
- Scout observes enemy base from a certain position
    - Scout looks for defining elements of enemy base (can be decided by the GA)
    - Possible defining elements:
        - Number of power plants in a given area
            - Advanced power plants will have a higher rating (e.g. apowr counts for 2 power)
        - Number of defensive buildings in a given area
        - Number of units in a given area
            - Units should have weight as well (e.g. 10 rifle infantry vs. 10 v2 rockets)
        - Number of harvesters/ ore refineries in a given area
        - Any combination of these rules
            - (#PowerPlants * x1) + (#DefensiveBuildings * x2) + ..., x(1-n) possibly determined by GA (0-1).
                - If pure "# of X at enemy base" is used, we might want to flip our scale (we don't want to attack with too many defensive/infantry/vehicle units at the base)
                - Flip could also be decided by GA

- Makes recommendation based on previous observation (scale from 0 to 10)
    - 0 - do nothing, 10 - full scale response with all available units
    - Have a "multiplier" attribute (GA decided, 1 to 20, used as .1 to 2), that will suppress or amplify the importance of the objects being reported. 
        -e.g. With a multiplier of 10 (1), our 3 power plants would give a report of 3 (3 * 1). However, with a multiplier of 20 (2),  our 3 power plants would give a report of 6 (3*2).
    - The higher the number, the greater the urgency
    - Recommendation is time stamped (tick).
    - Once a recommendation is decided to be "stale" (hasn't been refreshed/ responded to by a certain # of ticks, which can be decided by the GA), the recommendation is removed

- Makes Urgency calculation
    - Decide how urgent the recommendation is to be responded to.
        - e.g. 3 unit response, 8 urgency. This may be the case where the base is poorly defended, and only a few buildings exists. We may not need too many units, but our urgency might be more so that we attack before the enemy is able to build more.
            - Visual example: enemy base has 4 power plants and 2 ore refineries, and NO defensive structures or units. Attacking now would critically damage, if not defeat, the enemy; however, a huge force would not be necessary. Do we say "Send every unit we have, right now" (a 10), or do we say "attacking now is critical, but we don't need a large force" (a 3 unit response, 10 urgency response).

    - Possible defining elements:
        - (Inverse) number of enemy units/ defensive structures witnessed.
            - If no enemy units are near when the scout reports, the enemy is more vulnerable at this time.
        - (Number of enemy buildings) /  (number of enemy units **and** defensive structures) 
            - Similar to previous rule, except taking into consideration the disparity between the amount of buildings vs the amount of available defense.
        - Same as response recommendation
            - Make urgency the same as the response recommendation, to see if that metric is all we need for a reliable result.

- **Thoughts**
    - Report most likely will need to be built from the world state (info gathered from multiple scouts) instead of a single scout.
        - Visibility of scouts is extremely low.
            - ![](http://i.imgur.com/3kpgRar.png)
        - Furthermore, the amount of units that a scout can see before death might not be enough to make an educated decision. 

# Garrison Response Function
- Health of the scout garrison.  The healthier the garrison is, the better its ability to respond to the Scout's request, especially if that request is a high number.  A weak garrison might just ignore even an urgent request.
- Number of similar follow-up recommendations (from the same or other scouts)
    - Receiving the same report will refresh the tick count for said report
    - # of times received should be counted and used to reinforce whether to follow through with a response.
- Clustering of scout recommendations (are all the scouts in a given vicinity saying the same thing?)
- Forces available for response (likely correlated to garrison health)
- Size/composition of force used in response.

- **Defense Lethality Metric**
    - In order to know how large of a force we can send to a reported location, we need to know how large of a force we need to properly defend our base.
    - This can be achieved by giving a "lethality" rating to our structures, which we will need to match with various units/ defensive structures.
        - If our lethality rating cannot be met, we will either have to wait to produce more troops or decrease our attack force in order to leave defense behind.
    - Possible lethality values:
        - HP
        - Cost
        - "Importance" - decided by us/ GA
        - Combination of these

- **Attack Strength**
    - Using all of the aforementioned stats/ logic, give a discrete attack strength.
    - Possible predicted attack strengths:
        - None : This attack is predicted to have no effect on the enemy. The enemy will definitely defeat this attack.
            - Examples causing prediction
                - No or minimum lethality available for attack.
                - Risk is much higher than available lethality (e.g. 4 to 1).
                - Scouted enemy defense composition is perfect for available lethality (e.g. enemy has all anti-infantry, and we only currently have infantry).
                
        - Low : This attack is predicted to have little to no effect on the enemy. The enemy will likely defeat this attack without much trouble.
            - Examples causing prediction
                - Minimum or slightly over minimum lethality available for attack.
                - Risk is higher than available lethality (e.g. 2 to 1).
                - Scouted enemy defense composition is good for available lethality (e.g. enemy has all anti-infantry, and we have mostly infantry).
    
        - Medium : This attack is predicted to have at least some effect on the enemy. Whether or not the enemy will completely defeat the attack or not cannot be determined easily.
            - Examples causing prediction
                - Adequate lethality available for attack.
                - Risk is equal to or close to available lethality (e.g. 1 to 1).
    
        - High : This attack is predicted to have a strong effect on the enemy. The enemy will have trouble defeating this attack, unless the landscape of available information changes.
            - Examples causing prediction
                - More than adequate lethality available for attack.
                - Risk is below to available lethality (e.g. 1 to 2).
                - Scouted enemy defense composition is poor for available lethality (e.g. enemy has mostly anti-air, and we have almost no air troops).
    
        - Overwhelming: This attack is predicted to have an overwhelmingly strong effect on the enemy. There is very little chance that the enemy will be able to defeat this attack, even if the landscape changes.
            - Examples causing prediction
                - Overwhelming lethality available for attack (more than we know what to do with).
                - Risk is well below to available lethality (e.g. 1 to 4).
                - Scouted enemy defense composition is extremely poor for available lethality (e.g. enemy has all anti-air, and we have almost no air troops and vehicles that can easily destroy anti-air turrets).
    
    - Notes
        - Low/Medium and possibly None attack strengths may be useful for distraction from a larger attack.

- **Issued Attack**
    - The A.I will use an attack's predicted strength and reward value to determine whether or not it should issue the attack.
        - This will help give a better understanding of our and the enemy's available resources (heavily determined by risk)
        - If the strength is high but reward is very low, the attack might not be worth it.

- **Attack Follow through**
    - If an attack is successful (attack location is reached and all enemies at that location are destroyed), then the attack will have to react and move to a new location.
    - Attack will report any damage taken, and the location that the damage came from (attacker). Once an attack is deemed successful, the A.I will see where the most damage was issued from and issue a new AttackMove order in that direction.
        - If sufficient attacker information is not available, the attack will continue to the best nearest reported cell.