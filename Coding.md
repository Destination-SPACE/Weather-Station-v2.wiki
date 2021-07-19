# How to modify wxCode_Explained.ino

The weather station code is fairly simple to modify. The main parameters that can be modified are the intervals between data collections, the units that the data is collected in and displayed, and changing the file name. Below will be an overview of how to change these parameters.

## Change data collection intervals
To change the intervals the data is collected you can change the number in the variable **delayTime**. This value is in milliseconds. It is recommended to change this value in intervals of **1/8** of a second **(125ms)** to make it easier to read data.

If you plan on collecting data for only a short duration of time, then a smaller interval between data points is best. If you plan on collecting data for several hours or overnight then it is recommended to make the interval larger.

## Changing units
To change the units on the weather station there are a few steps to follow. If all you would like to do is change the temperature to Fahrenheit then simply change **readTempC** to **readTempF** in both the **myFile** section and the display section of **void loop**. Make sure to change **" C"** to **" F"** in the display section too.

To change the pressure to a different unit you will have to preform some basic math. To change **Pascals** to **Bars** then simply divide the pressure by 100,000 as shown below.

```myFile.print(BME.readFloatPressure(), 0 / 100000)```

```display.print(BME.readFloatPressure(), 0 / 100000)```

Below are other conversion factors. Switch the one you choose to use using the syntax above.

mmHg: / 133.322

inHg: / 3386.389

atm: / 101325

## Changing file name
To change the file name change **datalog.csv** at the beginning of **void loop** to the name you choose. Make sure the file is either .csv or .txt.