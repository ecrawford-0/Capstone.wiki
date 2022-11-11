## Introduction
This page will include methodology and testing for NFC range capabilities.


## Research/References


## Testing Procedure
The following includes testing procedure we used to determine the range capabilities of NFC.

Below is a picture of the testing environment

![image](https://user-images.githubusercontent.com/61421800/201205104-d8b8c602-9b97-4a27-8ea2-23faa88c0812.png)




### Materials USed 

- Ntag215 NFC card
- Mifare Classic 1K NFC card
- ACR 122U NFC Tool reader 
- Ntag213 NFC tag
- Flipper Zero
- Phone
- Ruler

### Prereqs

To ensure greater accuracy the Ntag213 NFC tag was placed on a paper business card. Also since the two NFC cards look identical they were labeled and the Flipper Zero was used to identify the type of NFC they all used.  

![image](https://user-images.githubusercontent.com/61421800/201202198-2908ade0-99b5-4b1c-b025-74edce8d0cfb.png)

![image](https://user-images.githubusercontent.com/61421800/201202245-4e930c78-e1df-4bd6-b11d-2545e25e5a5a.png)

![image](https://user-images.githubusercontent.com/61421800/201202257-859a2877-4cdd-4d22-880c-eca5cee11325.png)


### Procedure

1. Person A would set the the NFC tool so that it is in a vertical position, perpendicular to the table. 
2. The ruler was placed flat on the table surface and perpendicular to the NFC tool. 
3. Person A would be responsible for filming the video. 
4. Person B would hold the NFC card and slowly move towards the NFC tool reader. 
5. Once the NFC tool reader would make the beeping noise, and led light would change to green, indicating the card was read, Person B would not move the card so Person A could read the distance.
6. Steps 4-5 would be repeated 3 times to ensure accuracy.
7. Steps 4-6 would be repeated, but change the direction and or orientation.
8. Steps 4-7 would be repeated, but the NFC card/tag tested is changed

## Data

The following are the results of the test.

| Label | NFC device | Trial # | Direction  (label/tag facing towards reader/facing away from reader) | Orientation (vertical/horizontal) | Distance read (cm) |  
| ----- | ---------- | ------- | -------------------------------------------------------------------- | --------------------------------- |------------------- |
| NFC-1 | Ntag215    |    1    |  label facing away from reader  |  vertical    | 6.0  |
| NFC-1 | Ntag215    |    2    |  label facing away from reader  |  vertical    | 5.9  |
| NFC-1 | Ntag215    |    3    |  label facing away from reader  |  vertical    | 5.9  |
| NFC-1 | Ntag215    |    4    |  label facing reader |  vertical    | 5.5  |                   
| NFC-1 | Ntag215    |    5    |  label facing reader |  vertical    | 5.8  |
| NFC-1 | Ntag215    |    6    |  label facing reader |  vertical    | 5.5  |
| NFC-1 | Ntag215    |    7    |  label facing reader |  horizontal  | 4.5  |
| NFC-1 | Ntag215    |    8    |  label facing reader |  horizontal  | 5.0  |
| NFC-1 | Ntag215    |    9    |  label facing reader |  horizontal  | 4.8  |
| NFC-1 | Ntag215    |    10   |  label facing away from reader  |  horizontal  | 4.9  |
| NFC-1 | Ntag215    |    11   |  label facing away from reader  |  horizontal  | 4.9  |
| NFC-1 | Ntag215    |    12   |  label facing away from reader  |  horizontal  | 5.0  |

| Label | NFC device | Trial # | Direction  (label/tag facing towards reader/facing away from reader) | Orientation (vertical/horizontal) | Distance read (cm) |  
| ----- | ---------- | ------- | -------------------------------------------------------------------- | --------------------------------- |------------------- |
| NFC-2 | Mifare Classic 1K |    1    | label facing away from reader | vertical  | 6.4  |   
| NFC-2 | Mifare Classic 1K |    2    | label facing away from reader | vertical  | 6.4  |
| NFC-2 | Mifare Classic 1K |    3    | label facing away from reader | vertical  | 6.4  |
| NFC-2 | Mifare Classic 1K |    4    | label facing reader| vertical  | 6.0  |   
| NFC-2 | Mifare Classic 1K |    5    | label facing reader| vertical  | 6.5  |
| NFC-2 | Mifare Classic 1K |    6    | label facing reader| vertical  | 6.5  |
| NFC-2 | Mifare Classic 1K |    7    | label facing reader| horizontal| 5.2  |   
| NFC-2 | Mifare Classic 1K |    8    | label facing reader| horizontal| 5.4  |
| NFC-2 | Mifare Classic 1K |    9    | label facing reader| horizontal| 5.3  |
| NFC-2 | Mifare Classic 1K |    10   | label facing away from reader | horizontal| 4.8  |   
| NFC-2 | Mifare Classic 1K |    11   | label facing away from reader | horizontal| 5.0  |
| NFC-2 | Mifare Classic 1K |    12   | label facing away from reader | horizontal| 5.0  |



| Label | NFC device | Trial # | Direction  (label/tag facing towards reader/facing away from reader) | Orientation (vertical/horizontal) | Distance read (cm) |  
| ----- | ---------- | ------- | -------------------------------------------------------------------- | --------------------------------- |------------------- | 
| The only NFC tag  | Ntag213    |    1    | label facing away from reader | vertical | 3.3  | 
| The only NFC tag  | Ntag213    |    2    | label facing away from reader | vertical | 3.2  |
| The only NFC tag  | Ntag213    |    3    | label facing away from reader | vertical | 3.3  |                   
| The only NFC tag  | Ntag213    |    4    | label facing reader | vertical | 3.8 | 
| The only NFC tag  | Ntag213    |    5    | label facing reader | vertical | 3.9 |
| The only NFC tag  | Ntag213    |    6    | label facing reader | vertical | 4.0  |   
| The only NFC tag  | Ntag213    |    7    | label facing away from reader | horizontal | 2.5  | 
| The only NFC tag  | Ntag213    |    8    | label facing away from reader | horizontal | 2.6  |
| The only NFC tag  | Ntag213    |    9    | label facing away from reader | horizontal | 2.3  |      
| The only NFC tag  | Ntag213    |    10   | label facing reader | horizontal | 2.7  | 
| The only NFC tag  | Ntag213    |    11   | label facing reader | horizontal | 2.4  |
| The only NFC tag  | Ntag213    |    12   | label facing reader | horizontal | 2.5  |      

[Here is a link to video of testing](https://drive.google.com/file/d/1RUVvW2L-KhXnlrsNgwo3vWxPGUy2e32x/view?usp=sharing)

[![image](https://user-images.githubusercontent.com/61421800/201205974-b3f6fa0f-ef42-4cd9-b36b-1f3d71eb6afd.png)](https://drive.google.com/file/d/1RUVvW2L-KhXnlrsNgwo3vWxPGUy2e32x/view?usp=sharing)


## Conclusion


The Ntag213 had the shortest range with an average read distance of cm 3.0cm. 


For the two NFC cards they both had slightly longer read distance, the Ntag 215 had an average read distance of 5.3cmm, and the Mifare Classic 1K had an average read distance of 5.7cm. 

In the case for both the cards there wasn't a big difference of whether the card was facing the tag reader or facing away from the reader. It did seem to make some difference of the orientation. For both the cards they were able to read a farther distance when in the vertical position compared to in a horizontal position.  

In the case for the Ntag213 it did make a slight difference for whether the tag was facing towards or away from the reader, but there was an even more noticable difference when the tag was held in a vertical or horizontal orientation.
