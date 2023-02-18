## Background Information  
Using the method outlined in the [Flipper Zero page](https://github.com/ecrawford-0/Capstone/wiki/Flipper-Zero#analyzing-raw-rfid), two different RFID cards were analyzed RAW. The data that was uncovered is shown below in the [Raw Data](https://github.com/ecrawford-0/Capstone/wiki/RAW-RFID-Findings#raw-data) section. Interpretation of this data required further research; two possible explanations are listed below in the [Interpretation](https://github.com/ecrawford-0/Capstone/wiki/RAW-RFID-Findings#interpretation) section.

## Interpretation
### APDUs
These numbers could be Smart card application protocol data units (APDUs). These are used to send commands from the reader and the card. 

Read More:
https://docs.yubico.com/yesdk/users-manual/yubikey-reference/apdu.html
https://www.blackhat.com/presentations/bh-usa-08/Buetler/BH_US_08_Buetler_SmartCard_APDU_Analysis_V1_0_2.pdf

### Forum Responses
A Flipper Zero forum post was created to ask the community and developers for insight. Only individual responded, they believe the numbers are related to signal timing.

<img width="580" alt="image" src="https://user-images.githubusercontent.com/59936853/216835732-62632d17-289b-4bd8-87c8-56770dfb2dd5.png">

In other words: This could be measurements of the signal turning on and off in milliseconds. This would then be translated into Binary and then converted into a Hex ID.


## Raw Data
### Generic Raw RFID ASK 

<img width="616" alt="image" src="https://user-images.githubusercontent.com/59936853/215278369-708f8322-4404-49ca-9203-aa548be3c243.png">


<img width="577" alt="image" src="https://user-images.githubusercontent.com/59936853/215278602-e04e270b-9130-4fa6-8032-d6306335064b.png">

### Generic RAW RFID PSK

<img width="611" alt="image" src="https://user-images.githubusercontent.com/59936853/215278669-1a8816ce-49a0-4ff5-ab4b-584286f157db.png">

<img width="581" alt="image" src="https://user-images.githubusercontent.com/59936853/215278678-b98d840b-b53b-4b5e-9b4d-e647a1d0dc50.png">

### ID Card RAW RFID ASK

<img width="557" alt="image" src="https://user-images.githubusercontent.com/59936853/215278799-f75996d2-e0ac-4c51-b120-1253150fa999.png">

<img width="616" alt="215278811-1edbf500-01f2-496a-b89a-279ac723669e" src="https://user-images.githubusercontent.com/59936853/219882558-407e7075-8b3a-487b-9214-37828e07ed5d.png">
