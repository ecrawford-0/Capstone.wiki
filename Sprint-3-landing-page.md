## Introduction
The following will document relevant information about sprint 3.

## Deliverable Statement
The purpose of this sprint is focused on learning about the nfc hardware inside of mobile devices. We want to see if there are any possible security implications/vulnerabilities by dissembling the technology. 

 
## Objectives

- Be able to successfully disassemble a mobile phone and document the process.
- Understand nfc hardware inside of the mobile phone.
- Determine if there are any ways to exploit nfc on a hardware level. 

## Discrete Tasks 

- [x] [Nexus Huawei Phone - Research](https://github.com/ecrawford-0/Capstone/issues/73)
- [x] [Wipe phone and setup for nfc testing](https://github.com/ecrawford-0/Capstone/issues/80)
- [x] [Attempt logging nfc traffic on different devices](https://github.com/ecrawford-0/Capstone/issues/82)
- [x] [Analyze logcat data](https://github.com/ecrawford-0/Capstone/issues/83)
- [x] [NFC - Misc Phone Testing](https://github.com/ecrawford-0/Capstone/issues/81)
- [x] [Clone Cash Card](https://github.com/ecrawford-0/Capstone/issues/85)
- [x] [Cash Card vs Clone Card Comparison](https://github.com/ecrawford-0/Capstone/issues/84)

### Abandoned Tasks 
- [Phone Overclocking - Research](https://github.com/ecrawford-0/Capstone/issues/75)
- [Phone Overclocking - Implementation](https://github.com/ecrawford-0/Capstone/issues/76)

### Tasks moved to next sprint 
- [Nexus Huawei Phone - Dismantle](https://github.com/ecrawford-0/Capstone/issues/77)
- [Nexus Huawei Phone - Hardware](https://github.com/ecrawford-0/Capstone/issues/78)
- [Nexus Huawei Phone - Reassemble](https://github.com/ecrawford-0/Capstone/issues/79)
[Project Board Link](https://github.com/users/ecrawford-0/projects/8)

_Tasks are subject to change, the list here was last updated on 3/31/23. The most up-to-date list of the tasks are located [here](https://github.com/users/ecrawford-0/projects/8/views/1) under the sprint 2 column of our kanban board. Discrete tasks are located at the bottom and are in a section separated by a card called "ℹ ======= Discrete Tasks ======= ℹ". Each task will have a label called "Technical task"._  

## Tasks completed 
For this Sprint only NFC was tested.

### Blaise's Tasks
Blaise's tasks were focused on testing NFC apps on the Android phone.

**Associated Discrete task issue**
- [NFC - Misc Phone Testing](https://github.com/ecrawford-0/Capstone/issues/81)
- [Clone Cash Card](https://github.com/ecrawford-0/Capstone/issues/85)
- [Cash Card vs Clone Card Comparison](https://github.com/ecrawford-0/Capstone/issues/84)

**Associated Wiki Page**
- [[NFC Taginfo App Testing]]

***

### Emily's Tasks


The first task I worked on was performing research on the provided android nexus phone. This included basic background information and whatever I could find on its nfc capabilities. I also looked into ways we could disassemble the device since our sprint was originally focused on tear down and possible manipulation of nfc capabilities. However I found out that from guides online it was fairly difficult and so I decided if we were going to take the phone apart this sprint it should occur late in the sprint. 


**Associated Discrete task issue**

- [Nexus Huawei Phone - Research](https://github.com/ecrawford-0/Capstone/issues/73)


**Associated Wiki Page**
- [Nexus Huawei Phone background information](https://github.com/ecrawford-0/Capstone/wiki/Nexus-Huawei-Phone-background-information)


Then I worked on was to wipe our provided Nexus phone and then installing necessary software. This step was important since without we couldn't use the phone. After I installed nfc tools so we could read nfc cards.

**Associated Discrete task issue**

- [Wipe phone and setup for nfc testing](https://github.com/ecrawford-0/Capstone/issues/80)

**Associated Wiki Page**

- [Wiping device](https://github.com/ecrawford-0/Capstone/wiki/Nexus-Huawei-Phone-background-information#wiping-device)


For the next task I looked to see if there was any way to log nfc traffic flow from the android device. For this I used adb logcat and was able to capture lots of traffic when using the nfc tag info app. 


**Associated Discrete task issue**
- [Attempt logging nfc traffic on different devices](https://github.com/ecrawford-0/Capstone/issues/82)

**Associated Wiki Page**

- [Additional NFC traffic logging on Android mobile devices](https://github.com/ecrawford-0/Capstone/wiki/Additional-NFC-traffic-logging-on-Android-mobile-devices/)

The next task I tried to make sense and analyze the logs as the logcat output was extremely verbose. I did find that there was some kind of password reading section that occurred when scanning a nfc card. 

**Associated Discrete task issue**
- [Analyze logcat data](https://github.com/ecrawford-0/Capstone/issues/83)

**Associated Wiki Page**
- [Data analysis](https://github.com/ecrawford-0/Capstone/wiki/Additional-NFC-traffic-logging-on-Android-mobile-devices#data-and-analysis)
## Outcomes

## Links to Weekly Reflections 

- [Blaise's Weekly Reflection](https://github.com/ecrawford-0/Capstone/wiki/Blaise-Reflections)
- [Emily's Weekly Reflection](https://github.com/ecrawford-0/Capstone/wiki/Emily's-Weekly-Reflection)
