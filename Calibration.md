_Calibrates functions so that they work._

# Calibration
You wouldn't really want to touch this unless you know what it does.  
It's mainly for me to check if a function got broken or something really quickly.

## Calibration Log (22/3/2017)
	[CALIBRATION_0]
	[CALIBRATION _CONVERTER.BPM_CtoV]
	[60]
	60

	[CALIBRATION _CONVERTER.BPM_VtoC]
	[60]
	60

	[CALIBRATION _CONVERTER.SV_CtoV]
	[-10]
	-10

	[CALIBRATION _CONVERTER.SV_VtoC]
	[-10]
	-10

	[CALIBRATION _COMPILER.Compiler_NN]
	[192,192,1000,1,0,0:0:0:0:]

	192,192,1000,1,0,0:0:0:0:

	[CALIBRATION _COMPILER.Compiler_NL]
	[192,192,1000,128,0,2000:0:0:0:0:]

	192,192,1000,128,0,2000:0:0:0:0:

	[CALIBRATION _COMPILER.Compiler_T]
	[4,2,4,2,0,15,1,0]

	4.000,2.000,4,2,0,15,1,0

	[CALIBRATION_1]
	[CALIBRATION _INPUT.Input_N_S]
	Preset:
	00:02:732 (2732|3) -
	Input Note (1): 00:02:732 (2732|3) -

	[CALIBRATION _INPUT.Input_N_M]
	Preset:
	00:02:732 (2732|3,2868|2,3005|3) -
	Input Note (3): 00:02:732 (2732|3,2868|2,3005|3) -

	[CALIBRATION _INPUT.Input_T_S]
	Preset:
	175632,-67.8787878787879,3,1,0,5,0,0
	Input Timing Point (1): 175632,-67.8787878787879,3,1,0,5,0,0

	[CALIBRATION _INPUT.Input_T_M]
	Preset:
	174822,-67.2727272727273,4,1,0,5,0,0
	175632,-67.8787878787879,3,1,0,5,0,0
	176435,-68.4848484848485,3,1,0,5,0,0
	STOP

	Input Timing Point (3) <Type STOP to stop Input>:
	174822,-67.2727272727273,4,1,0,5,0,0
	175632,-67.8787878787879,3,1,0,5,0,0
	176435,-68.4848484848485,3,1,0,5,0,0
	STOP

	[CALIBRATION _FLOORING_CAL.Flooring_S]
	Preset:
	1000,1000,4,1,0,10,1,0
	STOP

	[FUNCTION INITIALIZED REQUIRES FLOORING]
	Input all BPM points below <ONLY BPM POINTS>:
	Input Timing Point (*) <Type STOP to stop Input>:
	1000,1000,4,1,0,10,1,0
	STOP
	[FLOORING] 1000.000 -> 1000.000
	1000.000

	[CALIBRATION _FLOORING_CAL.Flooring_M]
	Preset:
	1000,1000,4,1,0,10,1,0
	STOP

	[FUNCTION INITIALIZED REQUIRES FLOORING]
	Input all BPM points below <ONLY BPM POINTS>:
	Input Timing Point (*) <Type STOP to stop Input>:
	1000,1000,4,1,0,10,1,0
	STOP
	[FLOORING] 1000.000 -> 1000.000
	[FLOORING] 2000.000 -> 2000.000
	[FLOORING] 3000.000 -> 3000.000
	1000.000
	2000.000
	3000.000

	[CALIBRATION _INPUT_VALIDATOR_CAL.Input_Value_I]
	Preset:
	10

	[Integer] (5 ~ 15): 10
	10
	[CALIBRATION _INPUT_VALIDATOR_CAL.Input_Value_D]
	Preset:
	10.5

	[Double] (5.000000 ~ 15.000000):
	10.5
	10.500
	[CALIBRATIONF_I]
	[CALIBRATION _Stutter_CAL.Stutter_SV]
	Preset:
	00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
	1
	50
	1.5

	Input Note (*): 00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
	Input Average SV [Double] (0.100000 ~ 10.000000): 1
	Input Threshold [Double] (0.000000 ~ 100.000000): 50
	Input Initial SV [Double] [0.100000 ~ 1.900000]: 1.5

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

	[CALIBRATION _Stutter_CAL.Stutter_BPM]
	Preset:
	00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
	120
	50
	180

	Input Note (*): 00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
	Input Average BPM [Double] (0.000000 ~ *): 120
	Input Threshold [Double] (0.000000 ~ 100.000000): 50
	Input Initial BPM [Double] [0.001000 ~ 239.999000]: 180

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

	[CALIBRATION _COPIER_CAL._Copier()]
	Preset:
	00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
	100,-50,4,2,0,15,0,0
	200,-100,4,2,0,15,1,0
	STOP

	Input Note (*): 00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
	Input Timing Point (*) <Type STOP to stop Input>:
	100,-50,4,2,0,15,0,0
	200,-100,4,2,0,15,1,0
	STOP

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

	[CALIBRATION _FALSE_CAL.False_SV]
	Preset:
	00:01:000 (1000|3,2000|3,2500|3,3000|3) -
	00:01:000 (2000|3,2500|3) -
	1
	10
	1.5

	Input Note (*): 00:01:000 (1000|3,2000|3,2500|3,3000|3) -
	Input the reference gap with 2 notes:
	Input Note (2): 00:01:000 (2000|3,2500|3) -
	Input Average SV [Double] (0.100000 ~ 10.000000): 1
	Input Threshold [Double] (0.000000 ~ 100.000000): 10
	Input Initial SV [Double] [0.100000 ~ 9.100000]: 1.5

	[Generating Code]
	1000.000,-133.333,4,2,0,15,0,0
	1100.000,-211.765,4,2,0,15,0,0
	2000.000,-66.667,4,2,0,15,0,0
	2050.000,-105.882,4,2,0,15,0,0
	2500.000,-66.667,4,2,0,15,0,0
	2550.000,-105.882,4,2,0,15,0,0
	3000.000,-100.000,4,2,0,15,0,0

	[CALIBRATION _FALSE_CAL.False_BPM]
	Preset:
	00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
	00:01:000 (2000|3,2500|3) -
	120
	10
	180

	Input Note (*): 00:01:000 (1000|3,1500|3,2000|3,2500|3,3000|3) -
	Input the reference gap with 2 notes:
	Input Note (2): 00:01:000 (2000|3,2500|3) -
	Input Average BPM [Double] (0.000000 ~ *): 120
	Input Threshold [Double] (0.000000 ~ 100.000000): 10
	Input Initial BPM [Double] [0.001000 ~ *]: 180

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

	[CALIBRATION _MEASURELINE_CAL._MeasureLine]
	Preset:
	00:01:000 (1000|3,1500|3,2000|3,2500|3) -
	100
	1000,600,4,2,0,15,0,0

	Input Notes for Start, End, Start(2), End(2), Start(3) ... and so on
	Input Note (*): 00:01:000 (1000|3,1500|3,2000|3,2500|3) -
	Input the ms gap between each timing point [Double] (0.000000 ~ *): 100
	Input the Timing Point to be replicated:
	Input Timing Point (1): 1000,600,4,2,0,15,0,0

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

	[CALIBRATION _NORMALIZER_CAL._Normalizer]
	Preset:
	1000,600,4,2,0,5,1,0
	2000,300,4,2,0,5,1,0
	3000,200,4,2,0,5,1,0
	STOP
	100

	Input Timing Point (*) <Type STOP to stop Input>:
	1000,600,4,2,0,5,1,0
	2000,300,4,2,0,5,1,0
	3000,200,4,2,0,5,1,0
	STOP
	Input BPM to Normalize to [Double] (0.000000 ~ *): 100

	[Generating Code]
	1000.000,-100.000,4,2,0,15,0,0
	2000.000,-200.000,4,2,0,15,0,0
	3000.000,-300.000,4,2,0,15,0,0

	[CALIBRATION _SINE_CAL.Sine_SV]
	Preset:
	00:01:000 (1000|3,5000|3) -
	1000,1000,4,1,0,10,1,0
	STOP
	1
	90
	00:01:000 (1000|3,3000|3) -
	1000,1000,4,1,0,10,1,0
	STOP
	.5
	8

	Input 2 Notes to mark the Start and End respectively:
	Input Note (2): 00:01:000 (1000|3,5000|3) -

	[FUNCTION INITIALIZED REQUIRES FLOORING]
	Input all BPM points below <ONLY BPM POINTS>:
	Input Timing Point (*) <Type STOP to stop Input>:
	1000,1000,4,1,0,10,1,0
	STOP
	[FLOORING] 1000.000 -> 1000.000
	[FLOORING] 5000.000 -> 5000.000

	Input Average SV [Double] (0.100000 ~ 10.000000): 1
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

	Input Amplitude [Double] [0.000000 ~ 0.900000]: .5
	Input the number of Timing Points per Wavelength [Integer] [1 ~ *]: 8

	[Generating Code]
	1000.000,-66.667,4,2,0,15,0,0
	1250.000,-73.880,4,2,0,15,0,0
	1500.000,-100.000,4,2,0,15,0,0
	1750.000,-154.692,4,2,0,15,0,0
	2000.000,-200.000,4,2,0,15,0,0
	2250.000,-154.692,4,2,0,15,0,0
	2500.000,-100.000,4,2,0,15,0,0
	2750.000,-73.880,4,2,0,15,0,0
	3000.000,-66.667,4,2,0,15,0,0
	3250.000,-73.880,4,2,0,15,0,0
	3500.000,-100.000,4,2,0,15,0,0
	3750.000,-154.692,4,2,0,15,0,0
	4000.000,-200.000,4,2,0,15,0,0
	4250.000,-154.692,4,2,0,15,0,0
	4500.000,-100.000,4,2,0,15,0,0
	4750.000,-73.880,4,2,0,15,0,0

	[CALIBRATION _SINE_CAL.Sine_BPM]
	Preset:
	00:01:000 (1000|3,5000|3) -
	1000,1000,4,1,0,10,1,0
	STOP
	120
	90
	00:01:000 (1000|3,3000|3) -
	1000,1000,4,1,0,10,1,0
	STOP
	60
	8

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
	Input the number of Timing Points per Wavelength [Integer] [1 ~ *]: 8

	[Generating Code]
	1000.000,333.333,4,2,0,15,0,0
	1250.000,369.398,4,2,0,15,0,0
	1500.000,500.000,4,2,0,15,0,0
	1750.000,773.459,4,2,0,15,0,0
	2000.000,1000.000,4,2,0,15,0,0
	2250.000,773.459,4,2,0,15,0,0
	2500.000,500.000,4,2,0,15,0,0
	2750.000,369.398,4,2,0,15,0,0
	3000.000,333.333,4,2,0,15,0,0
	3250.000,369.398,4,2,0,15,0,0
	3500.000,500.000,4,2,0,15,0,0
	3750.000,773.459,4,2,0,15,0,0
	4000.000,1000.000,4,2,0,15,0,0
	4250.000,773.459,4,2,0,15,0,0
	4500.000,500.000,4,2,0,15,0,0
	4750.000,369.398,4,2,0,15,0,0
