_Generates Measure Lines._

# Measure Lines

## Input Notes for Start, End, Start(2), End(2), Start(3) ... and so on
Simply put, the **1st, 3rd, 5th ...** notes indicate where you want to start generating Measure Lines and the **2nd, 4th, 6th ...** indicates where it should stop.  
In other words, Measure Lines will generate in between **Note 1 and 2**, then **Note 3 and 4** and so on ...  

## Input the ms gap between each timing point  
**ms** meaning milliseconds.  
This determines the distance between 2 timing points.

## Input the Timing Point to be replicated
In order to create these Measure Lines, the program needs a Timing Point to repeat over and over.  
**Make sure to input a BPM Line** unless you want to repeat an SV Line over and over again, which is possible too.  

### Sample Code (Input)

    Input Notes for Start, End, Start(2), End(2), Start(3) ... and so on
    Input Note (*): 00:01:000 (1000|3,1500|3,2000|3,2500|3) -
    Input the ms gap between each timing point [Double] (0.000000 ~ *): 100
    Input the Timing Point to be replicated:
    Input Timing Point (1): 1000,600,4,2,0,15,0,0

### Sample Code (Output)

    [Generating Code]
    1000.000,600.000,4,2,0,15,0,0
    1100.000,600.000,4,2,0,15,0,0
    1200.000,600.000,4,2,0,15,0,0
    1300.000,600.000,4,2,0,15,0,0
    1400.000,600.000,4,2,0,15,0,0
    1500.000,600.000,4,2,0,15,0,0
    2000.000,600.000,4,2,0,15,0,0
    2100.000,600.000,4,2,0,15,0,0
    2200.000,600.000,4,2,0,15,0,0
    2300.000,600.000,4,2,0,15,0,0
    2400.000,600.000,4,2,0,15,0,0
    2500.000,600.000,4,2,0,15,0,0
