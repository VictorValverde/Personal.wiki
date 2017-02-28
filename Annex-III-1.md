**Used color code**    
    
  RDE1   
   
```diff
+ RDE2
```
```diff
- RDE3
```

# 1. INTRODUCTION, DEFINITIONS AND ABBREVIATIONS
## 1.1. Introduction

This Annex describes the procedure to verify the Real Driving Emissions (RDE) performance of light passenger and commercial vehicles.

## 1.2. Definitions

### 1.2.1. Accuracy
Accuracy means the deviation between a measured or calculated value and a traceable reference value.

### 1.2.2. Analyser
Analyser means any measurement device that is not part of the vehicle but installed to determine the concentration or the amount of gaseous or particle pollutants.

### 1.2.3. Axis intercept
Axis intercept of a linear regression (_a0_) means:   
![](https://github.com/VictorValverde/Personal/blob/Images/123-axis-intercept.jpg)   
where:   
_a1_ is the slope of the regression line   
_x̅_ is the mean value of the reference parameter   
_ȳ_ is the mean value of the parameter to be verified.   

### 1.2.4. Calibration
Calibration means the process of setting the response of an analyser, flow-measuring instrument, sensor, or signal so that its output agrees with one or multiple reference signals.

### 1.2.5. Coefficient of determination
Coefficient of determination ( _r<sup>2</sup>_ ) means:   
![](https://github.com/VictorValverde/Personal/blob/Images/125_r2.jpg)
where:   
_a0_ is the axis intercept of the linear regression line    
_a1_ is the slope of the linear regression line   
_x<sub>i</sub>_ is the measured reference value     
_y<sub>i</sub>_ is the measured value of the parameter to be verified   
_ȳ_ is the mean value of the parameter to be verified.   
_n_ is the number of values   

### 1.2.6. Cross-correlation coefficient
Cross-correlation coefficient ( _r_ ) means:    
![](https://github.com/VictorValverde/Personal/blob/Images/126_r.jpg)   
where:    
_x<sub>i</sub>_ is the measured reference value   
_y<sub>i</sub>_ is the measured value of the parameter to be verified   
_x̅_ is the mean reference value   
_ȳ_ is the mean value of the parameter to be verified.   
_n_ is the number of values    

### 1.2.7. Delay time
Delay time means the time from the gas flow switching ( _t<sub>0</sub>_ ) until the response reaches 10 per cent ( t<sub>10</sub>_ ) of the final reading.

### 1.2.8. Engine control unit signals
Engine control unit (ECU) signals or data means any vehicle information and signal recorded from the vehicle network using the protocols specified in point 3.4.5.of Appendix 1.

### 1.2.9. Engine control unit
Engine control unit means the electronic unit that controls various actuators to ensure the optimal performance of the powertrain.

### 1.2.10. Emissions
Emissions also referred to as components, pollutant components or pollutant emissions means the regulated gaseous or particle constituents of the exhaust.

### 1.2.11. Exhaust
Exhaust, also referred to as exhaust gas, means the total of all gaseous and particulate components emitted at the exhaust outlet or tailpipe as the result of fuel combustion within the vehicle's internal combustion engine.

### 1.2.12. Exhaust emissions
```diff
- Exhaust emissions means the tailpipe emissions of gaseous, solid 
- and liquid compounds.
```
### 1.2.13. Full scale
Full scale means the full range of an analyser, flow-measuring instrument or sensor as specified by the equipment manufacturer. If a sub-range of the analyser, flow-measuring instrument or sensor is used for measurements, full scale shall be understood as the maximum reading.

### 1.2.14. Hydrocarbon response factor
Hydrocarbon response factor of a particular hydrocarbon species means the ratio between the reading of a flame ionisation detector and the concentration of the hydrocarbon species under consideration in the reference gas cylinder, expressed as ppmC<sub>1</sub>.

### 1.2.15. Major maintenance
Major maintenance means the adjustment, repair or replacement of an analyser, flow-measuring instrument or sensor that could affect the accuracy of measurements.

### 1.2.16. Noise
Noise means two times the root mean square of ten standard deviations, each calculated from the zero responses measured at a constant recording frequency of at least 1,0 Hz during a period of 30 seconds.

### 1.2.17. Non-methane hydrocarbons
Non-methane hydrocarbons (NMHC) means the total hydrocarbons (THC) excluding methane (CH<sub>4</sub>).

### 1.2.18. Particle number emissions
```diff
- Particle number emissions (PN) means the total number of solid particles emitted from the vehicle exhaust   
- quantified according to the dilution, sampling and measurement methods as specified in Annex XXI.
```
### 1.2.19. Precision
Precision means 2,5 times the standard deviation of 10 repetitive responses to a given traceable standard value.

### 1.2.20. Reading
Reading means the numerical value displayed by an analyser, flow-measuring instrument, sensor or any other measurement devise applied in the context of vehicle emission measurements.

### 1.2.21. Response time
Response time ( _t<sub>90</sub>_ ) means the sum of the delay time and the rise time.

### 1.2.22. Rise time
Rise time means the time between the 10 per cent and 90 per cent response ( _t<sub>90</sub>_ –  _t<sub>10</sub>_ ) of the final reading.

### 1.2.23. Root mean square    
Root mean square ( _x<sub>rms</sub>_ ) means the square root of the arithmetic mean of the squares of values and defined as:    
![](https://github.com/VictorValverde/Personal/blob/Images/123-axis-intercept.jpg)   
where:   
_x_ is the measured or calculated value   
_n_ is the number of values   

### 1.2.24. Sensor
Sensor means any measurement device that is not part of the vehicle itself but installed to determine parameters other than the concentration of gaseous and particle pollutants and the exhaust mass flow.

### 1.2.25. Span
```diff
- Span means to adjust an instrument so that it gives a proper response to a calibration   
- standard that represents between 75 per cent and 100 per cent of the maximum value in the  
- instrument range or expected range of use
```

### 1.2.26. Span response
Span response means the mean response to a span signal over a time interval of at least 30 seconds.

### 1.2.27. Span response drift
Span response drift means the difference between the mean response to a span signal and the actual span signal that is measured at a defined time period after an analyser, flow-measuring instrument or sensor was accurately spanned.

### 1.2.28. Slope    
Slope of a linear regression ( _a<sub>1</sub>_ ) means:       
![](https://github.com/VictorValverde/Personal/blob/Images/1228_slope.jpg)   
where:    
is the mean value of the reference parameter   
is the mean value of the parameter to be verified   
_x<sub>i<sub>_ is the actual value of the reference parameter    
_y<sub>i<sub>_ is the actual value of the parameter to be verified
_n_ is the number of values

### 1.2.29. Standard error of estimate
Standard error of estimate (SEE) means:    
![](https://github.com/VictorValverde/Personal/blob/Images/1229_SEE.jpg)   
where:     
_ý_ is the estimated value of the parameter to be verified      
_y<sub>i<sub>_ is the actual value of the parameter to be verified    
_x<sub>max<sub>_ is the maximum actual value of the reference parameter   
_n_ is the number of values   

### 1.2.30. Total hydrocarbons
Total hydrocarbons (THC) means the sum of all volatile compounds measurable by a flame ionisation detector (FID).

### 1.2.31. Traceable
Traceable means the ability to relate a measurement or reading through an unbroken chain of comparisons to a known and commonly agreed standard.

### 1.2.32. Transformation time
Transformation time means the time difference between a change of concentration or flow ( _t<sub>0</sub>_ ) at the reference point and a system response of 50 per cent of the final reading ( _t<sub>50</sub>_ ).

### 1.2.33. Type of analyser
Type of analyser, also referred to as analyser type means a group of analysers produced by the same manufacturer that apply an identical principle to determine the concentration of one specific gaseous component or the number of particles.

### 1.2.34. Type of exhaust mass flow meter
Type of exhaust mass flow meter means a group of exhaust mass flow meters produced by the same manufacturer that share a similar tube inner diameter and function on an identical principle to determine the mass flow rate of the exhaust gas.

### 1.2.35. Validation
Validation means the process of evaluating the correct installation and functionality of a Portable Emissions Measurement System and the correctness of exhaust mass flow rate measurements as obtained from one or multiple non-traceable exhaust mass flow meters or as calculated from sensors or ECU signals.

### 1.2.36. Verification
Verification means the process of evaluating whether the measured or calculated output of an analyser, flow-measuring instrument, sensor or signal agrees with a reference signal within one or more predetermined thresholds for acceptance.

### 1.2.37. Zero
Zero means the calibration of an analyser, flow-measuring instrument or sensor so that it gives an accurate response to a zero signal.

### 1.2.38. Zero response
Zero response means the mean response to a zero signal over a time interval of at least 30 seconds.

### 1.2.39. Zero response drift
Zero response drift means the difference between the mean response to a zero signal and the actual zero signal that is measured over a defined time period after an analyser, flow-measuring instrument or sensor has been accurately zero calibrated.

### 1.2.40. Off-vehicle charging hybrid electric vehicle
Off-vehicle charging hybrid electric vehicle (OVC-HEV) means a hybrid electric vehicle that can be charged from an external source.

### 1.2.41. Not off-vehicle charging hybrid electric vehicle
Not off-vehicle charging hybrid electric vehicle (NOVC-HEV) means a vehicle with at least two different energy converters and two different energy storage systems that are used for the purpose of vehicle propulsion and that cannot be charged from an external source.
 
## 1.3. Abbreviations
   
Abbreviations refer generically to both the singular and the plural forms of abbreviated terms.   
   
### CH4 - Methane
### CLD - Chemiluminescence Detector
### CO - Carbon Monoxide
### CO<sub>2</sub> - Carbon Dioxide
### CVS - Constant Volume Sampler
### DCT - Dual Clutch Transmission
### ECU - Engine Control Unit
### EFM - Exhaust mass Flow Meter
### FID - Flame Ionisation Detector
### FS - full scale
### GPS - Global Positioning System
### H<sub>2</sub>O - Water
### HC - Hydrocarbons
### HCLD - Heated Chemiluminescence Detector
### HEV - Hybrid Electric Vehicle
### ICE - Internal Combustion Engine
### ID - identification number or code
### LPG - Liquid Petroleum Gas
### MAW - Moving Average Window
### max - maximum value
### N<sub>2</sub> - Nitrogen
### NDIR - Non-Dispersive Infrared
### NDUV - Non-Dispersive Ultraviolet
### NEDC - New European Driving Cycle
### NG - Natural Gas
### NMC - Non-Methane Cutter
### NMC-FID - Non-Methane Cutter in combination with a Flame-Ionisation Detector
### NMHC - Non-Methane Hydrocarbons
### NO - Nitrogen Monoxide
### No - number
### NO<sub>2</sub> - Nitrogen Dioxide
### NO<sub>x</sub> - Nitrogen Oxides
### NTE - Not-to-exceed
### O<sub>2</sub> - Oxygen
### OBD - On-Board Diagnostics
### PEMS - Portable Emissions Measurement System
### PHEV - Plug-in Hybrid Electric Vehicle
### PN - particle number
### RDE - Real Driving Emissions
### SCR - Selective Catalytic Reduction
### SEE - Standard Error of Estimate
### THC - Total Hydrocarbons
### UN/ECE - United Nations Economic Commission for Europe
### VIN - Vehicle Identification Number
### WLTC - Worldwide harmonised light vehicles test cycle
### WWH-OBD - Worldwide Harmonised On-Board Diagnostics