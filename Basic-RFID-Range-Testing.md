## Introduction
The following page will include methodology and testing results for Basic RFID Range testing. The overall goal of this test is for us to gain an understanding of how close a malicious actor would need to be to steal data from a RFID card.
 
## Research/References 
The range of RFID is highly dependent on the type of Transponder and Transceiver. Some readers may have boosted frequencies depending on what data it is looking for and the transponder may have a longer range if it is active.

## Testing Procedure
The following includes the testing procedure we used to conduct the range capabilities of RFID. 

### Materials used
- A simple 12 inch ruler
- A Phone
- A Champlain ID card (transponder)
- 194 Saint Paul Street RFID apartment door reader (transceiver)
### Procedure

For this test two people were required.
1. Person A would align the ruler against the reader and hold a phone for recording purposes.
2. Person B would slowly move the ID closer to the reader, moving along the ruler. 
3. When the door unlocked, Person A would make note of how far the ID was from the reader in centimeters.
4. Test was repeated multiple times to ensure accurate data.
5. Additional tests were conducted with the card being held in different orientations.

### Results
Below are the results of the RFID Range test
| Card Orientation (card hold vertically or horizontally) | Magnetic Strip Direction (facing reader or facing away from reader)  | Distance (cm) |
| --------------------------------------------------------|----------| ------------- |
| vertical   | facing reader           | 7.3cm |
| vertical   | facing away from reader | 5.1cm | 
| horizontal | facing away from reader | 1.5cm |
| horizontal | facing reader           | 1.4cm |

The maximum distance that the ID card could be read in the optimal positioning was ~7.3 CM.

<img width ="750" alt ="image" src= "https://user-images.githubusercontent.com/59936853/193360215-90b4e99e-8f8a-4c79-9ad5-3d9f9f68f925.jpeg">

The maximum distance that the ID card could be read backwards in the same position was ~5.1 CM.

<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/193360783-e5568da6-a074-472c-bc94-2ee9927ae5cf.png">

The maximum distance that the ID card could be read backwards with the magnetic stripe above the reader was ~1.5 CM.

<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/193361159-8646649d-5cc6-4e26-8cb3-59601c8e54d9.png">

The maximum distance that the ID card could be read with the magnetic stripe facing and above the reader was ~1.4 CM.

<img width="750" alt="image" src="https://user-images.githubusercontent.com/59936853/193361298-a076fa15-f909-4ed4-975d-2133f56cb345.png">





