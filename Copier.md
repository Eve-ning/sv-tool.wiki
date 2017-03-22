_Copies SVs to notes specified._

# Copier

## Input Note (*)
These are the notes that mark the places where you would want to copy the Timing Points to.  
Do take note that _"overlapping"_ of Timing Points are possible, so you might want to be careful.  
  
## Input Timing Point (*)
These are the Timing Points to be copied over to the notes specified.  
  
### Sample Code (Input) 
    Input Note (*): 00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
    Input Timing Point (*) <Type STOP to stop Input>:
    100,-50,4,2,0,15,0,0
    200,-100,4,2,0,15,1,0
    STOP

### Sample Code (Output)
    [Generating Code]
    1000.000,-50.000,4,2,0,15,0,0
    1100.000,-100.000,4,2,0,15,1,0
    1500.000,-50.000,4,2,0,15,0,0
    1600.000,-100.000,4,2,0,15,1,0
    2000.000,-50.000,4,2,0,15,0,0
    2100.000,-100.000,4,2,0,15,1,0
    2500.000,-50.000,4,2,0,15,0,0
    2600.000,-100.000,4,2,0,15,1,0
    3000.000,-50.000,4,2,0,15,0,0
    3100.000,-100.000,4,2,0,15,1,0