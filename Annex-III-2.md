**Used color code**    
    
  RDE1   
   
```diff
+ RDE2
```
```diff
- RDE3
```

# 2. GENERAL REQUIREMENTS

## 2.1 Not-to-exceed emission limits
```diff
+ Throughout the normal life of a vehicle type approved according to Regulation (EC) No 715/2007,   
+ its emissions determined in accordance with the requirements of this Annex and emitted at any possible RDE test  
+ performed in accordance with the requirements of this Annex, shall not be higher than the following not-to-exceed  
+ (NTE) values:

+ NTEpollutant = CFpollutant × TF(p1,…, pn) × EURO-6

+ where EURO-6 is the applicable Euro 6 emission limit laid down in Table 2 of Annex I to Regulation (EC) No 715/2007.
```

### 2.1.1 Final conformity factors
```diff
+ NOx CF introduced in RDE2
- PN CF introduced in RDE3 
```

The conformity factor CFpollutant for the respective pollutant is specified as follows:  
  
|Pollutant|Mass of oxides of nitrogen (NO<sub>x</sub>)|Number of particles (PN)|Mass of carbon monoxide (CO) [1]()|Mass of total hydrocarbons (THC)|Combined mass of total hydrocarbons and oxides of nitrogen (THC + NO<sub>x</sub>)|
|---|:---:|:---:|:---:|:---:|:---:|
|CF<sub>pollutant</sub>|1 + margin with margin = 0,5|1 + margin PN with margin PN = 0,5|—|—|—|
   
[1]() CO emissions shall be measured and recorded at RDE tests.    
_margin_ is a parameter taking into account the additional measurement uncertainties introduced by the PEMS equipment, which are subject to an annual review and shall be revised as a result of the improved quality of the PEMS procedure or technical progress.   
_margin PN_ is a parameter taking into account the additional measurement uncertainties introduced by the PEMS PN equipment, which are subject to an annual review and shall be revised as a result of the improved quality of the PEMS PN procedure or technical progress.   

### 2.1.2 Temporary conformity factors
```diff
+ NOx CF introduced in RDE2
- PN CF introduced in RDE3 
```
By way of exception to the provisions of point 2.1.1, during a period of 5 years and 4 months following the dates specified in Article 10(4) and (5) of Regulation (EC) No 715/2007 and upon request of the manufacturer, the following temporary conformity factors may apply:

Pollutant|Mass of oxides of nitrogen (NO<sub>x</sub>)|Number of particles (PN)|Mass of carbon monoxide (CO) [1]()|Mass of total hydrocarbons (THC)|Combined mass of total hydrocarbons and oxides of nitrogen (THC + NO<sub>x</sub>)|
|---|:---:|:---:|:---:|:---:|:---:|
|CF<sub>pollutant</sub>|2.1|1 + margin PN with margin PN = 0,5|—|—|—|
   
[1]() CO emissions shall be measured and recorded at RDE tests.    
The application of temporary conformity factors shall be recorded in the certificate of conformity of the vehicle.   
_margin PN_ is a parameter taking into account the additional measurement uncertainties introduced by the PEMS PN equipment, which are subject to an annual review and shall be revised as a result of the improved quality of the PEMS PN procedure or technical progress.   

### 2.1.3   Transfer functions
```diff
+ Transfer functions introduced in RDE2
```

The transfer function _TF(p<sub>1</sub>,…, p<sub>n</sub>)_ referred to in [point 2.1](#21-not-to-exceed-emission-limits) is set to 1 for the entire range of parameters _p<sub>i</sub>(i = 1,…,n)_.

If the transfer function _TF(p<sub>1</sub>,…, p<sub>n</sub>)_ is amended, this shall be done in a manner which is not detrimental to the environmental impact and the effectiveness of the RDE test procedures. In particular the following condition shall hold:

∫ _TF(p<sub>1</sub>,…, p<sub>n</sub>)_  * _Q(p<sub>1</sub>,…, p<sub>n</sub>)_  _dp_ = ∫ _Q(p<sub>1</sub>,…, p<sub>n</sub>)_  _dp_

Where:    
—  _dp_ represents the integral over the entire space of the parameters _p<sub>i</sub>(i = 1,…,n)_    
—  _Q(p<sub>1</sub>,…, p<sub>n</sub>)_, is the probability density of an event corresponding to the parameters _p<sub>i</sub>(i = 1,…,n)_ in real driving.   

## 2.2. 

The manufacturer shall confirm compliance with point 2.1 by completing the certificate set out in Appendix 9.

## 2.3. 

The RDE tests required by this Annex at type-approval and during the lifetime of a vehicle provide a presumption of conformity with the requirement set out in point 2.1. The presumed conformity may be reassessed by additional RDE tests.

## 2.4.
Member States shall ensure that vehicles can be tested with PEMS on public roads in accordance with the procedures under their own national law, while respecting local road traffic legislation and safety requirements.

## 2.5.
Manufacturers shall ensure that vehicles can be tested with PEMS by an independent party on public roads fulfilling the requirements of point 2.4, e.g. by making available suitable adapters for exhaust pipes, granting access to ECU signals and making the necessary administrative arrangements. 
```diff
- If the respective PEMS test is not required by this Regulation the manufacturer may charge a reasonable  
- fee similar to the provision in Article 7(1) of Regulation (EC) No 715/2007
```