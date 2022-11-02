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