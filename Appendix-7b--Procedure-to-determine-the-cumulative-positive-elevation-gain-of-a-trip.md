# 1. INTRODUCTION

This Appendix describes the procedure to determine the cumulative elevation gain of an RDE trip.

# 2. SYMBOLS

|Symbol|Comment|
|---|:---|
|_d(0)_|distance at the start of a trip [m]|
|_d_|cumulative distance travelled at the discrete way point under consideration [m]|
|_d<sub>0</sub>_|cumulative distance travelled until the measurement directly before the respective way point d [m]|
|_d<sub>1</sub>_|cumulative distance travelled until the measurement directly after the respective way point d [m]|
|_d<sub>a</sub>_|reference way point at d(0) [m]|
|_d<sub>e</sub>_|cumulative distance travelled until the last discrete way point [m]|
|_d<sub>i</sub>_|instantaneous distance [m]|
|_d<sub>tot</sub>_|total test distance [m]|
|_h(0)_|vehicle altitude after the screening and principle verification of data quality at the start of a trip [m above sea level]|
|_h(t)_|vehicle altitude after the screening and principle verification of data quality at point t [m above sea level]|
|_h(d)_|vehicle altitude at the way point d [m above sea level]|
|_h(t-1)_|vehicle altitude after the screening and principle verification of data quality at point t-1 [m above sea level]|
|_h<sub>corr</sub>(0)_|corrected altitude directly before the respective way point d [m above sea level]|
|_h<sub>corr</sub>(1)_|corrected altitude directly after the respective way point d [m above sea level]|
|_h<sub>corr</sub>(t)_|corrected instantaneous vehicle altitude at data point t [m above sea level]|
|_h<sub>corr</sub>(t-1)_|corrected instantaneous vehicle altitude at data point t-1 [m above sea level]|
|_h<sub>GPS,i</sub>_|instantaneous vehicle altitude measured with GPS [m above sea level]|
|_h<sub>GPS</sub>(t)_|vehicle altitude measured with GPS at data point t [m above sea level]|
|_h<sub>int</sub>(d)_|interpolated altitude at the discrete way point under consideration d [m above sea level]|
|_h<sub>int,sm,1</sub>(d)_|smoothed interpolated altitude, after the first smoothing run at the discrete way point under consideration d [m above sea level]|
|_h<sub>map</sub>(t)_|vehicle altitude based on topographic map at data point t [m above sea level]|
|_Hz_|hertz|
|_km/h_|kilometre per hour|
|_m_|metre|
|_road<sub>grade,1</sub>(d)_|smoothed road grade at the discrete way point under consideration d after the first smoothing run [m/m]|
|_road<sub>grade,2</sub>(d)_|smoothed road grade at the discrete way point under consideration d after the second smoothing run [m/m]|
|_sin_|trigonometric sine function|
|_t_|time passed since test start [s]|
|_t<sub>0</sub>_|time passed at the measurement directly located before the respective way point d [s]|
|_v<sub>i</sub>_|instantaneous vehicle speed [km/h]|
|_v(t)_|vehicle speed of data point t [km/h].|


# 3. GENERAL REQUIREMENTS

The cumulative positive elevation gain of an RDE trip shall be determined based on three parameters: the instantaneous vehicle altitude _h<sub>GPS,i</sub>_ [m above sea level] as measured with the GPS, the instantaneous vehicle speed _v<sub>i</sub>_ [km/h] recorded at a frequency of 1 Hz and the corresponding time _t_ [s] that has passed since test start.

# 4. CALCULATION OF CUMULATIVE POSITIVE ELEVATION GAIN

## 4.1. General

The cumulative positive elevation gain of an RDE trip shall be calculated as a three-step procedure, consisting of:   
1. the screening and principle verification of data quality;
1. the correction of instantaneous vehicle altitude data; and 
1. the calculation of the cumulative positive elevation gain.

## 4.2. Screening and principle verification of data quality

The instantaneous vehicle speed data shall be checked for completeness. Correcting for missing data is permitted if gaps remain within the requirements specified in Point 7 of Appendix 4; else, the test results shall be voided.  

|Point 7 of Appendix 4|
|---|
|The vehicle speed as determined by the GPS shall be checked for consistency by calculating and comparing the total trip distance with reference measurements obtained from either a sensor, the validated ECU or, alternatively, from a digital road network or topographic map. It is mandatory to correct GPS data for obvious errors, e.g. by applying a dead reckoning sensor, prior to the consistency check. The original and uncorrected data file shall be retained and any corrected data shall be marked. The corrected data shall not exceed an uninterrupted time period of 120 s or a total of 300 s. The total trip distance as calculated from the corrected GPS data shall deviate by no more than 4 % from the reference. If the GPS data do not meet these requirements and no other reliable speed source is available, the test results shall be voided.|

The instantaneous altitude data shall be checked for completeness. Data gaps shall be completed by data interpolation. The correctness of interpolated data shall be verified by a topographic map. It is recommended to correct interpolated data if the following condition applies:
   
|h<sub>GPS</sub>(t) – h<sub>map</sub>(t)| > 40 m     
    
The altitude correction shall be applied so that:

h(t) = hmap(t)

where:

