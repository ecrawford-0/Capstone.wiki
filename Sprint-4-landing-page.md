## Introduction
The following will document relevant information about sprint 4.

## Deliverable Statement

 The purpose of this sprint will be testing out the security of rfid hardware and wrap up the project for the capstone presentations.

## Objectives
- Test the security of rfid hardware (rfid door lock, and cabinet lock)
- Wrap up any loose end tasks 
- Prepare for capstone presentation 
- Prepare capstone so it can be handed off to next student(s)

## Discrete Tasks 
- [x] [Setup environment - RF access controller](https://github.com/ecrawford-0/Capstone/issues/88)
- [x] [Setup environment - RF cabinet lock](https://github.com/ecrawford-0/Capstone/issues/89)
- [x] [Create test(s) to perform on RF access controller](https://github.com/ecrawford-0/Capstone/issues/90)
- [x] [Create test(s) to perform on RF cabinet lock](https://github.com/ecrawford-0/Capstone/issues/91)
- [x] [Testing - RF access controller](https://github.com/ecrawford-0/Capstone/issues/92)
- [x] [Testing - RF cabinet lock](https://github.com/ecrawford-0/Capstone/issues/93)
- [x] [RFID AC - Cloning](https://github.com/ecrawford-0/Capstone/issues/94)
- [x] [RFDI AC - Bruteforce](https://github.com/ecrawford-0/Capstone/issues/96)
- [x] [RFID AC - Signal Strength](https://github.com/ecrawford-0/Capstone/issues/95)
- [x] [RF cabinet - Compare and Contrast test](https://github.com/ecrawford-0/Capstone/issues/97)
- [x] [RF cabinet - clone master/guest keys test](https://github.com/ecrawford-0/Capstone/issues/98)
- [x] [RF cabinet - registering 2 cards with the same uid](https://github.com/ecrawford-0/Capstone/issues/99)
- [ ] [Capstone hand-off](https://github.com/ecrawford-0/Capstone/issues/100)
[Project Board Link](https://github.com/users/ecrawford-0/projects/8)

_Tasks are subject to change, the list here was last updated on 4/14/23. The most up-to-date list of the tasks are located [here](https://github.com/users/ecrawford-0/projects/8/views/1) under the sprint 4 column of our kanban board. Discrete tasks are located at the bottom and are in a section separated by a card called "ℹ ======= Discrete Tasks ======= ℹ". Each task will have a label called "Technical task"._  

## Tasks completed 
For this Sprint it was focused on RFID hardware. 

### Blaise's Tasks
My first task was to setup and configure the RFID Access Controller environment. This setup required a power supply unit and some electrical engineer to configure the access controller. These steps are documented in the associated wiki page. 

**Associated Discrete task issue**
- [Setup environment - RF access controller](https://github.com/ecrawford-0/Capstone/issues/88)

**Associated wiki page**
- [RFID Access Controller Setup](https://github.com/ecrawford-0/Capstone/wiki/RFID-access-control-environment#setup-procedure)

My next task was to create tests to perform on the RFID AC environment. The tests I came up with were testing the signal strength of the AC, cloning a registered RFID tag, and bruteforcing the AC.

**Associated Discrete task issue**
- [Create test(s) to perform on RF access controller](https://github.com/ecrawford-0/Capstone/issues/90)

Next, I did a simple signal strength test to determine if it could be exploited. It was relatively short range, so I could not use this to my advantage.

**Associated Discrete task issue**
- [RFID AC - Signal Strength](https://github.com/ecrawford-0/Capstone/issues/95) 

**Associate wiki page**
- [RFID Access Controller - General Information](https://github.com/ecrawford-0/Capstone/wiki/RFID-access-control-environment#general-information)

Next, I performed a test to see if I could clone the registered RFID tag and then gain access to the system. This would show that the AC is vulnerable to cloning attacks.

**Associated Discrete task issue**
- [RFID AC - Cloning](https://github.com/ecrawford-0/Capstone/issues/94) 

**Associate wiki page**
- [RFID Access Controller - Cloning Test](https://github.com/ecrawford-0/Capstone/wiki/RFID-access-control-environment#cloning)

The final task was to test if the AC controller could be bruteforce. Due to a lack of time and brutefoce scripting knowledge, I instead created a proof of concept by generating a virtual RFID card on the Flipper Zero with the same UID as the registered tag.

**Associated Discrete task issue**
- [RFID AC - Bruteforce](https://github.com/ecrawford-0/Capstone/issues/96)

**Associate wiki page**

- [RFID Access Controller - Bruteforce Test](https://github.com/ecrawford-0/Capstone/wiki/RFID-access-control-environment#manual-uid-additionbruteforce)

***

### Emily's Tasks

The first task I worked on was setting up the RF cabinet lock up first and mounted it to the inside of the of a box that could be used as a cabinet. I also confirmed how to pair a master card and guest cards to the lock.

**Associated Discrete task issue**
- [Setup environment - RF cabinet lock](https://github.com/ecrawford-0/Capstone/issues/89)

**Associated wiki page**

- [RFID cabinet environment setup](https://github.com/ecrawford-0/Capstone/wiki/RFID-cabinet-environment-setup)

The next task I worked on was creating and brainstorming tests I could perform on the cabinet. I created steps I could follow for each test. The tests I created were Comparing and Contrasting what the master key vs the guest keys looked like, attempting to clone the guest/master key and see what happens, and finally trying to register two cards with the same uid. 

**Associated Discrete task issues**
- [Create test(s) to perform on RF cabinet lock](https://github.com/ecrawford-0/Capstone/issues/91)
- [Testing - RF cabinet lock](https://github.com/ecrawford-0/Capstone/issues/93)
- [RF cabinet - Compare and Contrast test](https://github.com/ecrawford-0/Capstone/issues/97)
- [RF cabinet - clone master/guest keys test](https://github.com/ecrawford-0/Capstone/issues/98)
- [RF cabinet - registering 2 cards with the same uid](https://github.com/ecrawford-0/Capstone/issues/99)

**Associated wiki page**
- [RFID cabinet lock testing](https://github.com/ecrawford-0/Capstone/wiki/RFID-cabinet-lock-testing)



## Outcomes
The outcome of this sprint was successful. We were able to find some possible vulnerabilities in the RF access controller and RF cabinet lock. We also finished the overall capstone project in a place we are satisfied with. 

## [References](https://github.com/ecrawford-0/Capstone/wiki/References#sprint-2023---sprint-4-sources-used) 

## Links to Weekly Reflections 

- [Blaise's Weekly Reflection](https://github.com/ecrawford-0/Capstone/wiki/Blaise-Reflections)
- [Emily's Weekly Reflection](https://github.com/ecrawford-0/Capstone/wiki/Emily's-Weekly-Reflection)
