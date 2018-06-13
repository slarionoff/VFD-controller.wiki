## History
Once I've found a broken cashier without money box which had an VFD indicator on-board. No more electronics was there. I decided to take it home and try to run it. Seven years passed, I've managed to implement that. 

Display is made on the basis of SN75518N. This is a special driver for VFDs. It takes serial signal on input and transforms it to a parallel signal on output legs. 

I chose an RPi as a development device. I realize that a PC with Linux on-board is an overkill for this task, but I wanted to create a prototype first. So a program was written in Python in order to show time, date and weather (now only a stub).

## Plans
As currently picture on screen is not very stable, some waves are seen running back and forth, I want to try (given in order of implementation):
1. Re-write output part to C;
2. Create an indicator driver and use it to output the bit string;
3. Split solution to two parts, leaving bit string generation at RPi side and moving an output to one of development boards I have, possibly MSP430 based MSP-EXP430G2;

## Display photo
![Display front photo](https://radiokot.ru/forum/download/file.php?id=309801)

## Schematics
### Display Board
![Display board](https://radiokot.ru/forum/download/file.php?id=309768)

### Control Unit
![Control unit](https://radiokot.ru/forum/download/file.php?id=310818)

