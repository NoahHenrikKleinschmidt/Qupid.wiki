Usually there is more than one replicate that is measured for each experimental condition. This program expects an input for the number of replicates within each group of replicates.

### Two types of replicates are possible: equal replicates or unequal/specified replicates

![image](https://user-images.githubusercontent.com/89252165/130326624-c0f3a819-616f-4691-95df-73630f4c874a.png)

If all groups have the same number of replicates an integer input is sufficient to group the dataset. 

![image](https://user-images.githubusercontent.com/89252165/130326725-a7df591d-cf0d-43f0-aef5-3d570008313a.png)

Alternatively, if the groups of replicates do not contain the same number of entries (for instance because you wish to eliminate outliers), a list of each replicate number has to be specified. Notice that you will have to specify a replicate number for each group within your dataset, even if this means repeating the same number several times in a row. It is also necessary that you adjust the input file to fit the number of rows (= sum of all replicates) – i.e. you must remove the rows that you do not want to include for your analysis.

![image](https://user-images.githubusercontent.com/89252165/130326842-f5ee6255-a46d-470a-be79-ffc34c88e6ab.png)

