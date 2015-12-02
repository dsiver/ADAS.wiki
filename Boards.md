# Arduino Doorbell Alert System  

## Boards  
Both boards are assembled with [Arduino UNO R3's](https://www.arduino.cc/en/Main/ArduinoBoardUno). Any Arduinos with ATmega328P processors will work, provided they have enough pin outs. The sketches will compile and run on [Arduino Pro Mini's](https://www.arduino.cc/en/Main/ArduinoBoardProMini) as well.  

I placed 470 Ohm resistors between component and Arduino digital pin connections.

---

### Transmitter  
![RF Link 433MHz Transmitter](https://camo.githubusercontent.com/d7f3219e114cea208c6582f29cd91771db20ab2e/68747470733a2f2f646c6e6d6839697036763275632e636c6f756466726f6e742e6e65742f696d616765732f70726f64756374732f312f302f352f332f342f31303533342d3031615f6d656469756d2e6a7067)  
[RF Link transmitter datasheet](http://cdn.sparkfun.com/datasheets/Wireless/General/TWS-BS-3_433.92MHz_ASK_RF_Transmitter_Module_Data_Sheet.pdf)  

Looking at the front of the transmitter board, the side with the round metal plate, the pinout from left to right is:  

1. GND  
2. Data In    
3. Vcc  
4. Antenna  

For the antenna length, I used this online [antenna length calculator](http://www.csgnetwork.com/antennagenericfreqlencalc.html). I trimmed a piece of solid copper wire to ~6.5 inches and stuck it directly into the breadboard.  

#### Connections  

![Transmitter](pictures/tx-board.JPG)  

| Transmitter Pin | Description |
| --- | --- |
| 1 | GND |
| 2 | Data Out |
| 3 | 5V |
| 4 | Antenna |

| Arduino Pin | Device Pin |
| --- | --- |
| A0 | Photo cell - |
| D4 | Transmitter Indicator LED + |
| D5 | Transmitter Pin 2 |

---

### Opto Isolator  

Because the transformer outputs ~24VAC and ~12VAC is coming off the terminals of the bell solenoid, we must convert this output to something safe and usable for an Arduino. One approach would be to convert the AC voltage to DC and land it on a pin. However, that would have required trips to stores selling electronics components during the Thanksgiving holiday week, not something I was willing to do. Another approach would be purchasing an opto isolator, also requiring a trip to a store or waiting for a delivery. Since I had a spare doorbell button, which includes a lamp capable of running off 24VAC, a photo cell, and a 10K Ohm resistor, I opted (pun intended) to make my own isolator.  

In the video below, you can see what happens when I connect the lamp to the bell solenoid terminals and press the button to ring the doorbell:  

<a href="http://www.youtube.com/watch?feature=player_embedded&v=Se1R7xp_M-Q
" target="_blank"><img src="http://img.youtube.com/vi/Se1R7xp_M-Q/0.jpg" 
alt="ADAS in action" width="700" height="525" border="10" /></a>  

I used the following breadboard to assemble this circuit:  

![Mini breadboard](pictures/parts-small-breadboard.JPG)  

To interface the photo resistor, consider this informative tutorial from Adafruit:  
[Adafruit photo resistor guide](https://learn.adafruit.com/photocells/using-a-photocell)  

To eliminate interference from ambient light, enclose the photo resistor and lamp assembly in an opaque box of some kind, preferably black. I set the threshold in the sketch high enough to accommodate for ambient light, but your results may vary.  

Across from the photo resistor, I connected the lamp out of the spare doorbell button to a long enough lead of wire to exit the box and attach to the terminals of the bell solenoid. Even though the voltage from the transformer is halved after the solenoid, it is sufficient enough to run the lamp and make it bright enough for the photo cell to detect if the two are facing one another in close proximity.    

![Opto isolator on mini breadboard, front](pictures/tx-opto1.JPG)  

![Opto isolator on mini breadboard, back](pictures/tx-opto2.JPG)  

![Opto isolator attached to breadboard](pictures/tx-opto4.JPG)  

![Opto isolator attached to doorbell solenoid](pictures/tx-opto5.JPG)  

Connect the lamp to the terminals of the doorbell solenoid with the leads you soldered to the lamp's board, polarity does not matter.  

---

### Receiver  
![RF Link 433MHz Receiver](https://cdn.sparkfun.com//assets/parts/5/1/0/2/10533-01a.jpg)  
[RF Link receiver datasheet](http://cdn.sparkfun.com/datasheets/Wireless/General/RWS-371-6_433.92MHz_ASK_RF_Receiver_Module_Data_Sheet.pdf)  

Looking at the front of the receiver board, the side with the trim potentiometer and copper coil, the pinout from left to right is as following:  

| Receiver Pin | Description |
| --- | --- |
| 1 | GND |
| 2 | Digital Out |
| 3 | Linear Out |
| 4 | 5V |
| 5 | 5V |
| 6 | GND |
| 7 | GND |
| 8 | Antenna |

##### Relay  
![5V Relay](https://www.parallax.com/sites/default/files/styles/full-size-product/public/27115.png?itok=boF3QYDg)  

| Relay Pin | Description |
| --- | --- |
| S | Signal In |
| + | 5V |
| - | GND |

![Receiver](pictures/rx-board.JPG)  

Since I chose to use F/F jumper wires from the relay, I can connect it to the breadboard with F/F jumpers.  

##### Arduino Connections  

| Arduino Pin | Device Pin |
| --- | --- |
| D2 | Receiver Indicator LED |
| D3 | Receiver Pin 2 |
| D6 | Relay Indicator LED + |
| D7 | Relay S |

[Source Code](https://github.com/dsiver/ADAS/wiki/Sketches)