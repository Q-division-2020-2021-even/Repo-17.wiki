## MOTOR SIZING

|SL NO |OBJECT|MASS(in kg) |AREA(in mm^2)|VOLUME(in mm^3) |  
|------|------|------------|-------------|----------------|
|01|Crank 1|0.130 |20042.035|48298.672|
|02|Crank 2|0.058|9242.035|21298.672|
|03|Wiper|0.125|18642.035|134502.213|
|04|Clamp|0.008|7050.387|7695.243|
|05|Bottle|0.025|23058.107|11618.278|


**Total mass of the slider crank(m) = 0.346 kg**

**Torque= total mass * radius**
 Torque = m X r

         =0.346kg X 2.0 cm

         =0.692 kg-cm

For the above torque the rated rpm at 12V would be 150 rpm

**Each motor of 100 rpm is required**

|SLNO|OBJECT|QUANTITY|VOLTAGE| CURRENT|
|----|------|--------|-------|--------|
|01|DC Motor|2|12V|600mA|
|02|Arduino UNO|1|5V|100mA|

Factor Of Safety(FOS)=1.2
|CURRENT * FOS|
|-------------|
|600*1.2=720mA|
|100 X 1.2=120mA|

### The total power required:-
12V-720mA

5V-120mA
 
### Battery Specifications
Battery runtime= 5 hours
|VOLTAGE|AMPERE-HOURS|
|-------|------------|
|12|3.6Ahr|
|5|0.6Ahr|


