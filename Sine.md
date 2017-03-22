_Generates Sine Timing Points._

# Sine (SV)

## Input 2 Notes to mark the Start and End respectively
The first note will mark the start of the Sine generation and the second will mark the end.  

## [FLOORING] Input all BPM points below <ONLY BPM POINTS>
More Details: [Flooring](https://github.com/Eve-ning/sv-tool/wiki/Flooring).  
Your main job is to input all BPM lines that your map contains.  
Flooring, to put it simply is to fix rounding errors osu! editor creates.  

## Input Average SV
The Average SV denotes the position of the **x-axis**.  
In other words, the SVs will revolve around this SV.  

## Input Start Angle (Degrees)
You can also interpret this as the phase value of the sine function.  
I can't simplify this much, if you don't know what this does, just input 0.  

## Input 2 Notes for wavelength
Input 2 notes to indicate wavelength length.  

## Input Amplitude
This indicates how far the sine wave will deviate from the Average SV.  

## Input the number of Timing Points per Wavelength
Indicates how many SV lines will be created per cycle of the sine wave.  
The higher the value, the more accurate it will be.  
**Suggesting to not go above 50 unless you know what you are doing.**  

### Sample Code (Input)

    Input 2 Notes to mark the Start and End respectively:
    Input Note (2): 00:01:000 (1000|3,5000|3) -

    [FUNCTION INITIALIZED REQUIRES FLOORING]
    Input all BPM points below <ONLY BPM POINTS>:
    Input Timing Point (*) <Type STOP to stop Input>:
    1000,1000,4,1,0,10,1,0
    STOP
    [FLOORING] 1000 -> 1000
    [FLOORING] 5000 -> 5000

    Input Average SV [Double] (0.100000 ~ 10.000000): 1
    Input Start Angle (Degrees) [Double] (* ~ *): 0
    Input 2 Notes for wavelength:
    Input Note (2): 00:01:000 (1000|3,3000|3) -

    [FUNCTION INITIALIZED REQUIRES FLOORING]
    Input all BPM points below <ONLY BPM POINTS>:
    Input Timing Point (*) <Type STOP to stop Input>:
    1000,1000,4,1,0,10,1,0
    STOP
    [FLOORING] 1000 -> 1000
    [FLOORING] 3000 -> 3000

    Input Amplitude [Double] [0.000000 ~ 0.900000]: 0.5
    Input the number of Timing Points per Wavelength [Integer] [1 ~ *]: 3

### Sample Code (Output)

    [Generating Code]
    1000.000,-100.000,4,2,0,15,0,0
    1666.667,-69.783,4,2,0,15,0,0
    2333.333,-176.371,4,2,0,15,0,0
    3000.000,-100.000,4,2,0,15,0,0
    3666.667,-69.783,4,2,0,15,0,0
    4333.333,-176.371,4,2,0,15,0,0

# Sine (BPM)

## Input Average BPM
The Average BPM denotes the position of the **x-axis**.  
In other words, the BPM Lines will revolve around this BPM.  

### Sample Code (Input)

    Input 2 Notes to mark the Start and End respectively:
    Input Note (2): 00:01:000 (1000|3,5000|3) -

    [FUNCTION INITIALIZED REQUIRES FLOORING]
    Input all BPM points below <ONLY BPM POINTS>:
    Input Timing Point (*) <Type STOP to stop Input>:
    1000,1000,4,1,0,10,1,0
    STOP
    [FLOORING] 1000.000 -> 1000.000
    [FLOORING] 5000.000 -> 5000.000

    Input Average BPM [Double] (0.000000 ~ *): 120
    Input Start Angle (Degrees) [Double] (* ~ *): 90
    Input 2 Notes for wavelength:
    Input Note (2): 00:01:000 (1000|3,3000|3) -

    [FUNCTION INITIALIZED REQUIRES FLOORING]
    Input all BPM points below <ONLY BPM POINTS>:
    Input Timing Point (*) <Type STOP to stop Input>:
    1000,1000,4,1,0,10,1,0
    STOP
    [FLOORING] 1000.000 -> 1000.000
    [FLOORING] 3000.000 -> 3000.000

    Input Amplitude [Double] [0.000000 ~ 119.999000]: 60
    Input the number of Timing Points per Wavelength [Integer] [1 ~ *]: 3

### Sample Code (Output)

    [Generating Code]
    1000.000,333.333,4,2,0,15,0,0
    1666.667,666.667,4,2,0,15,0,0
    2333.333,666.667,4,2,0,15,0,0
    3000.000,333.333,4,2,0,15,0,0
    3666.667,666.667,4,2,0,15,0,0
    4333.333,666.667,4,2,0,15,0,0


