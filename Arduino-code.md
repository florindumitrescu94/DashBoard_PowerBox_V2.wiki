# Introduction 

## Prerequisites 
 
  Now, that we have built the device, we need to program the Arduino, so it can communicate with the computer.    
For this, we will need to install the Arduino IDE found [here](https://www.arduino.cc/en/software). Download the most recent Arduino IDE Version. 

After downloading and installing the IDE, you will need to install the DHTStable.h library from the Library manager. Go to Sketch > Include Library > Manage libraries, then search "DHTStable". Install the most recent version (1.1.2 as of the time I am making this tutorial).

You might also need to install CH340 drivers. If you are running Windows 11, you might have trouble connecting an older version of the Nano board, so you can go [here](https://oemdrivers.com/usb-ch340) and look for the most recent drivers. 

## Prepare code

After all the prerequisites are installed,either download the arduino file or create a new Arduino sketch and, copy the code from the [DashBoard_PowerBox_V2.ino](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/blob/master/DashBoard_PowerBox_V2_Arduino/DashBoard_PowerBox_V2/DashBoard_PowerBox_V2.ino) file and paste it in your sketch. 

Now it's time to make some changes in the code to fit your components.   

 
First,we need to set the vdiv_100kand vdiv_10k constants with the values we have previously measured: 


Then, we need to set the beta value and the nominal resistance of our NTC probes in the ntc_beta and ntc_ohm constants. Mine have a beta value of 3380 and 10k at 25C. If yours are different (usually, the place you buy the probes will mention the beta value and nominal resistance), you need to change these values with the correct ones for the probes you bought.    

Now, we set the values for ref_ohm1 and ref_ohm2 constants, as previously measured.

Lastly, we need to set the correct variant of the ACS Sensor and tune the reading. This will determine the resolution of the current reading (but also the headroom) and ensure accurate reading.

### Tuning ACS reading. 

Since all components have a margin of error, the ACS sensor will have one, too. The line in the code that calculates the current is this:    
`AMP_AVERAGE[AVERAGE_COUNT] = (ACS_Bias - ((CURRENT_SAMPLE_SUM/150)*(5.0/1024.0))) / ACS_resolution;`   


Notice the first variable in this formula: ACS_Bias.    

Since the ACS712 sensor can read both positive and negative currents, the bias voltage (the voltage that comes out of pin 3 of the chip) is roughtly 2.5V.  As we have mounted the chip so that the current flows from pins 3 and 4 to pins 1 and 2, the voltage output on pin A1 will decrease as the current increases. Therefore, we need to subtract this value from the bias voltage to get the correct current value. However, due to manufacturing errors and component tolerances, this bias voltage will not always be exactly 2.5V.    
As this can offset the current reading, we need to measure and tune this value so that the current reading 0 when no current flows through the sensor.     
To do this, we can measure the voltage coming out of pin 3 with a precise voltmeter and replace this value in our constants 

Once all the values have been set, the //CONSTANTS portion of your code should look like this: 

![image](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/assets/16653100/80f1ddb8-41f1-4736-9f0d-c3cf623d7f82)


# Uploading the code

## Connect the board

Once the code has been prepared, we can upload it to the Arduino board. Connect your Arduino to the computer using a USB cable.
In the Arduino IDE, click on the Boards list and select the "Unknown" option.   

![image](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/assets/16653100/6d423253-1310-4cfc-a8ea-86c68163d68f)


Once the pop-up window appears, search and select Arduino Nano from the list and select the correct COM port.

![image](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/assets/16653100/db6f0437-755a-436b-95c0-4ab797852a40)

In the Tools tab, you should see these selections: 

![image](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/assets/16653100/17edc064-f93d-45a5-aa11-ba70e090b06c)

Press the Compile button first to check for any syntax errors in the code, then click Upload.   
Once completed, the message at the bottom should say Done Uploading. 

## Error uploading

You might have some errors when uploading the code.   

### DHTStable library is not found.

You need to install the DHTStable library (please see the Prerequisites section of this page). If you've already installed the library, try to restart the Arduino IDE, or install a different version. 

### Upload timed out

There might be a chance that your board uses the Old Bootloader. In this case, you need to tell the Arduino IDE to use the Old bootloader by selecting it here, in the Tools tab: 

![image](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/assets/16653100/63ed83b2-914d-476e-8b3b-52671e976b87)

### Error uploading to the board

If you get this error, you might have something else connected to that COM port, or you have selected an incorrect COM port. A situation I have encountered is that, whenever I have Cura open, it somehow blocks the port my Arduino is connected to, possibly because my 3D printer has the same COM port assigned to it. Tried closing all other applications, check the COM port and try again. 

To easily determine which COM port your Arduino is connected to, open Device Manager and expand the Ports (COM & LPT) section. Then disconnect your Arduino. Note which COM port has dissapeared. Connect it again and note the new COM port. That will be your Arduino's COM port. 

![image](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/assets/16653100/ef995a99-78a2-40ca-a8f4-76d467bff287)
  


 
