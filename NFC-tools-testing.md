## Introduction
The following will document testing I performed with the [NFC tools software](https://www.wakdev.com/en/apps/nfc-tools-pc-mac.html).

## Materials used
- ACR 122
- NFC card (NFC #1) 

## General 

When I first opened the software and put the card on the reader, it lists out some general information about the card, such as what type of card it is, the UID, ATR, memory info, and if its protected by a password.
 
![image](https://user-images.githubusercontent.com/61421800/215288519-9c5c79f2-9f16-4f04-9dff-53f5022603bd.png)

## Writing 

One tab says `Write` selecting `Add a record`, there are several options of records to add 

![image](https://user-images.githubusercontent.com/61421800/215288715-f12dab16-461b-4f54-8afa-cf82fd058565.png)

I added a text record

![image](https://user-images.githubusercontent.com/61421800/215288865-0c75d17a-e7ec-4596-bb52-cae1343b48c2.png)

![image](https://user-images.githubusercontent.com/61421800/215288905-04e07fed-6d80-41f1-b9e5-749647ff7f2d.png)

Then click write 

![image](https://user-images.githubusercontent.com/61421800/215289168-79c28f10-01f4-48bd-928c-75629ddfd5c4.png)

On the information tab, the text record is added 

![image](https://user-images.githubusercontent.com/61421800/215289201-951d00ce-c6f6-42d1-9952-6354a7976618.png)

![image](https://user-images.githubusercontent.com/61421800/215289493-ecf69d6d-a8ba-4ff4-b107-e5dbd888ac96.png)

![image](https://user-images.githubusercontent.com/61421800/215289478-77ec1725-8085-4107-8f11-dd1156210493.png)


## Erasing 

On the other tab, there is an option to erase

![image](https://user-images.githubusercontent.com/61421800/215289587-2c92bf8e-07db-45a6-bc99-37d715df75bd.png)

Then on the information tab. The record was removed 

![image](https://user-images.githubusercontent.com/61421800/215289614-10906b11-9f75-4672-bf5f-2d9a096866a1.png)

## Password 

On the other tab, there is an option to set a password. 

![image](https://user-images.githubusercontent.com/61421800/215290046-7b4ff780-0347-404c-8a03-c2719e1b5df7.png)

![image](https://user-images.githubusercontent.com/61421800/215290060-00820483-a357-44fe-bf3b-5ef430adceb0.png)


After a password was set, the information tab will say the nfc card is protected by password. 

![image](https://user-images.githubusercontent.com/61421800/215290150-7634d691-dbdc-487a-8c1f-73d3c26debfa.png)


Trying to write a record to the card will fail because the card is write protected by the password. 

![image](https://user-images.githubusercontent.com/61421800/215290245-a0fb5de3-0efe-47a4-8c3d-d15061bd2993.png)

In order to write information to the card again the password needs to be removed 

 
![image](https://user-images.githubusercontent.com/61421800/215290345-ef8044bc-d169-42df-aa9d-00d49ea8597a.png)

## Wireshark and NFC tools

### Writing text
I want to test if its possible to capture any commands or data changes done with the NFC tools on wireshark 

I tried to write a link and some text to the card, when I submitted the write, it send updates the binary blocks and then reads them. 

![nfctools - Made with Clipchamp](https://user-images.githubusercontent.com/61421800/216781271-2dbfa5ba-ad0f-419b-a2b5-9b27701fbbaa.gif)

Checking the command to update binary blocks, there does seem data was written 

![image](https://user-images.githubusercontent.com/61421800/216781986-75939146-7ae6-4f99-8a29-1fca3834fbad.png)

Checking further with a different word `egg`

When the word is written, it almost looks as if the command was split into two packets. First it defines the type of data, in this case it is `T` for text. Then it defines the language which is `en` for english. Finally the payload is `eggs`.  

![image](https://user-images.githubusercontent.com/61421800/216782332-d1a0cc47-8e92-4fe1-b654-6f3846c71023.png)

![image](https://user-images.githubusercontent.com/61421800/216782351-b6f435d9-6f98-4963-b16d-5d8ab10f215a.png)

I also checked with the NFC tools and it matches 

![image](https://user-images.githubusercontent.com/61421800/216782526-28f99bdb-4674-4847-b0fb-f2e1f5002947.png)

Then after the binary blocks are all updated, it will read the binary blocks. The packet shows it reading the word too 

![image](https://user-images.githubusercontent.com/61421800/216782576-cbe37175-e4f9-4edf-b55f-ab4c677fbafe.png)

### Erasing and formatting 
When erasing everything on the card, it will send the update binary blocks command and then read the binary blocks again

![image](https://user-images.githubusercontent.com/61421800/216783909-c2d2e062-524c-401b-b389-c275ba304fb3.png)

However when it is reading the binary blocks, it will still be able to read some of the data that was supposedly erased 

![image](https://user-images.githubusercontent.com/61421800/216784032-1477190d-4a30-47e7-8eda-0bc19a88cea0.png)

NFC tools shows how the information is still present in some way via the write tab.

![image](https://user-images.githubusercontent.com/61421800/216785440-b249b860-2281-4d8c-8ed2-7a0c2b84ce09.png)

I've noticed to completely get rid of data I need to format it. When the card is formatted, there are noticeably more update binary block commands.

![image](https://user-images.githubusercontent.com/61421800/216785593-af33d6e0-4665-488c-9e06-b4c636856cc2.png)

### setting/removing a password 

![2023-02-04_14-37-53_AdobeExpress](https://user-images.githubusercontent.com/61421800/216787086-f6fcddb7-74e3-4ab4-a220-9d3adb35d234.gif)


When setting a password an entirely different protocol is used which is `PN532`. It seems to ask for the FirmwareVersion

![image](https://user-images.githubusercontent.com/61421800/216786972-d79b438d-7c16-43c9-bb4c-0830d6f1c148.png)

Then the reader will respond 

![image](https://user-images.githubusercontent.com/61421800/216786996-1fda3436-956b-443f-8374-cfa604b9d59e.png)

Then the binary blocks are updated and read.  

When removing the password it uses the `PN532` protocol again. This time It runs a command InCommunicateThru. After the binary blocks are updated 

![image](https://user-images.githubusercontent.com/61421800/216787131-004fec73-6f96-49eb-b6ba-d3b2eba10df4.png)

![image](https://user-images.githubusercontent.com/61421800/216787143-83fb45e5-385b-4056-a614-2e94c0fca9da.png)




