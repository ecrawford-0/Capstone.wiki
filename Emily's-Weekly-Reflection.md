## Week 13
### Summary of accomplishments, tasks worked on, tasks completed
This week was focused on preparation for the symposium. On Saturday I presented at the symposium. 
### Issues encountered and how you addressed them
No issues encountered. 
### Skills acquired or strengthened and lessons learned
I strengthened public speaking as I presented my capstone at the symposium this weekend. 
### Thoughts/ideas that may impact the next week of work on your Capstone
None the capstone is finished. 
***
## Week 12

### Summary of accomplishments, tasks worked on, tasks completed
For this week I did my write up for the results, I also recorded the demo video. I also worked with Blaise on preparing for the symposium. I worked together to design the poster for the symposium.
### Issues encountered and how you addressed them
No issues were encountered, work mostly revolved around preparing for the symposium.

### Skills acquired or strengthened and lessons learned
I learned how to use canva for designing the poster. 

### Thoughts/ideas that may impact the next week of work on your Capstone
None, at this point we're pretty much done.
***
## Week 11

### Summary of accomplishments, tasks worked on, tasks completed
For this week I tried to get the bulk of the technical testing work for the RFID cabinet. I completed the [Setup environment - RF cabinet lock](https://github.com/ecrawford-0/Capstone/issues/89) and [Create test(s) to perform on RF cabinet lock](https://github.com/ecrawford-0/Capstone/issues/91) tasks. I also performed and worked on the [Testing - RF cabinet lock](https://github.com/ecrawford-0/Capstone/issues/93), [RF cabinet - Compare and Contrast test](https://github.com/ecrawford-0/Capstone/issues/97), [RF cabinet - clone master/guest keys test](https://github.com/ecrawford-0/Capstone/issues/98), and [RF cabinet - registering 2 cards with the same uid](https://github.com/ecrawford-0/Capstone/issues/99) tasks I only need to formally write up findings.

 
### Issues encountered and how you addressed them

There was a small issue when I was trying to get the lock to stick to inside of by cabinet it kept falling off, we fixed this by screwing it into the box and it the lock hasn't fallen again.  

### Skills acquired or strengthened and lessons learned
This RFID cabinet lock is much less secure than other devices we tested. 

### Thoughts/ideas that may impact the next week of work on your Capstone
I was planning of trying to get all the technical tasks done during this week so we have enough time to prepare for the symposium. 
***

## Week 10

### Summary of accomplishments, tasks worked on, tasks completed
This week was focused on wrapping up all tasks and recording the demo. I closed out some tasks that were still open including the [Attempt logging nfc traffic on different devices](https://github.com/ecrawford-0/Capstone/issues/82) and the [Analyze logcat data](https://github.com/ecrawford-0/Capstone/issues/83) task. The demo video was also recorded and uploaded.

### Issues encountered and how you addressed them
There weren't too many issues encountered, I did notice that the logs from scanning a card with nfc tools app wasn't as verbose as when scanning with the Tag Info app. So I used the Tag Info app more for analysis.

### Skills acquired or strengthened and lessons learned
I learned more about adb logcat and what kind logs are created when scanning an nfc card with different apps creates different types of logs.

### Thoughts/ideas that may impact the next week of work on your Capstone
No new thoughts, I was thinking we would perform disassembly the first week unless we get the RFID keypad and RFID cabinet hardware before then.

***
## Week 9
### Summary of accomplishments, tasks worked on, tasks completed
For this week I focused working on the [Attempt logging nfc traffic on different devices](https://github.com/ecrawford-0/Capstone/issues/82) task and started the working on the [Analyze logcat data](https://github.com/ecrawford-0/Capstone/issues/83) task. I also closed out the [Nexus Huawei Phone - Research](https://github.com/ecrawford-0/Capstone/issues/73) task as I feel I was able to find all the relevant information about the phone since there does not seem to be too much more information that would be helpful for our purposes. I also found out from testing that when an nfc card is read by the nexus phone, it will just open the link and gives no prompt for the user to choose if they want to open the link.

### Issues encountered and how you addressed them
I was encountering a fair amount of issues trying to find an effective way on how to log the android phone I tried a USB capture, but that didn't work, and then tried a wireshark wifi capture, however that also didn't work. I eventually found out that I could use adb commands which gave much more helpful information. 

### Skills acquired or strengthened and lessons learned
I strengthened more troubleshooting skills since it felt like the tasks I worked on required it.

### Thoughts/ideas that may impact the next week of work on your Capstone

After discussing with advisor and capstone partner we pushed off dismantle til later since the android phone has proven itself much more helpful since there are many more nfc related apps on the google play store compared to the apple store. So everything related to disassembly and testing will happen Sprint 4.

***
## Week 8

### Summary of accomplishments, tasks worked on, tasks completed
For this week, the first task [Nexus Huawei Phone - Research](https://github.com/ecrawford-0/Capstone/issues/73) I tried to gather as much background research on the Nexus phone we acquired for nfc hardware testing. I also found that our Nexus phone had a password, so we wiped it [Wipe phone and setup for nfc testing](https://github.com/ecrawford-0/Capstone/issues/80). I also installed the nfc tools to the phone.

### Issues encountered and how you addressed them
Since this first week was mostly research, I didn't run into too many big issues. The only thing was there didn't seem to be too much information on specifics about the phone's nfc capabilities. 

### Skills acquired or strengthened and lessons learned

I learned more about disassembling a phone and how difficult it will be.

### Thoughts/ideas that may impact the next week of work on your Capstone
I was thinking that since we will have a very low chance of successfully disassembling the phone in a way that we could put it back together, the actual disassembly should probably happen last.


***
## Week 7

### Summary of accomplishments, tasks worked on, tasks completed
For this week I focused on trying to make progress for the [Threat Actor Scenario Prep - compromised point of sales terminal](https://github.com/ecrawford-0/Capstone/issues/57) task. I created and finished a new task called [NFC vulnerabilities grand writeup](https://github.com/ecrawford-0/Capstone/issues/71), this sprint had many attack scenarios that didn't work as we wanted, but it may be helpful to document the success and failure if someone where to take this capstone over next year. I also worked on cleaning up the wiki page, which included reorganizing the homepage and references pages. Lastly I recorded the demo video with blaise. 


### Issues encountered and how you addressed them
I worked on the [Threat Actor Scenario Prep - compromised point of sales terminal](https://github.com/ecrawford-0/Capstone/issues/57) task, however it ultimately did not work. It came down to a lack of sufficient hardware. I also think in my [Threat Actor Scenario Prep - Emulating bank card and making a purchase using nfc](https://github.com/ecrawford-0/Capstone/issues/64) task, it could've been the compromised point of sales task, but I wanted to see if I could do more and ultimately I couldn't with what I had. In the end I decided to scrap that specific tasks. I did find more research on how to do the scenario to a much greater degree of detail. 


### Skills acquired or strengthened and lessons learned
In this sprint I tried to use ChatGPT for trying to brainstorm scenarios I could simulate, however it can sometimes lead me down a rabbit hole that can't work with what I have so that is something I'll remember when trying to use it in the future. 

### Thoughts/ideas that may impact the next week of work on your Capstone
As discussed earlier Blaise and I will be trying to focus more on hardware of NFC and possibly finding any security vulnerabilities with it. 
***
## Week 6 

### Summary of accomplishments, tasks worked on, tasks completed

For this week I worked the [Threat Actor Scenario Execution - Emulating bank card and making a purchase using nfc](https://github.com/ecrawford-0/Capstone/issues/65) task. Additionally both myself and Blaise [meet with professor Ali Hadi](https://github.com/ecrawford-0/Capstone/issues/67) to discuss NFC malware and the feasibility in preparation for sprint 3. Lastly I created a new task called [Malicious NFC Tag Proof of Concept](https://github.com/ecrawford-0/Capstone/issues/40) for creating a malicious nfc tag proof of concept and documented the procedure and implications.   

### Issues encountered and how you addressed them
During our meeting with Ali, we found out the nfc malware couldn't be its own sprint, we found that by using the nfc tools application I have already been using the entire time it would be easier than expected to create a malicious nfc tools proof of concept. With this I still wanted to cover the topic as we previously planned, but it just became a task instead of a full-blown sprint. As discussed in the Sprint 2 update meeting on 2/24, we would change sprint 3 to be more hardware focused overall. 

### Skills acquired or strengthened and lessons learned
I learned that with some of these testing it was good that we weren't finding vulnerabilities. It means that the technology is secure which is a good fining on its own. 

### Thoughts/ideas that may impact the next week of work on your Capstone
Next week will be for wrapping up sprint 2 and possibly tackling compromised Point of sales simulation. However, if I can't tackle it then I would say we have enough information already gathered from the previous two simulations/vulnerabilities explored for NFC. 
***
## Week 5

### Summary of accomplishments, tasks worked on, tasks completed

I worked on the prep task for [threat actor scenario - MITM attack with Flipper Zero and apple pay](https://github.com/ecrawford-0/Capstone/issues/56), and I created and finished a new task called [Threat Actor Scenario Prep - Emulating bank card and making a purchase using nfc](https://github.com/ecrawford-0/Capstone/issues/65). I also did some preliminary work and testing for [Threat Actor Scenario Prep - compromised point of sales terminal](https://github.com/ecrawford-0/Capstone/issues/57)

### Issues encountered and how you addressed them

While working on the prep task for [threat actor scenario - MITM attack with Flipper Zero and apple pay](https://github.com/ecrawford-0/Capstone/issues/56), I realized that it couldn't be done since how we would use apple pay, we wouldn't use nfc. So I had to scrap that task and scenario although. I created the scenario for seeing if I could emulate a bank card to make a purchase using nfc.
 
### Skills acquired or strengthened and lessons learned

I learned how to pivot when my current scenario isn't working. This was also the first time I tried to use chatGPT as a better google, and troubleshooting aid and for brainstorming when I got stuck. I also learned that this sprint may very well 

### Thoughts/ideas that may impact the next week of work on your Capstone

For next week I was going to perform the [Threat Actor Scenario Execution - Emulating bank card and making a purchase using nfc](https://github.com/ecrawford-0/Capstone/issues/65) task. Also I was going to look into 
***
## Week 4

### Summary of accomplishments, tasks worked on, tasks completed

For this week it was mainly focused on wrapping up everything. I was able finish the technical tasks I wanted to cover last week, so I mainly just prettied up the github page and recorded the demo video. I also started to add some technical tasks for next sprint. 

### Issues encountered and how you addressed them

Since I worked on no technical tasks this week, I didn't run into any issues. 

### Skills acquired or strengthened and lessons learned
The only skill I might have strengthened was organizing github wiki/project board since that was the main task I did.

### Thoughts/ideas that may impact the next week of work on your Capstone

I started to further define a few technical tasks such as Create/Define Environment for compromised point of sales terminal simulation and Attempt MITM attack with Flipper Zero and apple pay. 


***


## Week 3 

### Summary of accomplishments, tasks worked on, tasks completed
The biggest accomplishment for this sprint was that I able to read the packets and data changes made to nfc cards via the nfc tools and wireshark. I mainly worked and finished the [Capture NFC Reader packets when changing card details](https://github.com/users/ecrawford-0/projects/8/views/1?pane=issue&itemId=19119003) task. I also finished the [Interpret NFC reader packets task too](https://github.com/users/ecrawford-0/projects/8/views/1?pane=issue&itemId=18699677).  

### Issues encountered and how you addressed them
I had general issues with just trying to interpret the NFC data in wireshark. Especially trying to understand how commands were sent through, and how data looked. I addressed them by comparing data in wireshark to data from the nfc tools software and was able to figure out how data was represented. 

### Skills acquired or strengthened and lessons learned
 It was big that I was able to see how actual commands/functions via the nfc tools can be read by wireshark. 

### Thoughts/ideas that may impact the next week of work on your Capstone
I was planning on cleaning the wiki up for the demo. For the next sprint I was going to maybe think of seeing how my different bank cards are read by the ACR 122. 

***

## Week 2 

### Summary of accomplishments, tasks worked on, tasks completed
 This week I worked on setting up a windows vm to run all the nfc and network traffic capturing. I also explored a different software called nfc tools for reading nfc card data. I was able to this software to test writing, deleting, data and even resetting password. I was able to use wireshark to read nfc traffic from the reader and could even see what commands it runs. 

### Issues encountered and how you addressed them
There were two issues I ran into them this week. The first was that I couldn't get wireshark and the nfc tools to work at the same time on my vm. However when I tried another day, it worked for some reason. There was a vmware tools update which might have fixed my issue. The second issue I ran into was that the ACR software provided was extremely old and I couldn't figure out how to even make the program install. To address this I looked for a newer software that could read nfc data, which was the nfc tools software.    

### Skills acquired or strengthened and lessons learned

I was able to research and find a way to start interpreting nfc data and commands more meaningfully. I was also able to learn how to use the nfc tools software. 


### Thoughts/ideas that may impact the next week of work on your Capstone

I was thinking for next week I would want to double down on trying to interpret nfc data and commands. I also wanted to compare what kind of information the flipper can read from an nfc card compared to wireshark or nfc tools. I also wanted to see if writing to the nfc card is captured by wireshark or not too. 




