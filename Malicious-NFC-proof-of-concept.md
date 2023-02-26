## Introduction
The following will document the testing and implications for a possible malicious nfc tag. For this test, we will be programming an NFC tag to direct someone to a website. There are two ways to write to the NFC card, this can be done with a NFC enabled mobile device and the NFC tools mobile app, or with a desktop, NFC tools application, and NFC reader & writer device. 

## Writing to the NFC card using the mobile application 

### Materials Used
- mobile device with nfc capabilities
- nfc card 
- nfc tools mobile app

### Procedure 

1. Open the NFC tools application on the mobile device
2. Place the NFC card close to the back of the mobile device  
3. Select the `Write` option
4. Select `Add a record`
5. Select `URL/URI`
6. Enter the URL, if you want use a bit.ly link or other link shortening websites if desired
7. Press `OK`
8. Go back to the `Write` menu
9. Select the option to write to the card 
10. Make sure the NFC tag is close to write data to it
11. Now when anyone approaches the card, a notification will pop up with the link they could press. 

The following video shows how easy it is to write a url to nfc card using a mobile device 

[![image](https://user-images.githubusercontent.com/61421800/221386482-4eb7960c-f796-447f-82d8-61b281a48366.png)](https://www.youtube.com/shorts/LYdLi3cshPo)

## Implications 

With the ease of writing to a nfc tag, there are some security implications with this. First is that a threat actor could have a nfc business card, or even create one with a nfc tag and any regular business card. They could use the nfc tools to write a malicious url. All they would need to do is socially engineer a person into scanning their card and following the link. There are multiple url shorteners that exist to further obfuscate the url and possibly seem less suspicious to the average person. 