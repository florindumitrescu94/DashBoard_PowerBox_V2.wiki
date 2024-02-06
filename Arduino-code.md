# Introduction 

## Prerequisites 
 
  Now, that we have built the device, we need to program the Arduino, so it can communicate with the computer.    
For this, we will need to install the Arduino IDE found [here](https://www.arduino.cc/en/software). Download the most recent Arduino IDE Version. 

After downloading and installing the IDE, you will need to install the DHTStable.h library from the Library manager. Go to Sketch > Include Library > Manage libraries, then search "DHTStable". Install the most recent version (1.1.2 as of the time I am making this tutorial).

You might also need to install CH340 drivers. If you are running Windows 11, you might have trouble connecting an older version of the Nano board, so you can go [here](https://oemdrivers.com/usb-ch340) and look for the most recent drivers. 

## Prepare code

After all the prerequisites are installed, create a new Arduino sketch and, copy the code from the [DashBoard_PowerBox_V2.ino](https://github.com/florindumitrescu94/DashBoard_PowerBox_V2/blob/master/DashBoard_PowerBox_V2_Arduino/DashBoard_PowerBox_V2.ino) file and paste it in your sketch. 

Now it's time to make some changes to fit your components
 
