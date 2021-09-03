# Welcome to the Weather-Station wiki!

### What is the Destination Weather Station?
The Destination Weather Station is a Arduino based weather station that collects, displays, and stores temperature, pressure, and humidity data. This weather station runs on a Seeeduino XIAO by Seeed Studio and uses a custom BME280 weather sensor module to collect data. This data is then saved on a MicroSD card so data can easily be ported to the users computer.

**Note: Some images are out of date. Please read instructions to build the kit correctly.**

## Getting Started
Each kit comes with all the materials needed to get started with your Destination Weather Station. Provided in each kit are

1. Seeeduino XIAO
2. BME280 sensor
3. OLED display
4. MicroSD card module
5. AA battery case
6. Breadboard
7. MicroSD card
8. AA batteries
9. USB-C cable
10. MicroSD card adapter
11. Jumper wires

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/parts.jpg)

## Soldering

Some kits may not come with a soldered XIAO or microSD card module. the XIAO uses the two 7 pin headers (these ones are a little shorter) and the microSD card module uses the 6 pin header.

## Section 1: Laying Out Components
Breadboards are a common tool used to prototype electronic circuits. They have several *busses* that are used to electrically connect sets of sockets together to allow the current in the circuit to be distributed across several sockets. Below is an image of how these busses are connected on a standard 30 row breadboard. Each socket in a breadboard has a unique name using the corresponding column (a-j) and row (1-30). For example hole **c1** is located in the third column and in the first row. This convention will be used going forward.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/Breadboard_diagram.jpg)

Begin by grabbing your Seeeduino XIAO, BME280, OLED display, microSD card module, and breadboard. Orientate your breadboard with the the letters at the top as shown in the image below.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8180.jpg)

Start by taking your Seeeduino XIAO and orientating it where the USB-C connector is facing away from you. Insert the **top left** pin into hole **c1** on your breadboard and the **top right** pin into the **g1** hole. Your breadboard should look like the image below.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8187-2.jpg)

Next take your OLED display and orientate it to where the pins are facing **your right**. Insert the **GND** pin into hole **h12** and insert the **SDA** pin into hole **h15**. Your breadboard should look like the image below.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8188.jpg)

Now take your BME280 sensor and orientate it to where the pins are facing **your left**. Insert the **GND** pin into hole **b20** and insert the **SCL** pin into hole **b23**. Your breadboard should look like the image below.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8189.jpg)

Finally take your microSD card module and orientate it to where the pins are facing **your right**. Using the image below of the pin layout insert the **GND** pin into hole **f25** and insert the **3v3** pin into hole **f30**. 

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8191.jpg)

Your breadboard should look like the image below.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8190.jpg)

## Section 2: Wiring
Next we will be wiring together your weather station. Each wire will connect a pin on a component to a corresponding pin on the XIAO microcontroller. The XIAO microcontroller uses several protocols and interfaces, if you would like to learn more about the XIAO click [here](https://wiki.seeedstudio.com/Seeeduino-XIAO/) and if you want to learn more about the SAMD21G18 microcontroller click [here](https://github.com/Destination-SPACE/Weather-Station-v2/blob/main/documents/ATSAMD21G18A-MU-Datasheet.pdf) for the datasheet. Below is a schematic of how the wires are connected in this project. Do not worry if this is confusing, the steps below are more than enough to wire your weather station.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/schematicFixed.png)

### OLED Display
1. Connect a wire from hole **h1** (5V) to **i12** (VCC)
2. Connect a wire from hole **h2** (GND) to **i13** (GND)
3. Connect a wire from hole **b6** (SCL) to **i14** (SCL)
4. Connect a wire from hole **b5** (SDA) to **i15** (SDA)

Your breadboard should look like the image below.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8192.jpg)

### BME280 Sensor
1. Connect a wire from hole **i2** (GND) to **a20** (GND)
2. Connect a wire from hole **h3** (3V3) to **a21** (3V3)
3. Connect a wire from hole **a5** (SDA) to **a22** (SDA)
4. Connect a wire from hole **a6** (SCL) to **a23** (SDA)

* Please ensure all connections are correct. This sensor has no hardware to protect against overvoltage is susceptible to breaking easily if the power pins are connected to the microcontroller incorrectly.

