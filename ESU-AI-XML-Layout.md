	<?xml version="1.0" encoding="UTF-8"?>
	<Chromosomes>
	<Chromosome name="EsuAI">
		<Genes Min="1" Max="100" step="1" Count="10">
			<Gene index="0" name="Minimum Excess Power">
				<Name>MinimumExcessPower</Name>
				<Min>0</Min>
				<Max>100</Max>
				<Step>10</Step>
			</Gene>
			<Gene index ="1" name="Should Produce Scout Before Refinery">
				<Name>ShouldProduceScoutBeforeRefinery</Name>
				<Min>0</Min>
				<Max>1</Max>
				<Step>1</Step>
			</Gene>
			<Gene index ="2" name="Percentage of Resources to Spend on Defensive Buildings">
				<Name>PercentageOfResourcesToSpendOnDefensiveBuildings</Name>
				<Min>0</Min>
				<Max>30</Max>
				<Step>2</Step>
			</Gene>
			<Gene index ="3" name="Defensive Building Placement">
				<Name>DefensiveBuildingPlacement</Name>
				<Min>0</Min>
				<Max>3</Max>
				<Step>1</Step>
			</Gene>
			<Gene index ="4" name="Number of Scouts to Produce">
				<Name>NumberOfScoutsToProduce</Name>
				<Min>1</Min>
				<Max>8</Max>
				<Step>1</Step>
			</Gene>
			<Gene index ="5" name="Normal Building Placement Rule">
				<Name>NormalBuildingPlacement</Name>
				<Min>0</Min>
				<Max>1</Max>
				<Step>1</Step>
			</Gene>
			<Gene index ="6" name="Scout Recommendation Importance Multiplier">
				<Name>ScoutRecommendationImportanceMultiplier</Name>
				<Min>0</Min>
				<Max>40</Max>
				<Step>5</Step>
			</Gene>
			<Gene index ="7" name="Minimum Number of Refineries">
				<Name>MinNumRefineries</Name>
				<Min>1</Min>
				<Max>6</Max>
				<Step>1</Step>
			</Gene>
			<Gene index ="8" name="Minimum Number of Harvesters">
				<Name>MinNumHarvesters</Name>
				<Min>1</Min>
				<Max>6</Max>
				<Step>1</Step>
			</Gene>
			<Gene index ="9" name="Excess Resource Level">
				<Name>ExcessResourceLevel</Name>
				<Min>0</Min>
				<Max>2000</Max>
				<Step>100</Step>
			</Gene>
			<Gene index ="10" name="Harvester Scout Recommendation Importance Multiplier">
				<Name>HarvesterScoutRecommendationImportanceMultiplier</Name>
				<Min>0</Min>
				<Max>40</Max>
				<Step>5</Step>
			</Gene>
			<Gene index ="11" name="Defense Lethality Coverage Rule">
				<Name>DefenseLethalityCoverage</Name>
				<Min>0</Min>
				<Max>10</Max>
				<Step>1</Step>
			</Gene>
			<Gene index ="12" name="Distance to Move Attack">
				<Name>DistanceToMoveAttack</Name>
				<Min>1</Min>
				<Max>20</Max>
				<Step>1</Step>
			</Gene>
			<Gene index ="13" name="Percentage of units to build randomly">
				<Name>UnitProductionRandomPercent</Name>
				<Min>1</Min>
				<Max>10</Max>
				<Step>1</Step>
			</Gene>
			<Gene index ="14" name="Predicted Attack Strength To Launch Attack">
				<Name>PredictedAttackStrengthNeededToLaunchAttack</Name>
				<Min>0</Min>
				<Max>4</Max>
				<Step>1</Step>
			</Gene>
			<Gene index ="15" name="Minimum Attack Lethality">
				<Name>MinimumLethality</Name>
				<Min>0</Min>
				<Max>1500</Max>
				<Step>50</Step>
			</Gene>
			<Gene index ="16" name="Attack Lethality Step">
				<Name>LethalityStep</Name>
				<Min>0</Min>
				<Max>500</Max>
				<Step>50</Step>
			</Gene>
			<Gene index ="17" name="Percentage of Vehicle to Produce for Distribution">
				<Name>PercentageOfVehiclesToProduceForDistribution</Name>
				<Min>5</Min>
				<Max>95</Max>
				<Step>5</Step>
			</Gene>
                        <Gene index ="18" name="Earned Resources Threshold for Building Resource Gatherers">
				<Name>EarnedResourcesThreshold</Name>
				<Min>0</Min>
				<Max>10000</Max>
				<Step>500</Step>
			</Gene>
		</Genes>
	</Chromosome>
        </Chromosomes>