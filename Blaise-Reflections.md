## Sprint 1
### Week 2 : 1/22/23 - 1/29/23
* Summary of accomplishments, tasks worked on, tasks completed
  *  This week I figured out how I can analyze the raw RFID data of an RFID read
  *  Flipper Zero can be interfaced with through the COM3 port using PuTTY, [read more on the Flipper Zero wiki page](https://github.com/ecrawford-0/Capstone/wiki/Flipper-Zero#connecting-to-the-flipper-cli)
* Issues encountered and how you addressed them
  * The biggest issue this was determining how I could view the raw data. My first thought was to run a USB interface capture on Wireshark and plug-in the flipper. This was getting me nowhere, so I did some digging on the Flipper Forums and discovered that Flipper had a Cli and a Debug mode for this purpose.
* Skills acquired or strengthened and lessons learned
  * Being able to see the RAW RFID PSK and ASK data has furthered my understanding of RFID
  * I learned more about the Flipper's capabilities this week
* Thoughts/ideas that may impact the next week of work on your Capstone
  * Now that I know that Flipper Cli exists and it has built-in raw data analyzer, next week I will be looking into how to interpret this data. 
  * For next week, I'm also curios to know if I can still use a Wireshark-equivalent for the Serial COM3 port just to see if there is anything of note going on with that interaction.
  * I will do some more research this weekend on PSK and ASK, as this is a dense topic I am slowly understanding

### Week 3 : 1/30/23-2/5/23
* Summary of accomplishments, tasks worked on, tasks completed
  * Tasks worked on/completed this week include
    * Determining if Wireshark or a similar monitoring software can gain further insight into RFID data analysis
    * Interpreting the RFID data 
* Issues encountered and how you addressed them
  * Wireshark gave me a lot of issues, from crashing on USB capture to not showing any data, the solution was to use a different software called Device  Monitoring, which would log the COM3 Serial port. Using the qFlipper software, I mirrored flipper to my laptop and ran test emulating/reading RFID to generate data 
  * The raw RFID data gathered from last weeks tasks appeared to be incomprehensible at first glance, I reached out to a friend who works with RFID data and he told me that it looks like APDUs. Research into APDUs seemed to backup this claim. I also posted to the community forums for Flipper Zero and received one plausible reply, but will keep the post open for more responses later on. Read more: [[RAW RFID Findings]]
* Skills acquired or strengthened and lessons learned
  * Device Monitor showed me that the RFID data was heavily encoded and unusable to me. Likely its only useful to a computer that was built to decode it. This suggests that other tools would be required for a threat actor to intercept this data.
  * This also taught me when to pivot and push off tasks for later sprints. I could have spent hours messing around with these findings more but a more valuable use of time would be to finish this sprint clean.
* Thoughts/ideas that may impact the next week of work on your Capstone
  * The next sprint is all about data interception and threat actor scenarios. The findings from this week rules out using a 3rd party monitoring software to intercept any incoming data. Instead interception will fall upon the Flipper.

### Week 4 : 2/6/23-2/12/23
* Summary of accomplishments, tasks worked on, tasks completed
  * This week was focused on cleaning up the GitHub and recording the Demo video
* Issues encountered and how you addressed them
  * N/A
* Skills acquired or strengthened and lessons learned
  * N/A
* Thoughts/ideas that may impact the next week of work on your Capstone
  *  The next sprint is all about data interception and threat actor scenarios. The findings from this Sprint rules out using a 3rd party monitoring software to intercept any incoming RFID data. Instead interception will fall upon the Flipper.

## Sprint 2

### Week 5 : 2/13 - 2/19
* Summary of accomplishments, tasks worked on, tasks completed 
  * The tasks I was going to work on were preparations for two threat actor scenarios: Relay Attack and RFID Door unlock.
  * What I ended up working on was determining the vulnerabilities of RFID. 
  * Scheduled a meeting with Ali regarding NFC malware
* Issues encountered and how you addressed them
  * Upon attempting to create the threat actor scenarios, I realize it was not feasible, at least wit the technology at hand. As previously discovered, low-frequency RFID is not something easily intercepted. I attempted different methods of _covertly_ scanning my ID card and thinking of situations where a threat actor read the card.
  * What I decided to do instead was pivot the scope of this spring to focus on vulnerabilities instead. While I am unable to intercept the RFID signal when unlocking my door, I am able to emulate and clone the ID. (Please note I did not and will not clone my ID). This is a vulnerability by the reader, as it has no way to differ an id card from a relay device. Unlike the car in earlier testing.
* Skills acquired or strengthened and lessons learned
  * I further developed my ability to pivot and realizing when I am in too deep.
  * Found out that ChatGPT can be used as a better search engine than Google when troubleshooting very specific issues.
* Thoughts/ideas that may impact the next week of work on your Capstone
  * I would like to be able to clone an RFID card to a new card and then cut the new card in half to see how the data changes. However, I would need to find an ethical way to do this. It would be unethical for me to try this with my school ID. 

### Week 6 : 2/20 - 2/26
* Summary of accomplishments, tasks worked on, tasks completed 
  * Met with Ali
  * Broke NFC/RFID cards
  * Documented RFID Vulnerabilities
* Issues encountered and how you addressed them
  * In the meeting with Ali we figured out that NFC Malware is not going to be a dense enough task for us to complete in Sprint 3 on this short notice. We will instead focus little on making the Malware POC and also look at other RFID/NFC hardware from IoT at LC.
* Skills acquired or strengthened and lessons learned
  * Having a Security feature not be exploitable is a good thing 
* Thoughts/ideas that may impact the next week of work on your Capstone
  * I may look into Flipper Zero software addons to expand its toolkit

### Week 7 : 2/27 - 3/5
* Summary of accomplishments, tasks worked on, tasks completed 
  * Met with Tom Claflin to procure a smart phone from the next sprint
  * Finished documenting RFID vulnerabilities
  * Cleaned up the GitHub
  * Demonstration
* Issues encountered and how you addressed them
  * It was difficult to determine id there was anymore work I could do for this Sprint but decided to find some resources to help Emily in determining if we could do the Pos test and clean up documentation
* Skills acquired or strengthened and lessons learned
  * I need to work on thinking a little more before doing. I jumped into the durability testing and didn't think about properly recording what I was doing
* Thoughts/ideas that may impact the next week of work on your Capstone
  * We are allowed to return the phone in any condition, which allows us to take apart the phone and test the NFC chip

## Sprint 3
### Week 8 : 3/13-3/19
* Summary of accomplishments, tasks worked on, tasks completed 
  * Creating the Sprint 3 landing page and associated tasks
  * Researched Phone Overclocking and the Nexus 6P
  * Experimenting with Flipper and Nexus
* Issues encountered and how you addressed them
  * N/A
* Skills acquired or strengthened and lessons learned
  * Overclocking a phone is not really a thing, but the Nexus opens up more opportunitys as a sandbox NFC enviornment 
* Thoughts/ideas that may impact the next week of work on your Capstone
  * The NFCTools app on the Nexus phone opens up a lot more features to test NFC and is another lens to analyze the data under
### Week 9 : 3/20-3/26
* Summary of accomplishments, tasks worked on, tasks completed 
  * Experimenting with NFC apps on Nexus 6P
  * Documenting findings
* Issues encountered and how you addressed them
  * N/A
* Skills acquired or strengthened and lessons learned
  * My analytical and data interpretation skills have strengthened this week after having to interpret NFC tag data.
* Thoughts/ideas that may impact the next week of work on your Capstone
  * Seeing that certain data is locked behind passwords it may be safe to assume that NFC card cloning with cards that have locked data (such as a bank card) may not be possible, proving that they are secure.
### Week 10 : 3/27-4/2
* Summary of accomplishments, tasks worked on, tasks completed 
  * Wrapping up lingering tasks
  * Cleaning up wiki and documentation
  * Creating Demo
* Issues encountered and how you addressed them
  * N/A
* Skills acquired or strengthened and lessons learned
  * N/A
* Thoughts/ideas that may impact the next week of work on your Capstone
  * With only a few weeks left, I want to make sure that we get everything we wanted to done and not take any new tasks that we can't finish in time.

## Sprint 4
### Week 11 : 4/3 - 4/9
* Summary of accomplishments, tasks worked on, tasks completed 
  * Setup RFID AC Environment
  * Performed a clone test
  * Performed bruteforce related test
  * Documented findings
* Issues encountered and how you addressed them
  * I couldn't find any RFID bruteforce applications despite seeing videos of proof of concept, so instead I used the flipper's manual add feature as a poc
* Skills acquired or strengthened and lessons learned
  * Being stonewalled by Security features are a finding and not a hinderance to the project
* Thoughts/ideas that may impact the next week of work on your Capstone
  * The access controller may let off an odor in use, will keep this in  mind for the presentation and want to space out its usage

### Week 12 : 4/10 - 4/16
* Summary of accomplishments, tasks worked on, tasks completed 
  * Met with Joe
  * Wraped up documentation
  * Created a poster for presentation
* Issues encountered and how you addressed them
  * N/A
* Skills acquired or strengthened and lessons learned
  * Graphic design improvement
* Thoughts/ideas that may impact the next week of work on your Capstone
  * We need power and space ⚡

### Week 13 : 4/11 - 4/23
* Summary of accomplishments, tasks worked on, tasks completed 
  * Planned for Capstone
  * Presented Capstone
* Issues encountered and how you addressed them
  * I was very thirsty and losing my voice during the presentation. I address this by having Emily do more talking and had a friend get me a lemonade from the refreshment table.
* Skills acquired or strengthened and lessons learned
  * Hydration is important when giving talks.
* Thoughts/ideas that may impact the next week of work on your Capstone
  * Next week of capstone?? 🥴