## Introduction
The following will document testing I performed with the [NFC tools software](https://www.wakdev.com/en/apps/nfc-tools-pc-mac.html).

## Materials used
- ACR 122
- NFC card (NFC #1) 

## General Information

When I first opened the software and put the card on the reader, it lists out some general information about the card, such as what type of card it is, the UID, ATR, memory info, and if its protected by a password.
 
![image](https://user-images.githubusercontent.com/61421800/215288519-9c5c79f2-9f16-4f04-9dff-53f5022603bd.png)

## Writing to card 

One tab says `Write` selecting `Add a record`, there are several options of records to add 

![image](https://user-images.githubusercontent.com/61421800/215288715-f12dab16-461b-4f54-8afa-cf82fd058565.png)

I added a text record

![image](https://user-images.githubusercontent.com/61421800/215288865-0c75d17a-e7ec-4596-bb52-cae1343b48c2.png)

![image](https://user-images.githubusercontent.com/61421800/215288905-04e07fed-6d80-41f1-b9e5-749647ff7f2d.png)

Then click write 

![image](https://user-images.githubusercontent.com/61421800/215289168-79c28f10-01f4-48bd-928c-75629ddfd5c4.png)

On the information tab, the text record is added 

![image](https://user-images.githubusercontent.com/61421800/215289201-951d00ce-c6f6-42d1-9952-6354a7976618.png)

![image](https://user-images.githubusercontent.com/61421800/215289493-ecf69d6d-a8ba-4ff4-b107-e5dbd888ac96.png)

![image](https://user-images.githubusercontent.com/61421800/215289478-77ec1725-8085-4107-8f11-dd1156210493.png)


## Erasing card 

On the other tab, there is an option to erase

![image](https://user-images.githubusercontent.com/61421800/215289587-2c92bf8e-07db-45a6-bc99-37d715df75bd.png)

Then on the information tab. The record was removed 

![image](https://user-images.githubusercontent.com/61421800/215289614-10906b11-9f75-4672-bf5f-2d9a096866a1.png)

## Setting a password 

On the other tab, there is an option to set a password. 

![image](https://user-images.githubusercontent.com/61421800/215290046-7b4ff780-0347-404c-8a03-c2719e1b5df7.png)

![image](https://user-images.githubusercontent.com/61421800/215290060-00820483-a357-44fe-bf3b-5ef430adceb0.png)


After a password was set, the information tab will say the nfc card is protected by password. 

![image](https://user-images.githubusercontent.com/61421800/215290150-7634d691-dbdc-487a-8c1f-73d3c26debfa.png)


Trying to write a record to the card will fail because the card is write protected by the password. 

![image](https://user-images.githubusercontent.com/61421800/215290245-a0fb5de3-0efe-47a4-8c3d-d15061bd2993.png)

In order to write information to the card again the password needs to be removed 

![image](https://user-images.githubusercontent.com/61421800/215290345-ef8044bc-d169-42df-aa9d-00d49ea8597a.png)





