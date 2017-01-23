Right now, we base our unit production on a vehicle to infantry distribution. However, within these categories, we don't have any logic that tells us what specific vehicles/infantry units to produce. We should implement some logic so that we have a well rounded and effective group of units when issuing an attack.

The following data will be logged to compile the information necessary to know what units are "best":

* Attacking unit (string)
* Damaged unit (string)
* Damage (int)
* Was damaged unit killed (bool)

    Example data pulled from a single game can be viewed [here](https://github.com/jsoberg/ESU_OpenRA/files/725290/UnitDamagaDataLogExample_r1.xlsx).

When the game starts up (and possibly on an interval), an asynchronous task can be launched to query for all of this data and compile a unit distribution that can be used when choosing individual units to produce. It may be useful to add more information than this for statistic purposes.

Work for this will be tracked in [Issue #54](https://github.com/jsoberg/ESU_OpenRA/issues/54).
