## Introduction
The following will document how we setup our environment for testing the RFID cabinet.


## The physical environment 

### Materials Used

- Container with lid
- 4 x AAAA batteries
- Etekjoy RFID Electronic Lock for Wooden Cabinet/Drawer ET924


To setup the physical environment the lock was placed inside the container, so that when the lid closes it will be locked. The lock was stuck onto the box using double sided tape. The following image shows what the testing "cabinet" looks like 

![image](https://user-images.githubusercontent.com/61421800/229945963-d20b45d4-080a-4b59-ae33-7f7ea36297ba.png)

The following image shows what the "cabinet" looks like when closed

![image](https://user-images.githubusercontent.com/61421800/229951911-350f1061-1731-48b9-a6fa-024d8933632b.png)

A few minutes after attaching our lock to the cabinet, the lock started to fall out due to the interior of the cabinet being made out of a felt material. We didn't want to drill into it, so we outlined where the lock should go with a marking device so when it falls down again, it can be placed in the correct location later. 

![image](https://user-images.githubusercontent.com/61421800/229952826-0f25463f-cb68-4f88-929f-b6eaa81708e4.png)

![image](https://user-images.githubusercontent.com/61421800/229952864-b3169fe3-208b-49ce-a18a-940ede5c9c0f.png)


We eventually found that it was possible to attach the lock with screws and they have stayed in place 

![image](https://user-images.githubusercontent.com/61421800/232230234-ee660c28-f7e0-4a04-a2c0-340b4e4ebdb1.png)

## Registering the master key and adding guest keys 
To use the lock it needs to be paired with a nfc card to open and use. 

### Materials used 

- NFC card (Mifare Classic 1K)
- Etekjoy RFID Electronic Lock for Wooden Cabinet/Drawer ET924

 
### Registering the master key Procedure

1. Put 4 AAAA batteries into the lock.
2. The device should make a beeping noise
3. Tap a nfc card, it should be registered as the master card
4. The lock should make a noise and can now be locked.

Then when tapping the master card to the lock it should make a noise which will unlock the lock. There will be a delay before the lock will lock itself again. 

### Registering guest keys

1. Tap the master card to the lock, it should unlock it
2. Next tap another nfc card to the lock, it should then register the key
3. Check to make sure guest key can unlock the lock 

