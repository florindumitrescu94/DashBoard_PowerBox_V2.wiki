# Introduction 

## Prerequisites 
 
  Now, that we have built the device, we need to program the Arduino, so it can communicate with the computer.    
For this, we will need to install the Arduino IDE found [here](https://www.arduino.cc/en/software). Download the most recent Arduino IDE Version. 

After downloading and installing the IDE, you will need to install the DHTStable.h library from the Library manager. Go to Sketch > Include Library > Manage libraries, then search "DHTStable". Install the most recent version (1.1.2 as of the time I am making this tutorial).

You might also need to install CH340 drivers. If you are running Windows 11, you might have trouble connecting an older version of the Nano board, so you can go [here](https://oemdrivers.com/usb-ch340) and look for the most recent drivers. 

## Prepare code

After all the prerequisites are installed, create a new Arduino sketch and, copy the code from the [DashBoard_PowerBox_V2.ino](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/blob/master/DashBoard_PowerBox_V2_Arduino/DashBoard_PowerBox_V2.ino) file and paste it in your sketch. 

Now it's time to make some changes in the code to fit your components.   

 
First,we need to set the vdiv_100k and vdiv_10k constants with the values we have previously measured: 

![image](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/assets/16653100/ca78a842-74ef-4291-9f9a-555522ff782b) 

Then, we need to set the beta value and the nominal resistance of our NTC probes in the ntc_beta and ntc_ohm constants. Mine have a beta value of 3380 and 10k at 25C. If yours are different (usually, the place you buy the probes will mention the beta value and nominal resistance), you need to change these values with the correct ones for the probes you bought.    

Now, we set the values for ref_ohm1 and ref_ohm2 constants, as previously measured.

![image](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/assets/16653100/b9ffcf73-99b9-4544-bfd2-8fcdcd030956)

 
