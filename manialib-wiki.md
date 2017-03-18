# manialib
This is where all of the supporting functions go
If you do use these files somewhere else give me a heads up here or on osu! Evening

## Functions

- C: Code
- V: Value
- NN: Note (Short)
- NL: Note (Long)
- T: Timing Point
- S: Singular
- M: Mulitple
- V: Vector

- Code: The code you find in the .osu format
- Value: The actual value for that parameter

- Eg. SV Code = -10; SV Value = 10
- Eg. BPM Code = 600; BPM Value = 100

**_Converter.BPM_CtoV:**  

- Converts BPM Value to Code
- Input (Double) Value
- Return (Double) Code

**_Converter.BPM_VtoC:** 

- Converts BPM Code to Value
- Input (Double) Code
- Return (Double) Value
	
**_Converter.SV_CtoV:**

- Converts SV Value to Code  
- Input (Double) Value  
- Return (Double) Code  

**_Converter.SV_VtoC:**

- Converts SV Code to Value  
- Input (Double) Code  
- Return (Double) Value  

**_COMPILER.Compiler_NN:**

- Compiles parameters into single notes  
- Input (Int) Number of Keys, (Int) Key of note, (Double) Offset, (Optional String) Extension  
- Return NIL  
  
**_COMPILER.Compiler_NL:**

- Compiles parameters into long notes  
- Input (Int) Number of Keys, (Int) Key of note, (Double) Start Offset, (Double) End Offset, (Optional String) Extension  