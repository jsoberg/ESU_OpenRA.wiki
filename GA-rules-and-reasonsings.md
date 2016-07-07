Basic info:

1. Each Chromosome is a different configuration of settings for an AI
2. Each gene represents 1 particular value provided to the AI engine
3. **To be done, support turning on/off gene values, these will correlate to use or not use a tactic/strategy etc
4. Each gene has a developed defined range of potential values. These can be smaller than all possible values (min free energy shouldn't be allowed to be 0, % chance to build power shouldn't be 0, these trimming actions will reduce the overall search space
5. Fitness is being evaluated as a ratio between kill Cost/Death cost*1000 converted to an integer. 1000=neutral, >1000 is considered a success. **It is theoretically possible to have a <1 ratio but still have been the victor.. but not likely. WE currently do not actually record winner/loser

Findings/responses:

1. a single chromosome can have vastly varying results

   -- for the moment (7/7/2016) we're taking results as they come we've discussed storing/returning avg results, and also analyzing/scoring based on Mean/StdDev
2. a single game instance may never come to completion (stalemate)

   -- A maximum tick count of 200,000 has been implemented, to force a conclusion, testing has shown results valid results up to 171k ticks
3. a single game may fail to be played for unknown reasons (crashes)

   -- At the completion of all launches (though some may still be running) if any have been running longer than the 10% past the max successful, then kill it and restart for that GA. Likewise, if no results were collected for a GA that is no longer running, launch it again. Do not relaunch a given GA more than twice. (We want to put a cap on the attempted run time, and also give every GA a fair shot at generating results. We also don't want to hold up a generation for a few bad results.)

   -- All GA's with no results will be assigned a punitive value of 800


