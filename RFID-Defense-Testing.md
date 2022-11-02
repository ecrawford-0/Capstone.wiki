## Introduction
The following page will include methodology and testing results for RFID Defense testing. The overall goal of this test is determine the effectiveness of RFID protected objects. 
 
## Research/References 
Based on previous testing, we determined that when used in optimal position the maximum range to read an RFID card was approximately 7 cm. This information gave us an idea of how close a threat actor would have to be to use a Flipper Zero to steal credentials. 

## Testing Procedure
The following includes the testing procedure we used to conduct the range capabilities of RFID. See more: https://github.com/ecrawford-0/Capstone/wiki/Basic-RFID-Range-Testing

### Materials used
- A Champlain ID card 
- Alpine River Credit Card Protection Sleeve
- valonic.com RFID Protection Sleeve
- Baggallini RFID Protected Purse
- Fossil RFID Protected Wallet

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


*NOTE: Identifiable credentials retrieved by Flipper are blacked out in all screenshots.*

**Control** - Champlain ID initial scan. 

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199611680-edb249ef-0b93-4af0-9ec8-fcde76fce1b5.png">



**Alpine River Credit Card Protection Sleeve**

Detection:

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199612177-5acb3f39-f056-44c9-a6eb-6ad2cb0943f7.png">

Range of detection:

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199612280-0ff70669-f3b2-40db-84e1-d56cad471e18.png">



**Valonic.com RFID Protection Sleeve**

Detection (front):

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199612370-e34e1a63-74fc-4429-a350-f4140be11e92.png">

Detection (back):

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199612531-da4053e8-131f-40b1-aa74-33eb388a39cf.png">

Range of detection:

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199612646-22769888-fa66-49a0-b73e-1b18d199717e.png">


**Fossil RFID Protected Wallet**

For this wallet it was discovered that the card was protected up until it was placed in the cash fold. All other pockets provide full protection from the Flipper Zero.
 
<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199615625-98a2ec00-16c6-45f9-9622-8a2c885b3b67.png">


**Baggallini RFID Protected Purse**

This image is to show the RFID protected pocket that a card most be placed into to block the Flipper Zero.

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199615902-3866fbf3-dbd3-4f37-aa4b-1b276b77da52.png">


When placed into this pocket, the only way we were able to detect the Champlain ID was when we had the Flipper Zero resting on the pocket. This would be impractical in a real situation. 

<img width ="750" alt ="image" src="https://user-images.githubusercontent.com/59936853/199615969-63b05d47-d87b-4b1a-a45d-287a3284e9aa.png">

### Conclusions

Our research showed that all of these defensive objects worked at practical range and would deter a threat actor in most scenarios. However, every object had a range of effective. When this range is crossed, the protection is unable to block the Flipper Zero due to the strength of the RFID signal. Each object had a better effect range than the rest. Here is a list of in order of most effective to least effective:
1. Baggallini Purse
2. Fossil Wallet
3. Alpine River
4. valonic.com

So what does this all mean? Realistically, any RFID defense is going to get the job done. While some objects are better than others, its not likely that a threat actor would be using a skimmer at that close range and would instead just steal the card. 

One key finding to note is that when used together, the Alpine River sleeve resolved the cash fold weakness of the Fossil Wallet. For best practice: Use a sleeve with a wallet or purse. 