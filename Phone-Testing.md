## Blaise's Research
This Spring I've been focusing on the interaction between the Nexus 6P, NFC, and Flipper Zero.
Below are some interesting discoveries I've found while testing functionality.

### Cash App Card
One of the first things I did was analyze my Cash App Card using an app on the Nexus 6P titled "NFC TagInfo". This application is geared towards education of NFC technology and expands upon the information Flipper Zero provides us with.

This screenshot shows that the Cash App Card sends out a URI upon taping a reader. This is likely used by the vendor to complete the transaction with Cash App via some proprietary GUI. 

![signal-2023-03-22-180110](https://user-images.githubusercontent.com/59936853/227048825-4e1c7373-a729-43fa-8cdc-f3f7387beed2.jpeg)

NDEF stands for "NFC Data Exchange Format". It is a standardized format for storing and exchanging data using NFC technology.
Read more: https://developer.android.com/guide/topics/connectivity/nfc/nfc#Ndef

Using the NFC Tools application, I duplicate my Cash App Card onto a blank NFC card and tried to make a purchase at a vending machine. As with Emily's experiments with this last Sprint, the Vending machine did not accept it. What I found interesting, however, is that it almost seemed to work. The reader displayed "Welcome" followed  "One Moment... Authorizing" then "Please Re-Rap and hold". This suggests that the vender received the NDEF payload but could not authorize the transaction. 

![signal-2023-03-22-181824](https://user-images.githubusercontent.com/59936853/227051176-2fa416fb-263c-4732-8027-52c1f866ea08.jpeg)

Analyzing the Duplicated card with Flipper Zero showed UID, ATQA, SAK, and raw NFC data. 

ATQA stands for "Answer to Request (Type A)" and refers to a value that is transmitted by an NFC tag in response to a request from an NFC reader. SAK stands for "Select Acknowledge (Type A) or Answer to Select (Type B) Known" and refers to a value that is transmitted by an NFC tag in response to a SELECT command from an NFC reader.

Analyzing the Cash App Card with Flipper Zero displays the Card Number and Expiration Date. This suggests that either NFCTools is incapable of copying bank cards or built in security with NFC prevents certain data from being copied. 

One interesting find however, is that the Duplicated Card will open cash app when in close proximity to a phone with the app installed. This must be what the NDEF payload is for. 


