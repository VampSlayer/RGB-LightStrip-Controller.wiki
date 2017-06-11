Welcome to the RGB-LightStrip-Controller wiki!

Parts you will need:

1) Any Raspberry Pi
2) Bread Board or printed version of the PCB in LED_RaspPi.rar - http://imgur.com/fmiQb67
3) RGB LED light strips - Got mine on Ali Express - https://goo.gl/K7K5i4 
4) 12V Power Supply(Above strips come with one)
5) 3 MOSFETs - (e.g IRLZ34N) - https://goo.gl/78tcYt
6) Jumper wires to connect breadboard to Raspberry Pi
7) Header connectors if you are using the printed PCB

Electronics setup
If you are using the printed PCB you will need to solder the headers and the Mosfets. Once complete you should have something looking like : http://imgur.com/RqW37Qv 

If you are using the breadboard i.e. for still protopyping you will need to arrange the wires and the mosfet according to these diagrams : http://imgur.com/zqukXlC . Your breadboard should like this : http://imgur.com/WwWYx3D 

In short the Mosfets need to be connected to one of the pins of the LED strips, grounds need to be connected to the same ground and the Mosfets also need to be connected to the raspberry PI. 

Program setup
Setup the IOT controller you will need Raspbian and Python installed. 