## Introduction

The following will document a few compliance frameworks which have RFID + NFC.


## NIST SP 800-98

This framework covers guidelines for securing radio frequency identification (RFID) systems that organizations should follow. Controls are divided into three families. 

- Management: Oversight of security for RFID. Management of an organization might need to update existing policies to address RFID implementations.  
- Operational: Actions performed on a daily basis by the system's administrators and users. 
- Technical: Controls that monitor or restrict actions that can be performed within a system.

[Here](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-98.pdf) is link to the publication

## ISO standards

_note: the standards can't be viewed for free and such, details can't be viewed_ 
- [ISO 14443](https://www.iso.org/standard/73599.html): Standard that specifies transmission protocol for card and security devices for personal identification - contactless proximity objects. 
- [ISO 15693](https://www.rfidcard.com/what-is-iso-15693-iso-15693-standard-for-nfc-tags/) Standard for regularize proximity tags that operate at 13.56 MHz, it allows for a maximum read range of 1 meter. NFC tags fall under this standard.  
- [ISO 28560-2:2018](https://www.iso.org/standard/75672.html): Encoding of RFID data based on ISO/IEC 15962 
- [ISO 18092](https://www.iso.org/standard/56692.html): Standard for communication modes for near field communication interface and protocol) NFCIP.

## [PCI Contactless Payments on COTS (CPoC)](https://docs-prv.pcisecuritystandards.org/CPoC/Standard/Contactless_Payments_on_COTS-Security_and_Test_Requirements-v1.0.pdf)


This document includes security and test requirements for Contactless Payments. This encompasses how NFC is used in contactless payments. It includes requirements any solution must have.  Some things of note include

security requirement 1.5 is about secure channels. It states that these channels should provide mutual authentication and ability to identify each component uniquely.  Requirement 1.5.2 Each secure channel must provide mutual authentication to uniquely identify each component
prior to exchanging sensitive data and protect against
MITM and replay attacks


### Other references

https://rfid4u.com/rfid-standards-mandates/

https://rfid4u.com/rfid-regulations/

