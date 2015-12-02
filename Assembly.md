# Arduino Doorbell Alert System (ADAS)

## Assembly

### Parts List

* Arduino UNO x 2
* Breadboard x 3 (one needs to be [mini](https://www.sparkfun.com/products/12043))
* [Photo cell](https://www.sparkfun.com/products/90880)
* [5V Relay](https://www.parallax.com/product/27115)
* [RF Link 433MHz Transmitter](https://www.sparkfun.com/products/10534)
* [RF Link 433MHz Receiver](https://www.sparkfun.com/products/10532)
* LED x 3 (one red, two yellow)
* 220 Ohm resistors x 3
* 470 Ohm resistors x 3
* 10K Ohm resistor
* Receptacle x 2
* [Ground Pigtails x 2 (link is a 25 ct. for information purposes only)](http://www.lowes.com/pd_158077-1781-GGP-1282_1z0yt4n__?productId=4578460&pl=1)
* [Outlet Boxes x 2](http://www-public.tnb.com/ps/fulltilt/index.cgi?part=4SDW12)
* [RS 12 Outlet Box Cover](http://www-public.tnb.com/ps/fulltilt/index.cgi?part=RS12)
* [Blank cover](http://www.lowes.com/pd_55761-427-8752_1z0yt4x__?productId=3129183&pl=1&Ntt=box+cover)
* [Utility Box](http://www-public.tnb.com/ps/fulltilt/index.cgi?part=5835112)
* [Utility box receptacle cover](http://www.lowes.com/pd_70955-427-864X___?productId=3129399&pl=1&Ntt=utility+box+receptacle+cover)
* [1/2 in. Rigid Nipple](http://www.lowes.com/pd_108585-15527-44360___?productId=3389352&pl=1&Ntt=rigid+nipple)
* [1/2 in. Chase Nipple](http://www.lowes.com/pd_54734-15527-49202___?productId=1092475&pl=1&Ntt=rigid+nipple)
* [1/2 in. Lock Nut x 5](http://www.lowes.com/pd_75443-15527-49101_1z0yt4x__?productId=1100173&pl=1&Ntt=lock+nut)
* CPU power cables x 2
* Means of fastening CPU power cables to outlet boxes ([these work](http://www.lowes.com/pd_114477-15527-45501___?productId=1004987&pl=1&Ntt=mc+connectors))

For the purposes of this prototype, I used the following doorbell kit:  

[Utilitech White Doorbell Kit](http://www.lowes.com/pd_72914-85538-UT-27103-02_1z0vidf__?productId=50237321&pl=1&Ntt=doorbell)

For installing ADAS in a home, verify the voltage output of the bell transformer and purchase a compatible doorbell button.

### Assembly

#### Transformer

1. Affix the transformer to one of the outlet boxes using a 1/2" knock out and the provided lock ring.  

![Attach the transformer to the outlet box](pictures/bell-transformer1.JPG)  

2. Strip back a generous amount of insulation from a CPU power cable and attach it to the box.  

![Attach a power cable to the outlet box](pictures/bell-transformer2.JPG)  

3. Tap the ground (green), neutral (white), and line (black) wires with wire nuts, including pigtails from one of the receptacles.  

![Tap circuit with wire nuts, including receptacle](pictures/bell-transformer4.JPG)  

4. Attach the RS 12 cover to the receptacle and close the box.  

5. Plug the CPU cable into a live outlet.  

6. Check the receptacle with a meter or receptacle tester to make sure you wired it correctly.  

![Attach cover to receptacle, plug power cable into live outlet, test receptacle](pictures/bell-transformer5.JPG)  

7. Check the transformer by touching the terminals with test leads.  

![Check the transformer by touching the terminals with test leads](pictures/bell-transformer6.JPG)  

8. Assemble the UT box and 2nd outlet box and power cable with the rigid nipple between them. Be sure to use lock nuts on both the inside and outside of each box. Use the chase nipple for the outlet box on the opposite side of the UT box with the threads on the inside.  

![Assemble the UT box, outlet box, with rigid nipple between. Chase nipple goes opposite the UT box](pictures/rx-box1.JPG)  

![Side of outlet box opposite UT box with chase nipple](pictures/rx-box2.JPG)  

9. Attach the 2nd receptacle to the ground and neutral wires in the UT box. Run a length of wire from the line side (gold) of the receptacle, through the chase nipple, into the outlet box, and attach to the Normally Open (NO) terminal of the relay. Attach the line terminal of the relay to the feed coming in from the power cable. Since the relay has exposed solder joints on its bottom and the outlet box is metal, you will need some way to insulate it from the box.  

![Connect the feed from the power cable to the line side of the relay, relay Normally Open terminal to line side of receptacle, insulate the bottom of relay board from metal outlet box](pictures/rx-box3.JPG)  

10. Close up the UT box. Notice I have one tap between the relay and outlet. This is for a 5x20 5A 125V fuse. [Radio Shack](https://www.radioshack.com/products/radioshack-5-amp-in-line-fuse-holder-for-5x20mm-fuses?variant=5717205765) is supposed to carry an inline fuse holder, but I could not find one in stock locally. Attach wires of your choosing to the S (Signal), + (5V), - (GND) pins of the relay and run them through the chase nipple and outside the box. This is necessary to interface Arduino pins. I used F/F jumper wires.  

![Close UT Box, attach wires to relay and run through chase nipple to outside of box](pictures/rx-box4.JPG)  

[On to setting up the boards](https://github.com/dsiver/ADAS/wiki/Boards)