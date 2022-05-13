# WiFi Enabled Nurse Call  
Note: For local control - no internet required  
  
Use a Sonoff or other ESP8266 based WiFi relay  
  
An FTDI Cable must be hooked up to the device to reflash its firmware. It is also handy to use during configuration steps to monitor what is going on in the Console window.  
  
## Flash with Tasmota  
Use the PyFlasher program to reprogram the device with Tasmota firmware.  
  
More info at:
* [Tasmota Documentation](https://tasmota.github.io/docs/#/)  
* [PyFlasher](http://cummins-at.org/doku/lib/exe/fetch.php?media=custom:tasmota-pyflasher-1.0.exe)  
* [Sonoff binary image](http://cummins-at.org/doku/lib/exe/fetch.php?media=custom:sonoff.bin)  
  
Once programming is complete, cycle power to the device to exit boot mode.  
  
## Configure Network  
Use a phone or tablet to connect to the Sonoff Access Point. Choose to "login to network"  
  
Enter your access point name into “AP1 SSId” field and the network password into “AP1 Password” field. Click Save button.  
  
The device will now restart and join the access point you setup.  
  
## Configure to appear as Belkin WeMo single device  
  
Connect to the device's HTTP server from a phone or computer on the WiFi network. It may be helpful to get the IP number from a terminal program connected through the programming port to figure out what the device's IP number ended up being.  
  
00:00:04 HTP: Web server active on sonoff-5557 with IP address **192.168.0.32**  
  
You can also look in the devices list in your router.  
  
Main Menu → Configuration → Configure Other → Choose Belkin WeMo  
  
Assign Friendly Name as “Nurse Call”  
  
## Setup rule for automatic off timer  
Main Menu → Console  
  
Enter the following and press Enter:  
```  
Rule1  
  on Power1#state=1 do RuleTimer1 3 endon  
  on Rules#Timer=1 do power1 off endon  
```  
Rule sets are defined by using the Rule<x> command. After defining a rule set, you have to enable it (turn it on) using Rule<x> 1. Similarly you can disable the rule set using Rule<x> 0.  
## Wiring  
Wire with 2 1/4" jacks (in parallel) for nurse call setup  
## Pairing with Alexa  
Using the Alexa app, find new devices (outlet type)  
  
Use Command: "Alexa, turn on Nurse Call"  
  
Light on unit should come on for approximately 3 seconds and then turn back off.  


