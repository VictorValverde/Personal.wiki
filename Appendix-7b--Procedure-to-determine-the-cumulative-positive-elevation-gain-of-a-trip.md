# 1. INTRODUCTION

This Appendix describes the procedure to determine the cumulative elevation gain of an RDE trip.

# 2. SYMBOLS

|Symbol|Comment|
|---|:---:|
|d(0)|distance at the start of a trip [m]|
|d|cumulative distance travelled at the discrete way point under consideration [m]|
|d0 |cumulative distance travelled until the measurement directly before the respective way point d [m]|
|d1 |cumulative distance travelled until the measurement directly after the respective way point d [m]|
|da |reference way point at d(0) [m]|
|de |cumulative distance travelled until the last discrete way point [m]|
|di |instantaneous distance [m]|
|dtot |total test distance [m]|
|h(0)|vehicle altitude after the screening and principle verification of data quality at the start of a trip [m above sea level]|
|h(t)|vehicle altitude after the screening and principle verification of data quality at point t [m above sea level]|
|h(d)|vehicle altitude at the way point d [m above sea level]|
|h(t-1)|vehicle altitude after the screening and principle verification of data quality at point t-1 [m above sea level]|
|hcorr(0)|corrected altitude directly before the respective way point d [m above sea level]|
|hcorr(1)|corrected altitude directly after the respective way point d [m above sea level]|
|hcorr(t)|corrected instantaneous vehicle altitude at data point t [m above sea level]|
|hcorr(t-1)|corrected instantaneous vehicle altitude at data point t-1 [m above sea level]|
|hGPS,i |instantaneous vehicle altitude measured with GPS [m above sea level]|
|hGPS(t)|vehicle altitude measured with GPS at data point t [m above sea level]|
|hint(d)|interpolated altitude at the discrete way point under consideration d [m above sea level]|
|hint,sm,1(d)|smoothed interpolated altitude, after the first smoothing run at the discrete way point under consideration d [m above sea level]|
|hmap(t)|vehicle altitude based on topographic map at data point t [m above sea level]|
|Hz|hertz|
|km/h|kilometre per hour|
|m|metre|
|roadgrade,1(d)|smoothed road grade at the discrete way point under consideration d after the first smoothing run [m/m]|
|roadgrade,2(d)|smoothed road grade at the discrete way point under consideration d after the second smoothing run [m/m]|
|sin|trigonometric sine function|
|t|time passed since test start [s]|
|t0 |time passed at the measurement directly located before the respective way point d [s]|
|vi |instantaneous vehicle speed [km/h]|
|v(t)|vehicle speed of data point t [km/h].|


# 3. GENERAL REQUIREMENTS

The cumulative positive elevation gain of an RDE trip shall be determined based on three parameters: the instantaneous vehicle altitude hGPS,i [m above sea level] as measured with the GPS, the instantaneous vehicle speed vi [km/h] recorded at a frequency of 1 Hz and the corresponding time t [s] that has passed since test start.