Page is being created to hold results of runs.  Ideally, results should be in Excel (*.xlsx) files.

Run 4, 100 population run, using AVG(FitValue) as a fitness function, only map is fixed, spawn point/faction are random

Run 8, 100 population, allowed to run for 100 generations, using AVG(FitValue)/STD(FitValue)*(Avg(FitValue)/1000) as fitness function, map, spawn point, and faction are all fixed for this run

Run 16, fitness=marmels, faction=russia, SpawnPoint=0, Pop=100, SelectMethod=Rank, Results are on the drive as raw, as a chromosome/gen with the accumulated to that point Avg,STD,Count fit results (These are the inputs to the Marmel fitness function. I'll need to create a UDF in MYSQL to calculate the Marmel in a SQL result set. 

All result sets stored/shared at:
[Results Storage](https://drive.google.com/folderview?id=0BwxDk7Qh1D31Q3A3NDNRT2M4R1k&usp=sharing)
MYSQL db  can be accessed by mensoid79.ddns.net:13306
web address now updated to JeffGreener.ddns.net:13306
DB:mydb
user:OpenRaReader
pass:!OpenRaReader1

Status updates can be accessed by web page at:
[OpenRa_Server](http://mensoid79.ddns.net:10080)