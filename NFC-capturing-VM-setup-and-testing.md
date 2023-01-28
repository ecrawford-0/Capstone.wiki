## Introduction

A windows VM was used to run the ACR122U SDK & NFC Tool and corresponding software

## Setup 

A USB Controller was added to the vm 

![image](https://user-images.githubusercontent.com/61421800/214125261-868ef110-d418-40ef-a310-d8085fa4659a.png)

The ACR software was installed and the wizard was run, but it didn't look like it did much and the software looked old
![image](https://user-images.githubusercontent.com/61421800/214125996-6c915dc6-1ed1-4ba2-b4bf-95ef2a96f377.png)



After I tried installing the [nfctools software](https://www.wakdev.com/en/apps/nfc-tools-pc-mac.html) since it was more up to date 

This software seems to work. I also noticed there was a password option 

![image](https://user-images.githubusercontent.com/61421800/214129300-ba1e2cb1-054e-46fd-a626-e5490d003f65.png)

Next I wanted to try use wireshark to see if I could read the same/more data. 

I started a USB capture on wireshark, I noticed there was both USB and something called USBCCID traffic. When I would place an NFC card on the reader it would generate the USBCCID traffic.  
![image](https://user-images.githubusercontent.com/61421800/215280181-f3bb0c1c-1485-4b1c-9ce2-0dfbc5b3f817.png)

Looking at [this](https://blog.sigsec.net/posts/2019/04/nfc-fun-with-python.html) guide they set the following decode as `ACR 122`

![image](https://user-images.githubusercontent.com/61421800/215280022-051b0195-08dd-44fc-8ba4-716c3598d8df.png)

The wireshark traffic shows the commands run and the response. The screenshot below shows it tries to read binary blocks.

![image](https://user-images.githubusercontent.com/61421800/215281818-ca54c5f4-5552-4c49-9767-e0cf2289faac.png)


When running wireshark and the nfc tools software, it appears that wireshark will capture the nfc card's UID, but it doesn't appear to capture other details.

![image](https://user-images.githubusercontent.com/61421800/215282371-a5cf51f0-6a35-4520-a893-13d04b2430f9.png)