|Symbol|Comment|
|---|:---|
|_h(t)_|vehicle altitude after the screening and principle verification of data quality at point t [m above sea level]|
|_h<sub>map</sub>(t)_|vehicle altitude based on topographic map at data point t [m above sea level]|
|_h<sub>GPS</sub>(t)_|vehicle altitude measured with GPS at data point t [m above sea level]|

## 4.3. Correction of instantaneous vehicle altitude data

The altitude _h(0)_ at the start of a trip at _d(0)_ shall be obtained by GPS and verified for correctness with information from a topographic map. The deviation shall not be larger than 40 m. Any instantaneous altitude data _h(t)_ shall be corrected if the following condition applies:

|_h(t)_ – _h(t – 1)_| > (_v(t)_/3,6 * sin45°)

The altitude correction shall be applied so that:

_h<sub>corr</sub>(t)_ = _h<sub>corr</sub>(t-1)_
   
where:   

|Symbol|Comment|
|---|:---|   
|_h(t)_|vehicle altitude after the screening and principle verification of data quality at point t [m above sea level]|
|_h(t-1)_|vehicle altitude after the screening and principle verification of data quality at point t-1 [m above sea level]|
|_v(t)_|vehicle speed of data point t [km/h].|
|_h<sub>corr</sub>(t)_|corrected instantaneous vehicle altitude at data point t [m above sea level]|
|_h<sub>corr</sub>(t-1)_|corrected instantaneous vehicle altitude at data point t-1 [m above sea level]|
   
Upon the completion of the correction procedure, a valid set of altitude data is established. This data set shall be used for the final calculation of the cumulative positive elevation gain as described in point 4.4.

## 4.4. Final calculation of the cumulative positive elevation gain
### 4.4.1. Establishment of a uniform spatial resolution

The total distance _d<sub>tot<sub>_ [m] covered by a trip shall be determined as sum of the instantaneous distances _d<sub>i<sub>_. The instantaneous distance _d<sub>i<sub>_ shall be determined as:
   
![](https://github.com/VictorValverde/Personal/blob/Images/inst_distance.jpg)   
   
Where:
   
|Symbol|Comment|
|---|:---|
|_d<sub>i</sub>_|instantaneous distance [m]|
|_v<sub>i</sub>_|instantaneous vehicle speed [km/h]|
   
The cumulative elevation gain shall be calculated from data of a constant spatial resolution of 1 m starting with the first measurement at the start of a trip _d(0)_. The discrete data points at a resolution of 1 m are referred to as way points, characterised by a specific distance value d (e.g., 0, 1, 2, 3 m…) and their corresponding altitude _h(d)_ [m above sea level].
    
The altitude of each discrete way point d shall be calculated through interpolation of the instantaneous altitude _hcorr(t)_ as:
   
![](https://github.com/VictorValverde/Personal/blob/Images/altitude_discrete_waypoints.jpg)   
   
Where:
   
|Symbol|Comment|
|---|:---|
|_h<sub>int</sub>(d)_|interpolated altitude at the discrete way point under consideration d [m above sea level]|
|_h<sub>corr</sub>(0)_|corrected altitude directly before the respective way point d [m above sea level]|
|_h<sub>corr</sub>(1)_|corrected altitude directly after the respective way point d [m above sea level]|
|_d_|cumulative distance travelled until the discrete way point under consideration d [m]|
|_d<sub>0</sub>_|cumulative distance travelled until the measurement located directly before the respective way point d [m]|
|_d<sub>1</sub>_|cumulative distance travelled until the measurement located directly after the respective way point d [m].|

### 4.4.2. Additional data smoothing
The altitude data obtained for each discrete way point shall be smoothed by applying a two-step procedure; _da_ and _de_ denote the first and last data point respectively (Figure 1). The first smoothing run shall be applied as follows:    
    
|Formula|Range|
|---|:---|
|![](https://github.com/VictorValverde/Personal/blob/Images/rg00.jpg)| for d ≤ 200 m |
|![](https://github.com/VictorValverde/Personal/blob/Images/rg01.jpg)| for 200 m < d < (de – 200 m) |
|![](https://github.com/VictorValverde/Personal/blob/Images/rg02.jpg)| for d ≥ (de – 200 m) |
| h<sub>int,sm,1</sub>(d) = h<sub>int,sm,1</sub>(d - 1m) + road<sub>grade,1</sub>(d)| for d = da + 1 to de|
| h<sub>int,sm,1</sub>(da) = hint (da ) + road<sub>grade,1</sub>(da)|for da|

Where: 
   
|Symbol|Comment|
|---|:---|
|_road<sub>grade,1</sub>(d)_|smoothed road grade at the discrete way point under consideration d after the first smoothing run [m/m]|
|_h<sub>int</sub>(d)_|interpolated altitude at the discrete way point under consideration d [m above sea level]|
|_h<sub>int,sm,1</sub>(d)_|smoothed interpolated altitude, after the first smoothing run at the discrete way point under consideration d [m above sea level]|
|_d_|cumulative distance travelled at the discrete way point under consideration [m]|
|_d<sub>a</sub>_|reference way point at distance of zero meters [m]|
|_d<sub>e</sub>_|cumulative distance travelled until the last discrete way point [m]|

