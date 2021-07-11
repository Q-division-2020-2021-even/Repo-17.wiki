## MOTOR SIZING

|SL NO |OBJECT|MASS(in kg) |AREA(in mm^2)|VOLUME(in mm^3) |  
|------|------|------------|-------------|----------------|
|01|Crank 1|0.130 |20042.035|48298.672|
|02|Crank 2|0.058|9242.035|21298.672|
|03|Wiper|0.125|18642.035|134502.213|


**Total mass of the slider crank(m) = 0.835 kg**

**Torque= total mass * radius**
 Torque = m X r

         =0.835kg X 2.0 cm

         =1.67 kg-cm
### Therefore, 1 DC Motor of 60 rpm is required.

|SLNO|OBJECT|QUANTITY|VOLTAGE| CURRENT|
|----|------|--------|-------|--------|
|01|DC Motor|1|12V|300mA|
|02|Arduino UNO|1|5V|100mA|

Factor Of Safety(FOS)=1.2
|CURRENT * FOS|
|-------------|
|300*1.2=360mA|
|100 X 1.2=120mA|

### The total power required:-
12V-360mA

5V-120mA
 
### Battery Specifications
Battery runtime= 5 hours
|VOLTAGE|AMPERE-HOURS|
|-------|------------|
|12|1.8Ahr|
|5|0.6Ahr|


