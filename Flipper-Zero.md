## Introduction
This page will include methodology and testing tasks using the Flipper Zero.

## Testing Tasks
- Read RFID Card
- Write to RFID Card
- Emulate RFID
- Read NFC Card
- Emulate NFC
- Test Mobile App

***
_Tutorials on using Flipper Zero_

## RFID
This section is all about using RFID with Flipper.

### Read
To read RFID with Flipper: Navigate to 125 kHz RFID
<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/200707562-4a7d32e3-9962-4fd8-83ff-1df117a4569d.png">

Click "Read" and place the Flipper ontop of the RFID card to be read. After a moment, the Flipper will collect the data. Press the right arrow to access the "more" section to save the RFID card data to the device.

<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/200708212-5dde636f-8779-4dbf-8008-60b280c559d1.png">


### Emulate
After reading RFID data, press the right arrow to access the "more" section and then select "Emulate". The Flipper will now work as the RFID card data.

<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/200708482-e53b46da-b0e0-4b8a-954e-4f7472567651.png">


### Write
After reading RFID data, press the right arrow to access the "more" section and then select "Write". Place a blank RFID card underneath the Flipper and data will be written to the card.

<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/200708698-dbbcb99a-6a3c-429b-9864-c5f0c60b2875.png">

## NFC
### Read
To read RFID with Flipper: Navigate to NFC

<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/201495719-05f0f545-8862-42a3-b218-d037caba42e5.png">

Click "Read" and place the Flipper ontop of the NFC card to be read. After a moment, the Flipper will collect the data. Press the right arrow to access the "more" section to save the NFCcard data to the device.


<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/201495752-cded9721-ea1b-4e19-bc2d-e9a2b7d53ade.png">


## Mobile App
The Flipper Mobile App is used a companion to the Flipper. It can be used to manage and share stored data, act as a remote control, and reference version and health. 

<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/200706592-af950fae-ddf8-44e3-ae82-5f1cff4673b8.png">


<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/200706619-7e293900-a649-40ec-b203-c26f4f0c91ab.png">

## Connecting to the Flipper CLI
1. Connect Flipper to computer with a USB-C to USB cable.
2. Locate the port that Flipper Zero is connected to in Device Manager (Default is COM3)
3. Using Putty, connect to COM3

<img width="709" alt="image" src="https://user-images.githubusercontent.com/59936853/215277046-5bc2c54f-76bd-4c5f-ad96-97bb8edb0d52.png">


4. Use "help" to see a list of commands


<img width="775" alt="image" src="https://user-images.githubusercontent.com/59936853/215277075-0a61eae7-ff77-4dd9-86a0-6794d0cb11f2.png">

### Analyzing raw RFID
1. On the Flipper: Turn Debug "ON" in Settings->System
2. Navigate to 125 kHz RFID->Extra Actions->Read RAW RFID data
3. Create a name for the file and follow the instructions on screen
4. Open PuTTY connection to Flipper following the guide above
5. Locate the raw rfid file with this command: `storage list /ext/lfrfid`
6. Analyze the raw RFID file with this command: `rfid raw_analyze /ext/lfrfid/your_filename_here`

<img width="616" alt="image" src="https://user-images.githubusercontent.com/59936853/215278369-708f8322-4404-49ca-9203-aa548be3c243.png">



## Research/References

The following includes research and references related to the Flipper Device.
https://docs.flipperzero.one/



