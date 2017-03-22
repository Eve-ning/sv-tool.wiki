## osu! and Flooring
The osu! editor likes to **round down** values, or **floor** them, this is a big problem when we want to generate certain codes as they aren't accurate.  
The **round down/flooring** process is basically removing any decimal place that a value has, so **1.5 and 1.99** will be **rounded down/floored** to **1**.  

## Actual Values and Floored Values
As you may have noticed, most values you obtain from the osu! editor are always perfect whole numbers in **(ms)** but in reality they are values that have been floored, its **actual value** can be calculated through looking at the **BPM Lines** that your map has.  
The risk of doing this is that if your map is **>1250 BPM and you use 1/48 snaps** this system will fail, however it's pretty rare so I enforce flooring.  
Sometimes Flooring will fix nothing but I keep it on just in case.

## Fixing
Flooring will attempt to convert the **floored value** to its **original actual value** looking at the **BPM Lines** provided. 
