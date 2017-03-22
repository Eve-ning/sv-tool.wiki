_Generates SVs to even out scroll speed changes due to BPM changes._

# Normalizer

## Input Timing Point (*)
The **BPM Lines** to Normalize, do not input **SV**.

## Input BPM to Normalize to
Self-Explanatory, the ideal BPM to Normalize to would be indicated in brackets in the **Song Select Screen**  
![120-400(240)](https://puu.sh/uUyHn/a4f74b7938.png)  
In this case, you would want to Normalize to **240**
  
### Sample Code (Input)

    Input Timing Point (*) <Type STOP to stop Input>:
    1000,600,4,2,0,5,1,0
    2000,300,4,2,0,5,1,0
    3000,200,4,2,0,5,1,0
    STOP
    Input BPM to Normalize to [Double] (0.000000 ~ *): 100

### Sample Code (Output)

    [Generating Code]
    1000.000,-100.000,4,2,0,15,0,0
    2000.000,-200.000,4,2,0,15,0,0
    3000.000,-300.000,4,2,0,15,0,0
