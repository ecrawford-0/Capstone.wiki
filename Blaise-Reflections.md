## Week 2 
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