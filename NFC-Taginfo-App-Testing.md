# Overview
The Nexus 6P has access to a many NFC tools and applications. One application titled "NFC TagInfo" by nxp is geared towards education of NFC technology and expands upon the information that Flipper Zero provides us with. Another application used was "NFC Tools" by Wakedev, and allows for the reading and writing of NFC cards. This page documents the research and testing performed with the application and serves as a demonstration of the capabilities of Android NFC apps.

## Cash App Card Testing
### Materials used
- Nexus 6P android mobile device
- Apps: NFC Taginfo, NFC Tools
- Cash App Card
- Blank NFC tags (NTAG215)
- Flipper Zero

### Data Analysis

One of the first things I did was analyze my Cash App Card using "NFC TagInfo".

This screenshot shows that the Cash App Card contains an encoded URI. This is used to open Cash App upon tapping the back of a phone. Though it is likely also used by the vendor to complete the transaction with Cash App via some proprietary site. 

![signal-2023-03-22-180110](https://user-images.githubusercontent.com/59936853/227048825-4e1c7373-a729-43fa-8cdc-f3f7387beed2.jpeg)

NDEF stands for "NFC Data Exchange Format". It is a standardized format for storing and exchanging data using NFC technology.
Read more: https://developer.android.com/guide/topics/connectivity/nfc/nfc#Ndef

### Clone Test

Using the "NFC Tools" application, I duplicated my Cash App Card onto a blank NFC card and tried to make a purchase at a vending machine. As with Emily's experiments with this last Sprint, the vending machine did not accept it. What I found interesting, however, is that it almost seemed to work. The reader displayed "Welcome" followed  "One Moment... Authorizing" then "Please Re-Rap and hold". This suggests that the vender received the NDEF payload but could not authorize the transaction. 

![signal-2023-03-22-181824](https://user-images.githubusercontent.com/59936853/227051176-2fa416fb-263c-4732-8027-52c1f866ea08.jpeg)

Analyzing the duplicated card with Flipper Zero showed UID, ATQA, SAK, and raw NFC data. 

ATQA stands for "Answer to Request (Type A)" and refers to a value that is transmitted by an NFC tag in response to a request from an NFC reader. SAK stands for "Select Acknowledge (Type A) or Answer to Select (Type B) Known" and refers to a value that is transmitted by an NFC tag in response to a SELECT command from an NFC reader.

Analyzing the Cash App Card with Flipper Zero displays the Card Number and Expiration Date. This suggests that either "NFC Tools" is incapable of copying bank cards or built in security with NFC prevents certain data from being copied. One interesting find however, is that the Duplicated Card will open cash app when in close proximity to a phone with the app installed. Corroborating that this is what NDEF payload is for. 

### Further Analysis and Conclusions

After taking a deeper look into the Duplicated Card with the "NFC TagInfo" app, at the very end of the dataset the following information was discovered:

![signal-2023-03-25-150902_003](https://user-images.githubusercontent.com/59936853/227737229-ed4563d5-cbc2-434b-85ad-aa3ac9695dbf.jpeg)

After doing some research and educated guesses, it appears the "LOCK2-LOCK4" may refer to what data can be locked with "CHK" referring to "Checksum". NFC data can be made password locked and read-only to avoid reprogramming. The following data lines are likely how the NFC data is locked/unlocked. Notice the text at the bottom that interprets the dataset as being "write-protected" and "password-protected".

This dataset is nowhere to be seen on the Real Cash Card when analyzed by Taginfo and by Flipper Zero. This might be a security feature with that card that either hides that data or the additional context allows the TagInfo app to display the information in a more human-readable way. 

It's likely that the reason that the vender transaction cannot be completed with the Duplicated Card due to the password protection. Whatever data is responsible for authenticating a transaction is likely what is being password-protected. "NFC Tools" is able to copy the locked data but the Duplicate has no way of unlocking this data during the transaction. This is why the transaction is able to be initiated but cannot authenticate. 




