In order to determine when and where to attack an enemy, we are going to utilize reported scout information in order to come up with an attack.

Rough Report/Response Model:

**Scout Report Function:**
- Scout observes enemy base from a certain position
    - Scout looks for defining elements of enemy base (can be decided by the GA)
    - Possible defining elements:
        - Number of power plants in a given area
        - Number of defensive buildings in a given area
        - Number of units in a given area
        - Number of harvesters/ ore refineries in a given area
        - Any combination of these rules
- Makes recommendation based on previous observation (scale from 0 to 10)
    - 0 - do nothing, 10 - full scale response with all available units
    - The higher the number, the greater the urgency
- Recommendation is time stamped (tick).
    - Once a recommendation is decided to be "stale" (hasn't been refreshed/ responded to by a certain # of ticks, which can be decided by the GA), the recommendation is removed

**Garrison Response Function:**
- Health of the scout garrison.  The healthier the garrison is, the better its ability to respond to the Scout's request, especially if that request is a high number.  A weak garrison might just ignore even an urgent request.
- Time since the recommendation was received
- Number of similar follow-up recommendations (from the same or other scouts)
- Clustering of scout recommendations (are all the scouts in a given vicinity saying the same thing?)
- Forces available for response (likely correlated to garrison health)
- Size/composition of force used in response.