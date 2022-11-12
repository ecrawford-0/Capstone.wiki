## Introduction

The following will document research for different attacks we could perform and any necessary hardware required. 

## Contactless Payment Attacks
### Security Measures
All contactless debit and credit cards have built-in cryptographic keys that is verified by the card issuing network and bank. Transactions are protected by Triple DES or AES Symmetric Encryption. [1]

### Relay Attacks
A Threat Actor intercepts the transaction data during a contactless payment and re-transmit the data somewhere else.[1]

### Pre-Play Attacka
A Threat Actor compromises a Point-of-Sale (POS) Terminal to gather information from an unaware patron. This data is then relayed to another terminal elsewhere.[1]

### Eavesdropping/Man-in-the-Middle Attacks
A Threat Actor intercepts the radio-frequencies during a transactions. This can be mitigated with RFID protected wallets. [1]
This type of attack is also considered infeasible due the close proximity that the Threat Actor would need be within. [2] 

### Skimming and Cloning Attacks
Skimming occurs when a Threat Actor obtains information that can be used to commit fraud during a contactless payment. Cloning occurs when this information is copied and written to a new card. [1]

## Sources
1. _Akinyokun, Nicholas, and Vanessa Teague. “Security and Privacy Implications of NFC-Enabled Contactless Payment Systems.” Proceedings of the 12th International Conference on Availability, Reliability and Security, Association for Computing Machinery, 2017, pp. 1–10. ACM Digital Library, https://doi.org/10.1145/3098954.3103161._
2. _Akter, Sajeda, Tusher Chakraborty, et al. Can You Get into the Middle of Near Field Communication? IEEE Computer Society, 2017, pp. 365–73. www-computer-org.cobalt.champlain.edu, https://doi.org/10.1109/LCN.2017.39._

