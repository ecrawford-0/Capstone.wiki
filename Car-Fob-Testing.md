## Introduction
In this experiment we tried using the Flipper Zero to determine the feasibility of intercepting the unlock signal from a key fob and relaying to the vehicle to unlock the door.

## Testing Procedure
The following includes testing procedure used to determine if its possible to utilize the Flipper Zero to intercept the signal from a car's key fob and unlock the car's door. 

### Materials used 

- Flipper Zero
- Car and paired key fob

The image below is of the vehicle we used for testing which is a Ford Bronco 2021. 

![IMG_0500](https://user-images.githubusercontent.com/59936853/213010522-ffe16664-72a6-4128-9e82-2f1cc34ef927.jpg)

### Procedure 

1. Determine the specifics of the unlock frequency with the Flipper Zero frequency analyzer 
2. Start the Flipper Zero RFID reader with the specifications
3. Send an unlock signal with the keyfob
4. Intercept the signal
5. Lock the car with the fob
6. Attempt to unlock with the Flipper
7. Repeat as needed

## Data 

The Flipper Zero frequency analyzer was used to determine the specifications that were needed to copy and relay the unlock code. We noted that the unlock and lock frequency appeared to have some range and would not be the same each time. 
![213010603-b52631f1-dbaf-4187-97bd-144f1ce0e145](https://user-images.githubusercontent.com/59936853/213010863-a358c5b9-ed4f-49e9-9312-e30cd39485fa.jpg)

## Conclusion 

The Ford Bronco did not respond to the Flipper Zero. Unlock/Lock signals were sent more rapidly to confirm infeasibility. However it was noted that when constantly sending the lock/unlock signal to the vehicle it eventually responded, but triggered the car's security system causing horn to be triggered and unpaired the keyfob from the car. 

### Limitations
With this experiment we did not want to continue further as to not cause any more damage to the vehicle. We concluded that it is not practical to use the flipper as a way of bypassing a car's keyless entry.  
