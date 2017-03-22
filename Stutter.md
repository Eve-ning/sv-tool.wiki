_Creates Timing Points that create a shaking effect._
  
# Stutter (SV)
  
## Input Note (*)  
These are the notes that will be participating in the Stutter effect.  
You are allowed to input as many notes as you want.  
With multiple inputs, the program will chain the stutter effect with the same parameters you input in the following prompts.  

## Input Average SV
To put it simply, the program will try to create an effect that will **look** like this speed.  
Most of the time, you'd use **1.0** so as to make your maps sightread-able but it's up to you on what value you choose to use in the end.  

**Tip: Do not use anything close to 0.1 or 10.0 as you will have very little options to work with in the following parameters**

## Input Threshold
A layman description where you would want to place the 2nd SV.  
The input relates to the distance from the first note of every sequence, from 0 to 100, where 100 is the following note.  
For example, if your 2nd SV is right in the middle of 2 notes, the threshold here would be **50**.  
  
## Input Initial SV
The program will calculate the range that is allowed for you to generate SVs while maintaining all SVs to be **>0.1 and <10.0**

### Sample Code (Input)

    Input Note (*): 00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
    Input Average SV [Double] (0.100000 ~ 10.000000): 1
    Input Threshold [Double] (0.000000 ~ 100.000000): 50
    Input Initial SV [Double] [0.100000 ~ 1.900000]: 1.5

### Sample Code (Output)

    [Generating Code]
    1000.000,-66.667,4,2,0,15,0,0
    1250.000,-200.000,4,2,0,15,0,0
    1500.000,-66.667,4,2,0,15,0,0
    1750.000,-200.000,4,2,0,15,0,0
    2000.000,-66.667,4,2,0,15,0,0
    2250.000,-200.000,4,2,0,15,0,0
    2500.000,-66.667,4,2,0,15,0,0
    2750.000,-200.000,4,2,0,15,0,0
    3000.000,-100.000,4,2,0,15,0,0
  
# Stutter (BPM)

## Input Average BPM
To put it simply, the program will try to create an effect that will **look** like this BPM.  
I'd assume if you're using this you know what you are doing.  
  
**Tip: Do not use anything close to 0 or infinity as you will have very little options to work with in the following parameters**
  
## Input Initial BPM
The program will calculate the range that is allowed for you to generate BPM Lines while maintaining all BPM Lines to be **>0.001 and <1000000.0**
  
### Sample Code (Input)
  
    Input Note (*): 00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
    Input Average BPM [Double] (0.000000 ~ *): 120
    Input Threshold [Double] (0.000000 ~ 100.000000): 50
    Input Initial BPM [Double] [0.001000 ~ 239.999000]: 180

### Sample Code (Output)

    [Generating Code]
    1000.000,333.333,4,2,0,15,1,0
    1250.000,1000.000,4,2,0,15,1,0
    1500.000,333.333,4,2,0,15,1,0
    1750.000,1000.000,4,2,0,15,1,0
    2000.000,333.333,4,2,0,15,1,0
    2250.000,1000.000,4,2,0,15,1,0
    2500.000,333.333,4,2,0,15,1,0
    2750.000,1000.000,4,2,0,15,1,0
    3000.000,500.000,4,2,0,15,1,0
