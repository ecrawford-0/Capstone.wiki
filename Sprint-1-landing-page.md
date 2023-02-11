## Introduction

The following will document relevant information about sprint 1.

## Deliverable Statement 
The purpose of this sprint is to develop a way to read and meaningfully interpret RFID and NFC traffic/logs  

## Objectives and Outcomes
We would like to accomplish the following from this sprint 
- Setup an environment including necessary software  with the capability to read RFID and NFC traffic 
- Read NFC and RFID traffic/logs 
- Interpret and understand the data/packets collected 
- Use wireshark to see how the NFC and RFID traffic looks like in real-time

## Discrete Tasks 
_These tasks were last updated to this page on 2/6/23_

- [x] [Finish setting up NFC reading virtual environment](https://github.com/ecrawford-0/Capstone/issues/47)
- [x] [Capture NFC Reader packets](https://github.com/ecrawford-0/Capstone/issues/6)
- [x] [General NFC tools testing](https://github.com/ecrawford-0/Capstone/issues/54) 
- [x] [Figure out how to run nfc tools and wireshark at the same time](https://github.com/ecrawford-0/Capstone/issues/49)
- [x] [Capture NFC Reader packets when changing card details](https://github.com/ecrawford-0/Capstone/issues/53)
- [x] [Interpret NFC Reader packets](https://github.com/ecrawford-0/Capstone/issues/46)
- [x] [Capture RFID Reader packets](https://github.com/ecrawford-0/Capstone/issues/7)
- [x] [Interpret RFID Reader packets](https://github.com/ecrawford-0/Capstone/issues/50)
- [x] [Determine if RFID data can be caught by Wireshark](https://github.com/ecrawford-0/Capstone/issues/52)

[Project Board Link](https://github.com/users/ecrawford-0/projects/8)


_The most up-to-date list of the tasks are located [here](https://github.com/users/ecrawford-0/projects/8/views/1) under the sprint 1 column of our kanban board. Discrete tasks are located at the bottom and are in a section separated by a card called "ℹ ======= Discrete Tasks ======= ℹ". Each task will have a task called "Technical task"._  

### [References Link](https://github.com/ecrawford-0/Capstone/wiki/References)

## Tasks completed
For this sprint most of the tasks revolved around research and building an understanding of NFC and RFID traffic to serve as a baseline for further sprints. 

### NFC related tasks
The first task worked on was to create a virtual environment for testing and capturing NFC traffic. The purpose was to have a separate environment which wouldn't get interference from network traffic on the host, and to download and use any NFC related software which may be otherwise unsafe on the host machine.

**Associated Discrete task issue**
- [Finish setting up NFC reading virtual environment](https://github.com/ecrawford-0/Capstone/issues/47)

**Associated wiki pages** 
- [NFC Capturing VM setup](https://github.com/ecrawford-0/Capstone/wiki/NFC-capturing-VM-setup)


The next task was installing other 3rd party software for working with the NFC cards. The first software that was going to be used didn't work on the virtual environment due to the age of the software. So a different software called NFC tools was downloaded and installed to the virtual environment instead. Testing was performed with this software to see what it could do and any limitations it had. 

**Associated Discrete task issue**
- [wiki page related to task]() 

**Associated wiki page**
- 









### RFID related tasks 
The first tasks worked on was capturing RFID packets. The purpose of this tasks was to understand what the raw RFID data looks like before being converted into human readable format. Flipper Zero debug mode allows for the raw analysis of RFID data. This can be viewed from the cli when connected via Serial COM3. 

**Associated Discrete task issue**
- [Capture RFID Reader packets](https://github.com/ecrawford-0/Capstone/issues/7)

**Associated wiki page**
- [Documentation on setting up raw RFID analysis](https://github.com/ecrawford-0/Capstone/wiki/Flipper-Zero#analyzing-raw-rfid) 

The next task was to determine if this data could be analyzed by a 3rd party software such as Wireshark. Wireshark bore no fruits. Device Monitoring Studio was also tested, however, this mainly showed a running log of the commands sent to the Flipper. The data that was logged from the Flipper was encoded and unusable.

**Associated Discrete task issue**
- [Determine if RFID data can be caught by Wireshark](https://github.com/ecrawford-0/Capstone/issues/52)

The last task was to interpret the raw RFID data that was collected in the first task.

**Associated Discrete task issue**
- [Interpret RFID Reader packets](https://github.com/ecrawford-0/Capstone/issues/50)

**Associated wiki page**
- [Raw RFID Analysis](https://github.com/ecrawford-0/Capstone/wiki/RAW-RFID-Findings#background-information)

## Outcomes 

## Links to Weekly Reflections

- [Blaise's Weekly Reflection](https://github.com/ecrawford-0/Capstone/wiki/Blaise-Reflections)
- [Emily's Weekly Reflection](https://github.com/ecrawford-0/Capstone/wiki/Emily's-Weekly-Reflection)

