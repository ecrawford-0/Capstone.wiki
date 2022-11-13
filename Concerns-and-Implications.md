## Legal Implications
### Flipperzero
Due Flipperzero's range of capabilities it is easy to tow the border of illegal activity. With ill intention, the Flipperzero can be used to unlock cars, steal credit card information, interfere with traffic lights, and steal access control. The company behind the device takes the law seriously and ensures that all proper certifications and customs are met before sale.

### Mitigation
In using the Flipper Zero it is important to understand the full extend of what it is being used for. Usage of the Flipperzero should follow a strict standard to ensure the device is being used in a safe and legal manner. Relevant United States and Vermont laws should be understood to ensure that activity is non-illicit.

### Sources
These sources help to clearly identify the laws and regulations to follow when using the Flipper Zero.

- [H.R.4718 - Computer Fraud and Abuse Act of 1986](https://www.congress.gov/bill/99th-congress/house-bill/4718#:~:text=Computer%20Fraud%20and%20Abuse%20Act%20of%201986%20%2D%20Amends%20the%20Federal,the%20computer%20files%20of%20another.)
- [Vermont’s Computer Crime Chapter (13 V.S.A. Chapter 87)](https://legislature.vermont.gov/statutes/chapter/13/087)

## Ethical Concerns

### Personal Information & Access Control
Another concern that arises from using the Flipper Zero. The device can read, copy, and then write RFID cards. This leads to the possibility of creating copies of our Champlain IDs/work IDs. This is an ethical concern for a few reasons. First, each student was entrusted to use their student ID for just themselves and not other people. These IDs can be used to gain unauthorized access to certain buildings/resources. Second, some companies utilize RFID IDs but don't put any employee pictures or company branding on them. Using the Flipper's copying and writing capabilities someone could have an easier time making copies of a generic looking ID versus something more information/branding on it. 

### Mitigations
For concerns related to copying our Champlain ID we can make sure not to write to RFID cards so we don't accidently copy and save our IDs. For any tests where there would be copying IDs we would need to create a standard procedure that we would follow to minimize likelihood to error. For the second concern, it won't have much if any impact on us because we shouldn't be doing any long range testing. On the off-chance we would be doing any type of long range testing, again we would have a procedure for disposing of data collected.


### Sources

The first source highlights the college's policy. The section on Technology Lab and Studio Usage states information about student ID usage and access control.

_Academic Information and Policies - Champlain College - Acalog ACMSTM_. https://catalog.champlain.edu/content.php?catoid=32&navoid=861. Accessed 23 Oct. 2022.

This second source highlights ethical and privacy concerns about RFID, it also mentions how to stop RFID tags from transmitting such as using technology such as a faraday cage/blocker tags. This information could possibly be helpful if we do decide to do any long range testing, we could use principles discussed to limit the range in which we read RFID devices.

Francom, Joseph. “RFID: A SURVEY OF ETHICAL AND PRIVACY CONCERNS.” _Issues In Information Systems, 2007. DOI.org (Crossref)_, https://doi.org/10.48009/2_iis_2007_336-340.

## Economical Concerns

### NFC Vender Security Implications
NFC technology is now widely used by venders as an easy way to manage transactions. Patrons can use tap-to-pay with their bank cards, smart phone, watches, and even biometric implants. The concerns here lies in whether or not this technology can be leveraged by a Threat Actor. Read more: [[Attack Research]]

### Mitigation
Research into this concern revealed that NFC-related attacks are largely impractical or require a comprised point-of-sale terminal. Due to the limited rage of NFC, interference beyond this is not practical. Additionally, contactless debit and credit cards generally have built-in cryptographic keys that is verified by the card issuing network and bank. Transactions are protected by Triple DES or AES Symmetric Encryption. It's important to note that in the case of communication between two active NFC devices that the range is greatly increased. This leaves space open for interception by a Threat Actor. Otherwise, Venders and Patrons can relax knowing that this technology is generally safe.

### Sources
This first source was used to learn more about NFC contactless payments and the feasibility of exploitation. 

Akinyokun, Nicholas, and Vanessa Teague. “Security and Privacy Implications of NFC-Enabled Contactless Payment Systems.” Proceedings of the 12th International Conference on Availability, Reliability and Security, Association for Computing Machinery, 2017, pp. 1–10. ACM Digital Library, https://doi.org/10.1145/3098954.3103161.

This second source focused more on the practicality of man-in-the-middle attacks with NFC. 

Akter, Sajeda, Tusher Chakraborty, et al. Can You Get into the Middle of Near Field Communication? IEEE Computer Society, 2017, pp. 365–73. www-computer-org.cobalt.champlain.edu, https://doi.org/10.1109/LCN.2017.39.

# Safety/Health Concerns 

## FlipperZero and ACR 122U NFC Tool reader software
There are two health/safety concerns related to our capstone project. The first concern would be if our flipper device is somehow lost/stolen. Someone with malicious intent could use the other features the flipper zero has which includes unlocking cars, interfering with traffic lights, stealing bank card credentials, copying id card data, creating malicious USBs, work as a universal remote, control infrared controlled air conditioners, install flipper unleashed which has much more powerful hacking capabilities, and do more and many more possibilities. 

The other concern related to computer safety is that one piece of equipment we are using (ACR 122U NFC Tool reader) came with a piece of software. However on virus total this software was flagged as including a trojan virus. This is not ideal and puts our personal computers at risk. 



### Mitigation

In order to mitigate the probability of our flipper device ending in the wrong hands we will only do testing in our apartment, and when not in use the flipper is kept in very few designated places to reduce the likelihood of being lost. 

To mitigate the possible risks the ACR 122U NFC Tool reader software we will use the software in a VM, and won't be used unless necessary.  



### Sources



DarkFlippers. _Flipper Zero Unleased Firmware._ 12 Nov. 2022, https://github.com/DarkFlippers/unleashed-firmware.

This first source is the github for flipper unleashed firmware, this is the firmware which includes more functionality for the flipper. Even though it says to not use they're software for illegal/malicious purposes, someone could still use it for malicious purposes.

This second source is a link to the virus total detection summary of the  ACR 122U NFC Tool reader software. Specifically it detected Trojan.Siggen8.48915.

_VirusTotal._ https://www.virustotal.com/gui/file/96640031e47334f6f96c3df3d407425ae639c16a39263be32d0227d52f9fb75d. Accessed 12 Nov. 2022.