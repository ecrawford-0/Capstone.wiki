
# Introduction
The following will serve as a centralized summary of all the different experiments both abandoned and completed and the takeaways from them each.

## RFID Relay Attack & Member ID Cards
### Overview
The goal for this task was to perform a Relay Attack when unlocking a door with an RFID card. The experiment was unsuccessful due to limitations with the Flipper Zero, though some potential security vulnerabilities were identified with the RFID card and door reader. 

### Access Control
Flipper Zero can read and emulate ID cards. 
In all of our testing, the respective readers for these cards would see the Flipper Zero no differently than it sees the physical ID cards. What this tells us is that the readers are vulnerable to relay attacks with the right set of tools and card cloning. The readers do not have a strong cryptographic protocol or encryption to protect against this sort of attack. 

The implications of this are that a threat actor could come across an unattended ID card, copy it to a blank card, and distribute to gain unauthorized access to somewhere all without alerting the owner by stealing their physical card.

One way to prevent relay attacks is to look to card keyfobs. These use rolling codes, random and unpredictable codes are exchanged between the reader and the card so that it cannot be relayed. 
In regard to preventing cloning attacks: The back-end server verifies the RFID card's response with a private key. (Burmester)


_Please note that we did not clone any ID cards out of ethical concern. Any mention of cloning ID cards is purely hypothetical based on research and testing._

Flipper Zero displays information about the read RFID card.
Access Control aside, depending on what information the card sends out in its RFID signal, the threat actor could gain access to virtual locations. 

### A Note About Reader Frequency 
One interesting thing to note is that the ID Reader used in this vulnerability assessment could read the ID card from up to ~7 CMs away. (As Documented [here](https://github.com/ecrawford-0/Capstone/wiki/Basic-RFID-Range-Testing)) Whereas the Flipper Zero can only read RFID cards when they are nearly touching the back of the chassis. While this could be a result of the Flipper's compact design, it could very well also be that the Flipper's RFID reader is a higher frequency than the door's reader. This suggests that the door has an older, more vulnerable RF system. 

## RFID Durability Test
### Overview
RFID cards are entrusted to members of an organization. We wanted to find out how durable these cards are. If it is damaged, will it still work, and what is the limit? Is it safe to discard an RFID card? 

### Materials Used
* Meat Tenderizer
* RFID Card
* Flipper Zero

### Procedure
1. Read with Flipper Zero RFID card to confirm that it is readable
2. Place RFID card on a flat surface
3. Hit the RFID card with a meat tenderizer
4. Read the card to check if it is still readable
5. Repeat steps 3 & 4 until it stops being readable

### Results and Conclusion
After four hits with the tenderizer, the card stopped functioning. This suggests that RFID cards are not the that durable and can be easily broken. 

From our findings, no data was recoverable from the card after it was disabled. 

<img width="1024" alt="signal-2023-02-24-145329" src="https://user-images.githubusercontent.com/59936853/221278978-35c02969-53ea-4e8d-807e-bd57af1785c6.png">


## Sources
27. _Burmester, Mike, and Breno de Medeiros . RFID Security: Attacks, Countermeasures and Challenges . Florida State University, https://www.cs.fsu.edu/~burmeste/133.pdf._
