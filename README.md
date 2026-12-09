# Motor Driver Breakout Board
This is a KiCad 10 designed breakout board for the DRV8833PW IC that allows for control of 2 DC motors. It is hand solderable for intermediate soldering skill. It is designed to be bread-board compatible.

## Manufacturing review
I ordered 30 boards from JLCPCB and were completed to a high quality. As this design uses castellated pins ([Guidance](https://jlcpcb.com/blog/castellated-pcbs-introduction-and-design-requirements)) I used an Enig gold finish that is slightly more expensive but ensures there is a fine flat finish which will allow the board to be soldered onto larger boards with greater ease. To save money I did not select the castellated board finish to save money and there was manual finishing required but they are electrically functional.
![Manufactured board](manufactured_board.jpeg)

## Assembly review
Very standard, the main challenge is drag soldering the IC with plenty of flux. This is a great task to get more comfortable soldering if you are new to it.

## Testing review
Not placing silkscreen labels on the pins was an obvious mistake. It made life quite frustrating having to refer to the board layout. The Dupont pins were slightly angled which was frustrating and required a little force to get into the breadboard, more care should have been taken. Finally, a power led would have been useful to see when it powers up. However, the board was functional on first attempt which is always nice!
