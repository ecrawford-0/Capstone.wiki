## Introduction
The following will document relevant information about sprint 2.

## Deliverable Statement
The purpose of this sprint is to test the feasibility of interception style attacks on NFC and RFID and their associated vulnerabilities.  

## Objectives

- Create repeatable attack simulation framework for our simulations.
- Create feasible attack simulations on both NFC and RFID. 
- Prove/disprove feasibility of certain attacks against NFC and RFID.
- Determine Vulnerabilities with NFC/RFID and interpret Security implications
 
## Discrete Tasks 
_These tasks were last updated to this page on 2/13/23_

- [ ] [Threat Actor Scenario Prep - compromised point of sales terminal](https://github.com/ecrawford-0/Capstone/issues/57)
- [ ] [Threat Actor Scenario Execute - Compromised point of sales](https://github.com/ecrawford-0/Capstone/issues/39)
- [ ] [Threat Actor Scenario Prep - MITM attack with Flipper Zero and apple pay](https://github.com/ecrawford-0/Capstone/issues/56)
- [ ] [Threat Actor Scenario Execute - MITM attack with Flipper Zero and apple pay](https://github.com/ecrawford-0/Capstone/issues/61)
- [ ] [RFID Vulnerabilities - Relay Attcks](https://github.com/ecrawford-0/Capstone/issues/62)
- [ ] [RFID Vulnerabilities - Member ID Cards](https://github.com/ecrawford-0/Capstone/issues/63)

[Project Board Link](https://github.com/users/ecrawford-0/projects/8)

_The most up-to-date list of the tasks are located [here](https://github.com/users/ecrawford-0/projects/8/views/1) under the sprint 2 column of our kanban board. Discrete tasks are located at the bottom and are in a section separated by a card called "ℹ ======= Discrete Tasks ======= ℹ". Each task will have a label called "Technical task"._  
## Tasks completed 

### NFC related tasks 

The first task worked and completed was for preparation steps to carry out the scenario of emulating a bank card and making a purchase. Preparation included seeing what happens when a bank card is read in wireshark, and what happens when the Flipper Zero is used to emulate the same bank card and compare the traffic. 

**Associated Discrete task issue**
- [Threat Actor Scenario Prep - Emulating bank card and making a purchase using nfc](https://github.com/ecrawford-0/Capstone/issues/64)

**Associated wiki page**
- [Preparation steps](https://github.com/ecrawford-0/Capstone/wiki/Flipper-Zero-emulate-bank-card#preparation-steps)

The second task consists of the actual execution of this threat actor scenario. In it I would emulate my bank card with Flipper Zero and attempt to make a purchase at a NFC enabled vending machine. I recorded the test in a short video too.

**Associated Discrete task issue**
- [Threat Actor Scenario Execution - Emulating bank card and making a purchase using nfc](https://github.com/ecrawford-0/Capstone/issues/65)

**Associated wiki page**
- [Execution](https://github.com/ecrawford-0/Capstone/wiki/Flipper-Zero-emulate-bank-card#execution)


The next task I worked on was for creating a malicious nfc tag proof-of-concept. For this task I documented how how created the proof-of-concept as well as a video walkthrough of how to do so on a mobile device. 

**Associated Discrete task issue**
- [Malicious NFC Tag Proof of Concept](https://github.com/ecrawford-0/Capstone/issues/40)

**Associated wiki page**
- [Malicious NFC proof of concept](https://github.com/ecrawford-0/Capstone/wiki/Malicious-NFC-proof-of-concept)

*** 

### RFID related tasks 
The first task I was going to work on was RFID Relay Attack emulation. However, this was changed to be broken int two tasks focused on RFID security vulnerabilities.

**Associated Discrete task issues**
- [RFID Vulnerabilities - Relay Attcks](https://github.com/ecrawford-0/Capstone/issues/62)
- [RFID Vulnerabilities - Member ID Cards](https://github.com/ecrawford-0/Capstone/issues/63)

**Associated Wiki page**
- [RFID Security Vulnerabiltieis](https://github.com/ecrawford-0/Capstone/wiki/RFID-Security-Vulnerabilities)

The next task I worked on was durability testing for RFID cards.

**Associated Discrete task issue**
- [Break an RFID card](https://github.com/ecrawford-0/Capstone/issues/69)

**Associated Wiki page**
- [RFID Security Vulnerabiltieis](https://github.com/ecrawford-0/Capstone/wiki/RFID-Security-Vulnerabilities)

The last task I worked on was durability testing for NFC cards.

**Associated Discrete task issue**
- [Break an NFC card](https://github.com/ecrawford-0/Capstone/issues/70)

**Associated Wiki page**
- [RFID Security Vulnerabiltieis](https://github.com/ecrawford-0/Capstone/wiki/NFC-Security-Vulnerabilities)

## Links to Weekly Reflections 

- [Blaise's Weekly Reflection](https://github.com/ecrawford-0/Capstone/wiki/Blaise-Reflections)
- [Emily's Weekly Reflection](https://github.com/ecrawford-0/Capstone/wiki/Emily's-Weekly-Reflection)
