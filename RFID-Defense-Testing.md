## Introduction
The following page will include methodology and testing results for RFID Defense testing. The overall goal of this test is determine the effectiveness of RFID protected objects. 
 
## Research/References 
Based on previous testing, we determined that when used in optimal position the maximum range to read an RFID card was approximately 7 cm. This information gave us an idea of how close a threat actor would have to be to use a Flipper Zero to steal credentials. 

## Testing Procedure
The following includes the testing procedure we used to conduct the range capabilities of RFID. See more: https://github.com/ecrawford-0/Capstone/wiki/Basic-RFID-Range-Testing

### Materials used
- Baggallini RFID Protected Purse
- Fossil RFID Protected Wallet
- A Champlain ID card 
- valonic.com RFID Protection Sleeve
- Alpine River Credit Card Protection Sleeve

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199610658-49b7cfc7-c850-42dd-85d5-be020cdee12e.png">

### Procedure

1. Scan Card normally
2. Place card in protection
3. Attempt scan again
4. Repeat for different protection
5. If scan successful with protection, repeat at range

### Results
Below are the results of the RFID Defense Testing.
| Defense Object | Effectiveness  | 
| --------------------------------------------------------|----------| 
| Purse | Blocked if card is in marked procket            | 
| Wallet | Blocked as long as card is not in the cash fold | 
| Valonic.com | Blocked at range, fails at close proximity | 
| Alpine River |Blocked at range, fails at close proximity | 


**Findings**

*NOTE: Identifiable credentials retrieved by Flipper are blacked out in all screenshots.*

Control - Champlain ID initial scan. 

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199611680-edb249ef-0b93-4af0-9ec8-fcde76fce1b5.png">



Alpine River Credit Card Protection Sleeve

Detection:

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199612177-5acb3f39-f056-44c9-a6eb-6ad2cb0943f7.png">

Range of detection:

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199612280-0ff70669-f3b2-40db-84e1-d56cad471e18.png">



valonic.com RFID Protection Sleeve

Detection (front):

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199612370-e34e1a63-74fc-4429-a350-f4140be11e92.png">

Detection (back):

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199612531-da4053e8-131f-40b1-aa74-33eb388a39cf.png">

Range of detection:

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199612646-22769888-fa66-49a0-b73e-1b18d199717e.png">


Fossil RFID Protected Wallet






### Conclusions