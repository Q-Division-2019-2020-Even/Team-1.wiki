# Functional specification.
1. Note is inserted into the machine through a noting connecting slot.
2.IR sensor placed near the note collecting slot detects the note. On detecting of note the DC motor starts working. the aluminium pipe attached to the DC motor starts turning and this makes the other aluminium pipe turn in the anticlockwise direction by connecting a 20 teeth gear to it.This the function of taking note inside.
3. Color sensor detects the note as soon as the note enters the machine. It detects the color of the note and sends the information to the Arduino.
4. Arduino uses the information given by the colour sensor to compute functions like total amount counted,total number of notes inserted with help of program.
5. after this note is made to fall down into note storing tray. 
6. once the note storing tray is completely filed the IR sensor placed at the rim of the tray detects it and sends to Arduino. Than display shows a messaged called "tray full".