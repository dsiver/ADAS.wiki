# Arduino Doorbell Alert System  

## Boards  
Both boards are assembled with [Arduino UNO R3's](https://www.arduino.cc/en/Main/ArduinoBoardUno). Any Arduinos with ATmega328P processors will work, provided they have enough pin outs. The sketches will compile and run on [Arduino Pro Mini's](https://www.arduino.cc/en/Main/ArduinoBoardProMini) as well.

---

### Transmitter  
[RF Link transmitter datasheet](http://cdn.sparkfun.com/datasheets/Wireless/General/TWS-BS-3_433.92MHz_ASK_RF_Transmitter_Module_Data_Sheet.pdf)  

Looking at the front of the transmitter board, the side with the round metal plate, the pinout from left to right is:  
1. GND  
2. Data In (Digital pin 5)  
3. Vcc  
4. Antenna  

![Transmitter](pictures/tx-board.JPG)

---

### Opto Isolator  

I used the following breadboard to assemble this circuit:
![Mini breadboard](pictures/parts-small-breadboard.JPG)  

To interface the photo resistor, consider this informative tutorial from Adafruit:
![Adafruit photo resistor guide](https://learn.adafruit.com/photocells/using-a-photocell)

![Opto isolator on mini breadboard, front](pictures/tx-opto1.JPG)  

![Opto isolator on mini breadboard, back](pictures/tx-opto2.JPG)  

![Opto isolator attached to breadboard](pictures/tx-opto4.JPG)  

![Opto isolator attached to doorbell solenoid](pictures/tx-opto5.JPG)  

---

### Receiver  
[RF Link receiver datasheet](http://cdn.sparkfun.com/datasheets/Wireless/General/RWS-371-6_433.92MHz_ASK_RF_Receiver_Module_Data_Sheet.pdf)
![Receiver](pictures/rx-board.JPG)  

Looking at the front of the receiver board, the side with the trim potentiometer and copper coil, the pinout from left to right is as following:  
1. GND  
2. Digital Out (to digital pin 3)  
3. Linear Out (unused)  
4. Vcc  
5. Vcc  
6. GND  
7. GND  
8. Antenna  

I connected all pins except for 3 and 8 to the Arduino.