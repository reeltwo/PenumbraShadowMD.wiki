## Pairing the PS3 Adapter

Connect your Bluetooth dongle. Power on the board.

**Penumbra Shadow MD - Mar  1 2023 - ESP: [2.0.5]**
**Bluetooth Library Started**
![PenumbraShadow](https://user-images.githubusercontent.com/16616950/222138288-fa705c40-30d6-44c4-9f04-fa349391178c.png)

Unplug the Bluetooth dongle and connect your PS3 controller via mini-USB cable. HOT SWAP while board is powered.

**BT Address of Last connected Device when FOOT PS3 Connected: ##:##:##:##:##:##**
**Assigning ##:##:##:##:##:## as FOOT controller.**

Unplug your PS3 controller and connect your second PS controller (dome controller)

**BT Address of Last connected Device when DOME PS3 Connected: ##:##:##:##:##:##**
**Assigning ##:##:##:##:##:## as DOME controller.**

Unplug your dome PS3 controller and connect the Bluetooth dongle. Power on your PS3 controllers. The pairing should be complete.

## Sabertooth/Syren
![PenumbraShadow](https://user-images.githubusercontent.com/16616950/222138313-3ed3fc68-7b7e-478d-a900-f9931c1d9a81.png)

Sabertooth and Syren are connected to Serial #4. Both the Sabertooth and Syren should be configured for packet serial. Sabertooth (foot motor) should be address 128. Syren should be address 129. Both motor controllers are connected to the same Serial #4 TX pin (RX pin not used). All should share the same GND connection as well.

## Marcduino

Marcduino controller can be connected to Serial #2

## Body Marcduino

Optional body Marcduino controller can be connected to Serial #3

## HCR Vocalizer

HCR Vocalizer, DFMini Player, or MP3 Trigger can be connected to pin 14 (TX) and pin 35 (RX) and GND.
* Pin 14 (TX) should be connected to pin RX on header J4 on the HCR vocalizer.
* Pin 35 (RX) should be connected to pin TX on header J4 on the HCR vocalizer.
* GND should be connected to GND on HCR vocalizer.

![PenumbraShadow](https://user-images.githubusercontent.com/16616950/222138443-e0b19b6c-eaad-48db-aeb7-49426e37d1c6.png)

## Controller Layout
![SHADOW_MD_Foot_Controller-1024x643](https://user-images.githubusercontent.com/16616950/222103873-824ff88e-91da-44a4-86a5-a53952a330aa.png)
![SHADOW_MD_Dome_Controller-1024x643](https://user-images.githubusercontent.com/16616950/222103898-37dd48a1-9947-49d7-92aa-f2999e0b421d.png)

