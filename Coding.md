# How to modify wxCode_Explained.ino

The weather station code is fairly simple to modify. The main parameters that can be modified are the intervals between data collections, the units that the data is collected in and displayed, and changing the file name. Below will be an overview of how to change these parameters.

## Change data collection intervals
To change the intervals the data is collected you can change the number in the variable **delayTime**. This value is in milliseconds. It is recommended to change this value in intervals of **1/8** of a second **(125ms)** to make it easier to read data.

If you plan on collecting data for only a short duration of time, then a smaller interval between data points is best. If you plan on collecting data for several hours or overnight then it is recommended to make the interval larger.