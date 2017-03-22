_Generates Timing Points in such a way that it creates an illusion of constant snapping._

# False (SV)
  
**This is very similar to [Stutter](https://github.com/Eve-ning/sv-tool/wiki/Stutter) I'd suggest you to read that first if you want to use this as I'll be skipping most prompt explanations.**

## Input the reference gap with 2 notes
The _"reference gap"_ here means what distance do you want to fake in all notes.  
Let's say you want to fake a 1/2 to a 1/4, you'll input 2 notes that are 1/4 apart and the program will intentionally slow the [Stutter](https://github.com/Eve-ning/sv-tool/wiki/Stutter) by 50% so as to create this illusion that the snap is actually 1/4 instead of 1/2.

### Sample Code (Input)

    Input Note (*): 00:01:000 (1000|3,2000|3,2500|3,3000|3) -
    Input the reference gap with 2 notes:
    Input Note (2): 00:01:000 (2000|3,2500|3) -
    Input Average SV [Double] (0.100000 ~ 10.000000): 1
    Input Threshold [Double] (0.000000 ~ 100.000000): 10
    Input Initial SV [Double] [0.100000 ~ 9.100000]: 1.5

### Sample Code (Output)

    [Generating Code]
    1000.000,-133.333,4,2,0,15,0,0
    1100.000,-211.765,4,2,0,15,0,0
    2000.000,-66.667,4,2,0,15,0,0
    2050.000,-105.882,4,2,0,15,0,0
    2500.000,-66.667,4,2,0,15,0,0
    2550.000,-105.882,4,2,0,15,0,0
    3000.000,-100.000,4,2,0,15,0,0

# False (BPM)

## Sample Code (Input)

    Input Note (*): 00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
    Input the reference gap with 2 notes:
    Input Note (2): 00:01:000 (2000|3,2500|3) -
    Input Average BPM [Double] (0.000000 ~ *): 120
    Input Threshold [Double] (0.000000 ~ 100.000000): 10
    Input Initial BPM [Double] [0.001000 ~ *]: 180

## Sample Code (Output)

    [Generating Code]
    1000.000,333.333,4,2,0,15,1,0
    1050.000,529.412,4,2,0,15,1,0
    1500.000,333.333,4,2,0,15,1,0
    1550.000,529.412,4,2,0,15,1,0
    2000.000,333.333,4,2,0,15,1,0
    2050.000,529.412,4,2,0,15,1,0
    2500.000,333.333,4,2,0,15,1,0
    2550.000,529.412,4,2,0,15,1,0
    3000.000,500.000,4,2,0,15,1,0