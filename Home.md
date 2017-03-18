# sv-tool wiki

## Description
This tool is meant to aid beginning/experienced mappers in their SV Creation  
This is a _third_ re-code of my 0.02 release due to really bad formatting and I kind of wanted to keep things neater and easier to understand for the users and programmers alike
I am still a beginner coder so there will definitely be better optimizations of my code

## Features
### Stutter

Creates Timing Points that create a shaking effect.

### Copies:

Copier copies SVs to notes specified.

### Measure Lines:

Generates Measure Lines.

### False:

Generates SVs in such a way that it creates an illusion of constant snapping.

### Sine:

Generates [Sine](https://en.wikipedia.org/wiki/Sine_wave) Timing Points.

### Normalizer:

Generates SVs to even out scroll speed changes due to BPM changes.

### Sequencer:

This program takes a sequence of user inputs and allows them to create a looping sequence of that particular SV pattern with a user-defined gap.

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