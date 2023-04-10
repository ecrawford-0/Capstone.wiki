## Introduction
The following will document the types of tests to perform on the RFID cabinet lock. 



## Read Master and guest keys to compare the differences

The purpose of this test is to read a master card and guest card and compare the differences. 


### Materials 
- ACR122U reader
- master card
- guest card 
- nfc tools desktop version

![image](https://user-images.githubusercontent.com/61421800/230961115-480d80fe-3776-4a24-8960-060b337ab541.png)

### Procedure

1. Take the master card and read with the ACR122U make note of UID, memory, etc. 
2. Take the guest card and read with the ACR122U make note of UID, memory, etc. 
3. Compare the differences between the cards 

### Results 

For this this this test cabinet-01 was registered as the master card, and cabinet-02 was the guest key. The following is a screenshot of the information tab for cabinet-01

![image](https://user-images.githubusercontent.com/61421800/230961426-635e5e80-523a-409a-90b4-fa8d174e45e8.png)

The following screenshot shows memory tab for cabinet-01. Notice how there isn't any data written to it 

![image](https://user-images.githubusercontent.com/61421800/230961612-3dc44a97-6ec9-4436-89cf-9ad3997d3321.png)

The following screenshot shows the information tab of cabinet-02

![image](https://user-images.githubusercontent.com/61421800/230963645-bc840efd-0bd1-4c6f-838b-c65755fa8095.png)

The following screenshot shows the memory tab of cabinet-02. Again notice how there isn't any data written to it. 

![image](https://user-images.githubusercontent.com/61421800/230963683-bc5c4d34-962f-4bca-9f23-596f874be56b.png)

From what I could gather, the only difference between the guest and master keys is the uids. It does not appear that the lock does not write any data to the cards themselves once they are registered. I used this information to further test this hypothesis of only uid being used in some of the following tests. 


## Guest key clone tests

The goal of this test will be to see if its possible to clone a guest key without registering it using the master key.

### Materials 
- Flipper Zero 
- Guest card 
- magic writable nfc card to clone 
- RFID cabinet lock

![image](https://user-images.githubusercontent.com/61421800/230965372-2eadc637-8a24-49e4-95e9-ac1e0f39c473.png)

### Procedure 
1. Take the flipper zero and read the guest card  
2. Save the guest card
3. On Flipper Applications->NFC->NFC Magic->write Gen1A
4. Select the saved guest card 
5. Write to the magic card 
6. Attempt to unlock RF lock


### Results 

After cloning the guest card to the magic card which in this test was NFC-magic, it proved it was possible to successfully clone the guest card and gain access to the cabinet. The following gif demonstrates this  


## Master key clone test

The goal of this test is the see if its possible to clone the master key and register new guest keys. 

### Materials 
- Flipper Zero 
- Master card 
- magic writable nfc card to clone 
- another nfc card to be new guest 

![image](https://user-images.githubusercontent.com/61421800/230969411-bbdd19c0-41ef-4675-845d-2cdd03e3e877.png)

## Procedure
1. Take the flipper zero and read the master card  
2. Save the master card
3. On Flipper Applications->NFC->NFC Magic->write Gen1A
4. Select the saved mastercard 
5. Write to the magic card 
6. Attempt to unlock RF lock
7. Attempt to register new guest card to lock 

### Results 

This test also proved to be successful and I was able to register new guest accounts with both of the master keys. This could mean that this lock would also be susceptible to a brute force attack since this test further proved that the uid is the only thing that the lock is checking.

## Multiple master keys with the same uid 

The purpose of this test is to see if its possible to have 2 master keys with the same uid function. Many of the previous tests suggested that the only thing the lock was checking for was that the card's uid matched in its database or not. 

### Materials 
- Flipper Zero 
- device to press the reset the reset button on lock
- 2x magic writable nfc cards

![image](https://user-images.githubusercontent.com/61421800/230969789-2a055244-3400-4404-9729-360d764b9eab.png)

### Procedure 
1. Wipe both the cards - on Flipper -> Applications -> NFC -> NFC Magic -> Wipe 
2. Read both cards to make sure they have the same uid value it should be 01 02 03 04 
3. Unlock the RFID lock take a long instrument like a mechanical pencil and press down the reset button 
4. Pair one of the nfc magic writable cards 
5. Try to unlock cabinet lock with the other magic card 
6. Try to register a new guest key with that same magic card 
 
### Results 

In this test it also proved to be successful and both of the master keys were able to unlock the lock, and register new guest keys which could also unlock the lock. 


## Conclusion 

This lock was one of the most insecure NFC/RFID related hardware which I tested so far. It was very easy to clone, emulate, and I could even make it so two master keys registered. Overall I would not recommend using this lock for securing sensitive information as its not secure. The only thing I noticed was that only Mifare Classic 1K cards would work, and NTAG215 would not be recognized by the lock. The only application I would say it would be ok to use this lock would be for keeping small children and pets out of a cabinet. 

