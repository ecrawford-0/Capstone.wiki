## Introduction
The following will document the types of tests to perform on the RFID cabinet lock. 



## Read Master and guest keys to compare the differences

The purpose of this test is to read a master card and guest card and compare the differences. 


### Materials 
- ACR122U reader
- master card
- guest card 
- nfc tools desktop version

### Procedure

1. Take the master card and read with the ACR122U make note of UID, memory, etc. 
2. Take the guest card and read with the ACR122U make note of UID, memory, etc. 
3. Compare the differences between the cards 

### Results 

## Master key clone test

The goal of this test is the see if its possible to clone the master key and register new guest keys. 

### Materials 
- Flipper Zero 
- Master card 
- magic writable nfc card to clone 
- another nfc card to be new guest 

## Procedure
1. Take the flipper zero and read the master card  
2. Save the master card
3. On Flipper Applications->NFC->NFC Magic->write Gen1A
4. Select the saved mastercard 
5. Write to the magic card 
6. Attempt to unlock RF lock
7. Attempt to register new guest card to lock 

### Results 

## Guest key clone tests

The goal of this test will be to see if its possible to clone a guest key without registering it using the master key.

### Materials 
1. Take the flipper zero and read the guest card  
2. Save the guest card
3. On Flipper Applications->NFC->NFC Magic->write Gen1A
4. Select the saved guest card 
5. Write to the magic card 
6. Attempt to unlock RF lock


### Results 

