## Introduction 
The following will serve as a centralized summary of all the different experiments both abandoned and completed and the takeaways from them each.

## NTAG215 Durability test 

We wanted to find out how durable these cards are. If it is damaged, will it still work, and what is the limit? Is it safe to discard an NFC card?

A NTAG215 card was beat with a Meat Tenderizer and read with the Flipper Zero after each hit to determine if it was still working. After the twenty-fifth, the card was still functioning functioning. Showing that NFC cards are fairly durable. 

The next damage test was was to fold and bend the card. The card was still readable after this test.

The final test was to cut the card in half. The card stopped functioning after being cut in half. This gives some insight into the technology of NTAG215s.

![IMG_1450](https://user-images.githubusercontent.com/59936853/221371026-5bd9b3a2-8cb8-48d1-81aa-71b7a0b65926.jpg)

### Results and conclusion 
From our findings, no data was recoverable from the card after it was disabled. A takeaway is that if needing to dispose of a nfc id card, it is best to cut the card in half. 


## MITM attack with flipper zero and apple pay

For this test we wanted to find out if it was possible to use the Flipper Zero to intercept and read data when we try to make a payment using apple pay. 

### Results and conclusion

We quickly found out during the prep stage, that this test was not feasible with our current environment. We discovered that we would need an actual point-of-sales for apple pay to send any data. We also briefly looked into the possibility of using our apple watches since they also have NFC capabilities, however it was the same result and we could not initiate any payments. We even tried to see what kind of data is read if we place the apple watch near the ACR 122U reader, and something interesting was that it would not even read the nfc chip unless the watch was on the wrist. 

## Emulating bank card and making a purchase using nfc. 

This simulation had two parts, the first was seeing what kind of information is captured into wireshark when scanning a bank card and how the information differs when emulating the card with the Flipper Zero. 

The next part of the simulation was seeing if it was possible to make the Flipper emulate the bank card and possibly make a purchase with nfc. 

### Results and conclusion

For the first part of the test, we concluded that when scanning the bank card with the ACR 122U it was scanning the actual NFC tag embedded in the card, and it appeared that no bank information could be read from the card in this way. When comparing the data from the real card and the Flipper's emulation it was able to read the UID, but no other useful information. 

From the second part of the test we concluded that it was not possible to copy bank cards and emulate them with the Flipper Zero. When testing on a tap-to-pay enabled vending machine, it could detect the Flipper, but would error out and not let the payment go through. 

## Malicious NFC proof of concept

For this test we wanted to create a malicious nfc tag proof of concept. For this we simply had it so a nfc card would direct someone to a link. 

### Results and conclusion

Creating the link was actually more simple than we initially thought it would be. We even used a url shortener to further mask our website. Even though the technical work required for this experiment was low, it showed us how easily something like this could be used. Someone with malicious intent could easily use a nfc card to trick them into visiting a malicious website. 

## Compromised point of sales terminal simulation

For this test we wanted to determine what kind of information could be read if a point of sales terminal was compromised and an adversary could view the traffic. 

### Results and conclusion

As previously found from the first part of the emulating a bank card simulation, not much bank card information can be determined when tapping the card to the ACR 122U reader. This is because if not actively making a purchase the ACR 122U is just reading the actually nfc chip embedded in the card. We also looked at the possibility of finding a free Point of sales software and downloading it to the vm to see if we could find anything. However, we could not find any software that could be used in the way we wanted to. Lastly we found a security researcher's blog on a compromised point of sales terminal proof of concept. However they used more hardware we didn't have access to so it was not possible to replicate the test the same way the researcher was able to. 

