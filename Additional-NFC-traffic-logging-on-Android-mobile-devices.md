## Introduction

In more recent testing we found out that certain devices such as the ACR 122U can read nfc tags slightly differently than other devices such as our mobile device. The purpose of this test is to see how our mobile device reads NFC.

## Materials used 

- android mobile device 
- computer/laptop with command line access  
- [Tag info android application installed on mobile device](https://play.google.com/store/apps/details?id=com.nxp.taginfolite&hl=en_US&gl=US&pli=1)

## Prep 
First the android phone had to be placed in developer mode and enable file sharing over usb. To put the device into developer mode `Settings` -> `System` -> `About phone` then click on the `Build number` until it says "you are a developer".

 Then go to developer settings and scroll to where it says `Select USB Configuration` make sure it says `MTP (Media Transfer Protocol)` 

## Android platform tools 
The ADB platform tools was used for interfacing with the mobile device to get more information on nfc data. This tool was downloaded from [here](https://developer.android.com/studio/releases/platform-tools). Extract the file and navigate to the folder where the tools were installed. open a terminal 

![image](https://user-images.githubusercontent.com/61421800/227746177-852616c5-5a87-4a43-9583-f9af5aa1ebbe.png)

Then make sure the android device is plugged. Run the following command to make sure adb can read the device 
```
adb devices
```
![image](https://user-images.githubusercontent.com/61421800/227746233-45e77b95-e2b4-47d6-8ff2-63ac04c9b639.png)

```
adb logcat -S
```
![image](https://user-images.githubusercontent.com/61421800/227747080-a479bac7-7376-48d5-9aaa-cdd7177ebc01.png)

Then get all logs with the following command. Note that there will be continuous output as the device will always be logging actions on the phone. 
```
adb logcat -b radio
```
## Data and analysis 

### Reading 
The following is what happens when a full nfc scan is performed using the Tag info app

![image](https://user-images.githubusercontent.com/61421800/227747356-e7652bbd-483c-460a-a287-d750c9f9aa01.png)

![image](https://user-images.githubusercontent.com/61421800/227747387-dd6179da-916b-49f4-88a0-0091394a4206.png)

![image](https://user-images.githubusercontent.com/61421800/227747408-8691334e-4a9c-460a-b8f5-71a8c00b35c1.png)

From these screenshots it appears that it reads through different pages of the nfc tag. Afterwards it determines the lock status, nfc cards can be password protected so its possible that when its trying to determine lock status, its reading any password in place. As after the next logs say "trying to authenticate". Then it looks like it reads the actual data and tries to get manufacturer information. 

### Writing
When some text is written to a nfc card the following occurs 

![image](https://user-images.githubusercontent.com/61421800/227747543-fa876f24-c435-42e5-9a13-190f35371070.png)

The following occurs when the nfc ard is wiped via TagWriter

![image](https://user-images.githubusercontent.com/61421800/227747635-8ea73b46-4b29-4bfe-9c47-7ba4d1875216.png)

![image](https://user-images.githubusercontent.com/61421800/227747654-382a5c30-6b19-40ce-85b6-9ad9d9e1e0ad.png)

![image](https://user-images.githubusercontent.com/61421800/227747673-a77b857e-3dcc-4045-ae97-ae1ad5efad27.png)

In these screenshots it looks like it sends multiple commands to the nfc card and then the nfc card responds. It first sends the command `0x3002` and the card sends a unique response. Then it starts sending commands `0xA20X00000000` where X increments by one. The card responds with the value `0x0A`. Around the middle the app sends a different code, and the response is also more unique looking. It's possible that when it sent the unique command there was the actual data that I wrote to the card being sent into the command.

## Conclusion

From my experience trying to use logcat to analyze data it is extremely verbose which could be helpful for troubleshooting. One important thing was that no raw data seemed to be in a easily readable format. 

## Additional resources 

https://developer.android.com/studio/command-line/logcat