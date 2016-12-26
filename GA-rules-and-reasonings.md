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

Ideas to Consider:
* We need to value solutions that provide consistently good outcomes.  Solutions that vary wildly in fitness are almost useless.  Incorporate consistency into the fitness computation for a chromosome...or even an individual gene.  The consistency factor should become increasingly important with each generation.  
* Incorporating game speed into fitness (e.g., giving chromosomes credit for quickly winning games) should be considered too.
* Create a lookup table for chromosome or gene fitness.  Award bonus points when it is part of a good solution and subtract a penalty when it is part of a bad solution.  If done, at the gene level, this may quickly tell us which set of genes contribute to a good, consistent solution.
* We can possibly eliminate genes from consideration by perturbing the value of one and determining the extent to which it impacts fitness.  If a small perturbation causes a large change in fitness, that tells us the original value is fairly important. [Since GAs are a global search technique, this is essentially augmenting it with a limited local search.]
* Instead of playing against the Hacky AI, play chromosomes against each other.  For a two players game, a single game will yield two fitness values.  We could eventually try a larger number of players, but validate the idea on two player games first.
* While I understand the motivation to give each chromosome a fair shot, we can't let that significantly bog down the search.  If more than a TBD percentage of chromosomes have been completed and the rest have run over a TBD amount of time, consider terminating them and moving on to the next generation.

9/9/2016
Adopted an XML format for gene generation, this allows us to have a more refined and useful gene bank. 
Originally we had 12 genes with a range of 0-100, now we're using 33 genes with variable ranges.The effect:

Old search space: 1x10^24

1,000,000,000,000,000,000,000,000

New Search space:
5.8 x10^18
5,824,280,218,096,893,952

12/26/2016
Implemented 2 new selection methods and extensive logging in all 3 used methods. 
1) RankHybrid Selection:
      forces top 15% of the previous generations to be present in the new generation before continuing with the rank selection method for remaining populations size
2)Direct Mutation selection, 
  Population size must be a min of 10*#of genes
  For as many chromosomes as possible of the original population, each gene is modified by a step + & - of size 1,2,3,5,10 assuming we haven't already tested that exact combination already this generates 10 mutations per gene and are added into the next generation. The hope is this will narrow in on an ideal chromosome, random fill in of the differential will provide new unrelated values. Permutations come in the fact that a mutation of once of these is improved and becomes the new best performer, when then has all other genes modified. The larger steps provide a course adjustment looking for improvement. 

Extensive logging of populations after sorting, and all random values used in the creation of the next generation will allow us to identify any issues in the production of next generations.
