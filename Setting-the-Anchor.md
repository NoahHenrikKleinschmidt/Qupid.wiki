The Anchor describes the reference value for the first Delta Ct analysis (the reference within the same dataset). You may choose two pre-tailored or a custom value as your anchor. 

![image](https://user-images.githubusercontent.com/89252165/130327007-e123c05a-a2a5-47b5-8929-a0316b24ebb1.png)

### Grouped Anchor
By default the anchor is set to "grouped" which defines the _first entry of each group_ as the reference value for that group. Therefore, each group is treated separately from the other groups.

### First Anchor
You may also set the anchor to "first", in which case the _very first entry in the dataset_ (i.e. the first replicate of the first group) is set as the reference value for _all groups_. Therefore, all groups are analysed relative to the first group.

### Specified Anchor
If neither of these options are what you need, you may specify any numeric value as your reference. In this case all groups will be analysed using this reference.

![image](https://user-images.githubusercontent.com/89252165/130327105-940743a6-f19c-4208-8e8f-4f9b497f390e.png)
