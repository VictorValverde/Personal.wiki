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