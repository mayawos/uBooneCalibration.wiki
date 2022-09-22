The macros we need to run to generate final plots are the following

1. X_calibration_DataDrivenMap_plane2.C

   Generates `.root` files containing histograms of dQ/dx with respect to drift position and time. We mainly use position.

   ![TBrowser for the first x bin in a dQ/dx vs. x histogram for beamoff data on September 19](https://i.imgur.com/SSCdwIB.png)
   _TBrowser for the first x bin in a dQ/dx vs. x histogram for beamoff data on September 19_
   

2. MakePlotsX.C

   

3. MakeLifetimePlotsFromTable.C