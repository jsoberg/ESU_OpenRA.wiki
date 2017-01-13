<?xml version="1.0" encoding="UTF-8"?>
<Chromosomes>
<Chromosome name="EsuAI">
    <Genes Min="1" Max="100" step="1" Count="10">
        <Gene index="0">
            <Name>MinimumExcessPower</Name>
            <Min>0</Min>
            <Max>100</Max>
            <Step>10</Step>
        </Gene>
        <Gene index ="1">
            <Name>ShouldProduceScoutBeforeRefinery</Name>
            <Min>0</Min>
            <Max>1</Max>
            <Step>1</Step>
        </Gene>
		<Gene index ="2">
            <Name>PercentageOfResourcesToSpendOnDefensiveBuildings</Name>
            <Min>0</Min>
            <Max>30</Max>
            <Step>2</Step>
        </Gene>
		<Gene index ="3">
            <Name>DefensiveBuildingPlacement</Name>
            <Min>0</Min>
            <Max>2</Max>
            <Step>1</Step>
        </Gene>
		<Gene index ="4">
            <Name>NumberOfScoutsToProduce</Name>
            <Min>1</Min>
            <Max>8</Max>
            <Step>1</Step>
        </Gene>
		<Gene index ="5">
            <Name>NormalBuildingPlacement</Name>
            <Min>0</Min>
            <Max>1</Max>
            <Step>1</Step>
        </Gene>
		<Gene index ="6">
            <Name>AmountOfResourcesToHaveBeforeNextProduction</Name>
            <Min>0</Min>
            <Max>1000</Max>
            <Step>100</Step>
        </Gene>
		<Gene index ="7">
            <Name>ScoutRecommendationImportanceMultiplier</Name>
            <Min>0</Min>
            <Max>40</Max>
            <Step>5</Step>
        </Gene>
		<Gene index ="8">
            <Name>MinNumRefineries</Name>
            <Min>1</Min>
            <Max>6</Max>
            <Step>1</Step>
        </Gene>
		<Gene index ="9">
            <Name>MinNumHarvesters</Name>
            <Min>1</Min>
            <Max>6</Max>
            <Step>1</Step>
        </Gene>
		<Gene index ="10">
            <Name>ExcessResourceLevel</Name>
            <Min>0</Min>
            <Max>2000</Max>
            <Step>100</Step>
        </Gene>
		<Gene index ="11">
            <Name>HarvesterScoutRecommendationImportanceMultiplier</Name>
            <Min>0</Min>
            <Max>40</Max>
            <Step>5</Step>
        </Gene>
		<Gene index ="12">
            <Name>DefenseLethalityCoverage</Name>
            <Min>0</Min>
            <Max>40</Max>
            <Step>1</Step>
        </Gene>
    </Genes>
</Chromosome>
</Chromosomes>