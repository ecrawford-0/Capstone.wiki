## Introduction 

The following will document the process of capturing NFC reader data and how writing to a card impacts this. 


## Capturing the baseline

First I wanted to see what type of data is captured on wireshark when I have the card on the reader. The purpose is to establish some kind of baseline too compare results when I try modify the card data later on. I started a USB capture on wireshark, I noticed there was both USB and something called USBCCID traffic. When I would place an NFC card on the reader it would generate the USBCCID traffic.  

![image](https://user-images.githubusercontent.com/61421800/215280181-f3bb0c1c-1485-4b1c-9ce2-0dfbc5b3f817.png)

Looking at [this](https://blog.sigsec.net/posts/2019/04/nfc-fun-with-python.html) guide they set the following decode as `ACR 122`

![image](https://user-images.githubusercontent.com/61421800/215280022-051b0195-08dd-44fc-8ba4-716c3598d8df.png)

The wireshark traffic shows the commands run and the response. The screenshot below shows it tries to read binary blocks.

![image](https://user-images.githubusercontent.com/61421800/215281818-ca54c5f4-5552-4c49-9767-e0cf2289faac.png)


When running wireshark and the nfc tools software, it appears that wireshark will capture the nfc card's UID, but it doesn't appear to capture other details.

![image](https://user-images.githubusercontent.com/61421800/215282371-a5cf51f0-6a35-4520-a893-13d04b2430f9.png)


## Wireshark and NFC tools
Now I wanted to start modifying the card data and see how the traffic changes. 
### Writing text
I want to test if its possible to capture any commands or data changes done with the NFC tools on wireshark. I tried to write a link and some text to the card, when I submitted the write, it send updates the binary blocks and then reads them. 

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
