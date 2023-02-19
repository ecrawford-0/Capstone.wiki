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


## Execution 

### Procedure
1. Follow steps 1-14 from the procedure steps of preparation
2. try buy something at the nfc enabled vending machines 
