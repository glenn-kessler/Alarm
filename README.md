# Alarm
DFRMini + PIR + Speaker: plays an mp3 when there's movement.

PIR1 AND PIR2 together shall trigger and finish playing the mp3.

Using DFRMini, this means, Pin ADKEY1 must be pulled LOW, either once or until the mp3 has finished playing.
Pin BUSY is HIGH when no mp3 is playing, otherwise LOW.

The two PIR must fire together...
$PIR = PIR_1  \land  PIR_2$

...only then, may the alarm be played until it's end: 
$ADKEY1 = \overline{PIR \land BUSY}$

![schematic](alarm.png)