Your breadboard should look similar to the image below.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8193.jpg)

### MicroSD Card Module
1. Connect a wire from hole **j2** (GND) to **g25** (GND)
2. Connect a wire from hole **h5** (MISO/SDI) to **g26** (MISO/SDI)
3. Connect a wire from hole **h6** (SCK/CLK) to **g27** (CLK)
4. Connect a wire from hole **h4** (MOSI/SDO) to **g28** (MOSI/SDO)
5. Connect a wire from hole **b4** (D3) to **g29** (CS)
6. Connect a wire from hole **i3** (3V3) to **g30** (3v3)

Your breadboard should similar to the image below.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8194.jpg)

Your weather station is now fully wired and ready to be programmed. In the next step we will upload code to your weather station

## Section 3: Programming
One of the benefits of using a XIAO as our microcontroller is that is supports a bootloader where you can drag and drop pre-compiled scripts onto it directly through your file manager like a flash drive! This makes getting started with the XIAO simple and can easily be done on Windows, Mac, and Chrome systems. In order to upload pre-compiled code to your XIAO you need to first put it in bootloader mode.

* If you would like to program your weather station using Arduino IDE see [Setting up IDE](https://github.com/Destination-SPACE/Weather-Station-v2/wiki/Programming-the-Seeeduino-XIAO-in-Arduino-IDE)

### Entering Bootloader Mode
To enter bootloader mode begin by connecting your weather to your computer using your USB-C cable. Next you must short the reset pins twice in succession as shown in the GIF below. Only shorting the reset pins once will reset the XIAO, starting the code from the beginning.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/XIAO-reset.gif)

### Uploading Files to  the XIAO

Once your enter bootloader mode on your XIAO a window should open on your computer showing the file directory of your XIAO. To upload a script to your XIAO simply drag and drop a UF2 (USB Flashing Format) file into the XIAOs directory as shown in the GIF below. The flashdrive provided with your kits contains the UF2 file needed for this camp. Once the file is uploaded to your XIAO the window will close and the script will run on your weather station.

### Insert GIF of XIAO uploading

That is all that is needed to program your weather station. If you would like to change the code to a different UF2 file follow the steps above. More up to date files can be found [here](https://github.com/Destination-SPACE/Weather-Station/tree/main/code). Additionally if you would like to upload Arduino.ino files to your XIAO follow the instructions [here](https://github.com/Destination-SPACE/Weather-Station/tree/main/Arduino-programming).

## Section 4: Connecting Batteries
Next we will begin by inserting the microSD card into the microSD card module on your weather station. This is a necessary step that must be completed **before** your weather station is connected to power.

### Inserting the MicroSD Card
To insert the microSD card begin by orientating it to where the contacts are facing down and away from you. Then insert the card into the slot. The microSD card will only go in about halfway. Once the card is inserted the batteries can be connected. See the image below.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8195.jpg)

### Connecting Battery Case

The battery case is used to power the weather station when it is not connected to your computer. Begin by inserting your batteries in the correct orientation shown below. To connect the batteries to your weather station take the 1.25mm JST connector on your weather station and insert it into the matching JST receptacle. It should only connect in one direction, see GIF below. Take care when handling the JST connectors as to not damage the connections to the battery case or the XIAO.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/MVI_8202_3.gif)

Once your batteries are connected to your weather station you should notice that the OLED display lights up and begins displaying the data being collected. Your weather station should look like the image below.

![](https://github.com/Destination-SPACE/Weather-Station/blob/main/assets/IMG_8168.jpg)

You have now successfully assembled and programmed your weather station. Below you can find example experiments, an introduction to interpreting your data, and coding your own custom programs for your Destination Weather Station. 

[Experiments](https://github.com/Destination-SPACE/Weather-Station/tree/main/experiments)

[Data Analytics](https://github.com/Destination-SPACE/Weather-Station/tree/main/data-analytics)

[Arduino Programming](https://github.com/Destination-SPACE/Weather-Station/tree/main/Arduino-programming)

If you have any questions about what was covered above or in any other section of this repository, feel free to reach out to Austin Gleydura at austingleydura@pm.me
