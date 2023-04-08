## Introduction
The following will document how we setup our environment for testing the RFID access controller

## Materials Used
- LEXI Ultimate Full Waterproof RFID Keypad
- Cardboard Box
- Duct Tape
- Tekpower DC Power Supply
- Scissor 

## Setup Procedure
1. Mark place for access controller on the box and cut a small hole for the wiring with the scissors.
2. Feed wires through the hole and tape access controller to the box
3. Configure access controller wiring: red and purple wires connect to positive, black and brown connect to negative. 
4. Turn on power supply and set power to 12Vs
5. Test functionality by entering default password: 7890, should light up green and hang for a moment 

![signal-2023-04-07-143424](https://user-images.githubusercontent.com/59936853/230660762-cb3a95ae-05e1-4499-a6c9-f6b225d0db17.jpeg)


## Testing and Usage
### General Information
The LEXI access controller can store up-to 3000 users. New users can be registered by adding a EM-Micro RFID card. The approximate 125k RFID signal range is 2cm.

### User/Tag Registration
To register a new card with access controller, enter following into the keypad: `*` `881122` `#` `1` then swipe the card

To remove access with an RFID card, enter following into the keypad: `*` `881122` `#` `4` then swipe the card

### Cloning
After registering an EM-Micro RFID tag with the access controller, Flipper Zero was used to read the tag. 

![signal-2023-04-07-153043_002](https://user-images.githubusercontent.com/59936853/230666460-fe4aaa7f-f172-47d5-b720-c6910ed77d3c.jpeg)

The tag was then wrote to a blank RFID card using this information. Flipper shows that the two cards are identical to one another, with the card even being improperly identified as an EM-Micro. 

![signal-2023-04-07-153043_003](https://user-images.githubusercontent.com/59936853/230667278-7a19d804-8768-4849-a8ee-9a8f9924d3e5.jpeg)

The access controller allowed access with the cloned EM-Micro. The flash of green shows that the tag was read followed by constant green light means that access was granted.

![signal-2023-04-07-153426](https://user-images.githubusercontent.com/59936853/230666845-e0d9430f-c0e2-48ae-81c9-9c0e2cf75836.gif)

After unregistering the original tag, neither tag was able to be granted access. The flash of green shows that the tag was read  followed by flashing red light means that access was not granted.

![signal-2023-04-07-154505](https://user-images.githubusercontent.com/59936853/230668466-37b33ba1-7892-418b-b56f-5b207e3187d6.gif)

### Manual UID Addition/Bruteforce
New RFID cards can be saved and emulated with Flipper Zero without reading a physical card. For this test, a EM-Micro was added with the UID for the RFID_AC_01 tag that is registered with the access controller. 

![signal-2023-04-07-163254](https://user-images.githubusercontent.com/59936853/230675875-9bdae945-233f-4abc-862c-f21c6689a590.jpeg)

This card was then emulated and granted access.


![signal-2023-04-07-163246](https://user-images.githubusercontent.com/59936853/230675933-b6ed60fe-b05e-4077-8116-86ed670b0cb5.gif)

While this is not a bruteforce attack, this does suggest that one could be possible. The UID in this test was `54 00 37 98 33`. If a bruteforce was configured to randomly generate hex data following the `00 00 00 00 00` schema, its possible that eventually the threat actor could get the uid of `54 00 37 98 33` and gain access. 
