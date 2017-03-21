# 1. Introduction
This wiki describes the protocols that have been used to test emissions from LDV in the context of the Administrative Agreements (A.A.) of JRC with DG GROW and DG ENV in 2017.

Despite the fact that the 2 A.A have a different scope, the testing procedures are complimentary and they are planned to be done as a combined big experimental campaign.

The aim of the A.A with DG GROW is to:
- identify, understand, and quantify defeat devices
- Collect data of RDE compliant tests

The aim of the A.A. with DF ENV is to:
- Collect information regarding practicallities of RDE (that may be corrected in RDE4)
- Collect data of non compliant RDE tests (have a look at the edges of RDE boundaries)

The testing includes chassis dyno tests (VELA2) and on-road testing. The following sections aim at describing in detail the standard procedures from the vehicle rental, the actual testing in the lab and on-road, the data management, to the final report drafting.

# 2. Selection of vehicles to be tested
# 3. Design the test matrix
# 4. Car rental procurement

# 5. Pre-testing in the lab
## Warnings-check
## Gather information of the vehicle
-	Scan the libretto
## Road loads calculation
RLs calculation (WLTP / NEDC)
# 6. LAB procedures
## DYNO settings
## BAG data
## currents
-	HIAOKI operation for battery and alternator currents
## OBD
-	OBD registration with SST
## FDIR
-	IR for ammonia, CH4, etc. operation

# 7. RDE

# 8. Data management
How to collect the data?

- Dyno data: K:\Progr Prove Vela 2017\VELA_2_2017\V2_17_05_Market surveilance\VW036\DYNO
Including coast-down and quick coast down?
- Bags & modal data: K:\Progr Prove Vela 2017\VELA_2_2017\V2_17_05_Market surveilance\VW036\EMISSION
- Bags data + PN: K:\PERSONNEL\Clairotte\Per Makis\V2_17_05_Market surveillance - files to add\VW036\EMISSION
- Pictures: K:\Progr Prove Vela 2017\VELA_2_2017\V2_17_05_Market surveilance\VW036\FOTO
          K:\PERSONNEL\Clairotte\Per Makis\V2_17_05_Market surveillance - files to add\VW036\FOTO
- Raw PN data: K:\Progr Prove Vela 2017\VELA_2_2017\V2_17_05_Market surveilance\VW036\PN
- Processed PN data: K:\PERSONNEL\Clairotte\Per Makis\V2_17_05_Market surveillance - files to add\VW036\PN
- OBD data: K:\PERSONNEL\Clairotte\Per Makis\V2_17_05_Market surveillance - files to add\VW036\ECU
- warning Scan data: K:\PERSONNEL\Clairotte\Per Makis\V2_17_05_Market surveillance - files to add\VW036
- FDIR data:
- HIOKI : K:\PERSONNEL\Clairotte\Per Makis\V2_17_05_Market surveillance - files to add\VW036

## proposal of yaml file to document the metadata of the tests
---
- VehicleCode: AUDI
  LAB:
  	- test1:
  		VELA: VELA2
  		date: 07/03/2017
  		hour start:
  		hour end:
  		cycle: NEDC
  		cycle condition: standard
  		oil temperature: cold
  		cell temperature:
  		RLs: NEDC RLs
  		comments: missing currents/inverted currents
  		DYNOstorage: path
  		Currentstorage: path
  		OBDstorage: path
  		FDIRstorage:  "E:\\path\\of\\file"
  	- test1:
  		VELA: VELA2
  		date: 07/03/2017
  		hour start:
  		hour end:
  		cycle: NEDC
  		cycle condition: standard
  		oil temperature: cold
  		cell temperature: 08
  		RLs: NEDC RLs
  		comments: missing currents/inverted currents
  		DYNOstorage: path
  		Currentstorage: path
  		OBDstorage: path
  		FDIRstorage: path
  RDE:
  Vehicle_specifications:
- VehicleCode: AUDI
  LAB:
  	- test1:
...
