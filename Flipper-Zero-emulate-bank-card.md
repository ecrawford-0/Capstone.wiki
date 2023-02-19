## Introduction
The flipper zero can read and emulate cards, its not supposed to be able to emulate bank cards. This page will including testing to confirm or deny if this is the case https://docs.flipperzero.one/nfc/read

## Preparation steps 
Preparation includes finding how I can possibly emulate my cash app to perform a nfc transaction. Before I do any field testing, I will see what is captured in wireshark.

Materials used:

- flipper zero
- my cash app card
- wireshark
- ACR 122U card reader

### Procedure 

1. Turn on flipper device
2. go to NFC menu
3. place bank card on back of flipper
4. select `read` 
5. read the card 
6. check info, for mine it said it was an EMV bank card and followed ISO 14443-4 (NFC-A)
7. go back until you're back to the main nfc menu
8. this time select `Extra actions` 
9. Select `Read specific card type`
10. Scroll down to Read NFC-A data
11. place the bank card on the back of the flipper
12. read the card 
13. Select the more option
14. Select emulate UID 
15. with the ACR 122 U read the data with wireshark and nfc tools
16. compare against what is read by using the real bank card. 


### Real card baseline results 
I first wanted to establish a baseline and record what the wireshark packets looks like when scanning my real bank card.

 Luckily I noticed that information sent doesn't resemble any kind of bank info/numbers. If anything when I read the nfc info from the card its reading info of the actual nfc chip embedded within the card and isn't sending bank specific info. I was able to capture the UID of the card in wireshark 

![image](https://user-images.githubusercontent.com/61421800/219970542-90218686-ae64-42b6-9281-f0b4a09882d7.png)



The following shows a screenshot of what nfc tools can read from my card 

![image](https://user-images.githubusercontent.com/61421800/219967622-b61220d4-1ba0-4eb7-bd61-f3e29fd8bced.png)

Additionally NFC tools was able to record the UID and ATR 

### emulation results

The following short clip shows how I emulated my card and recording the traffic in wireshark.

[![image](https://user-images.githubusercontent.com/61421800/219970287-44c25b26-6676-4711-bf95-08e4fdb81cea.png)](https://youtu.be/MFo0MkPRmNA)

It appears that the UID was able to be successfully captured in the wireshark packet capture 

![image](https://user-images.githubusercontent.com/61421800/219970413-5bb0078d-90ad-44de-9941-c2c6353b4ffd.png)


When looking at the nfc info, nfc tools was able to read the UID, but could not pick up any other attributes of the card. 

![image](https://user-images.githubusercontent.com/61421800/219967876-4e2ad7df-2544-416f-9fd8-b40bd3f502f4.png)





## Execution 

### Procedure
1. Follow steps 1-14 from the procedure steps of preparation
2. try buy something at the nfc enabled vending machines 
