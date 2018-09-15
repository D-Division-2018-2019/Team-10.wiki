


 # Identified and prioritised objectives :

   1) Locomotive.
   2) Wireless.
   3) Rugged.
   4) Appearance.
   5) User friendly.

# Assigned weightages for stated obectives :
|OBJECTIVES     |  WEIGHTAGE | 
|:-------------:|:----------:|
|LOCOMOTIVE     |     9      |
| WIRELESS      |     7      |
|RUGGED         |     6      |
| APPEARANCE    |     5      |
|USER FRIENDLY  |     3      |


##  **PUGH CHART**

|OBJECTIVES     |     DESIGN IDEA 1 |     DESIGN IDEA 2    |      DESIGN IDEA 3 |    DESIGN IDEA 4|
|:-------------:|:-----------------:|:--------------------:|:------------------:|:---------------:|
|LOCOMOTIVE     |         +         |          ++          |       Datum        |       +         | 
| WIRELESS      |         0         |          0           |       Datum        |       -         | 
|RUGGED         |        ++         |          +           |       Datum        |       -         | 
| APPEARANCE    |         +         |          ++          |       Datum        |       +         | 
|USER FRIENDLY  |         -         |           +          |       Datum        |       -         |
| + SCORE       |        +26        |         +37          |         -          |       14        | 
|- SCORE        |        -3         |           0          |         -          |      -16        |
|TOTAL          |         23        |          37          |         -          |       -2        |


The best design concept selected is 2 


## **JUSTIFICATIONS**

### **DESIGN 1**   

|OBJECTIVES     |   SCORE GIVEN     |    JUSTIFICATION                                                                   |
|:-------------:|:-----------------:|:----------------------------------------------------------------------------------:|
|LOCOMOTIVE     |       +9          |   	Track wheels provide easier locomotion                                   |
|WIRELESS       |        0          | Both are wireless helping in providing flexibility for a broad sense locomotion    |  
|RUGGED         |      +12          | It is stable with a proper base making it rugged and reusable                      |    
| APPEARANCE    |       +5          | It appears to be attractive having high rated grippers at the end of arm           |                   
|USER FRIENDLY  |       -3          | Since its wifi controlled it cannot assure network reliability everywhere          |


### **DESIGN 2**   
 
|OBJECTIVES     |   SCORE GIVEN     |    JUSTIFICATION                                                                   |
|:-------------:|:-----------------:|:----------------------------------------------------------------------------------:|
|LOCOMOTIVE     |         +19       | Slider mechanism suits for a robotic arm for both easier and faster movement       |
|WIRELESS       |          0        | Both are wireless helping in providing flexibility for a broad sense locomotion    | 
|RUGGED         |         +3        | It is stable with a proper base making it rugged and not loose portability factor on repeated usage. |    
| APPEARANCE    |         +10       | it is aesthetically pleasing for the audience and the user to define its parts well externally      |    
|USER FRIENDLY  |          +3       | It is automated with just a switch on/off mechanism which makes it comparitively user friendly   | 


### **DESIGN 3**       

|OBJECTIVES     |   SCORE GIVEN     |    JUSTIFICATION                                                                   |
|:-------------:|:-----------------:|:----------------------------------------------------------------------------------:|
|LOCOMOTIVE     |         -         |        DATUM               |
|WIRELESS       |         -         |        DATUM               |
|RUGGED         |         -         |        DATUM               |    
| APPEARANCE    |         -         |        DATUM               |    
|USER FRIENDLY  |         -         |        DATUM               | 


### **DESIGN 4**      

|OBJECTIVES     |   SCORE GIVEN     |    JUSTIFICATION                                                                  |
|:-------------:|:-----------------:|:---------------------------------------------------------------------------------:|
|LOCOMOTIVE     |         +9        | Free wheels help in both easier and faster movement of the robot.                 |
|WIRELESS       |         -7        | Since its wired it is completly contrasting the objective                         | 
|RUGGED         |         -6        |  it is quite rugged inaf but the hook cannot be completly trusted for a long run  |    
| APPEARANCE    |         +5        | it can be quite aesthetically pleasing as compared to the design 3 pattern.       |    
|USER FRIENDLY  |          -3       | It is not so user friendly as compared to the datum                               | 

## **CLUSTERING OF SUB-SYSTEM**

![](https://user-images.githubusercontent.com/42507841/45572467-f5934d00-b886-11e8-82a3-121612395dcd.png)

## **SUB SYSTEMS**
1) CONTROL UNIT.
2) LOCOMOTIVE UNIT.
3) PICK AND PLACE UNIT.
4) SENSING UNIT.
5) ELECTRONICS.

## **COMPONENT HIERARCHY** 

![](https://user-images.githubusercontent.com/42507841/45576237-00a0aa00-b894-11e8-968c-71cd44ffd19d.png)


## **Interactions between subsystems**

### CONTROL UNIT :
| Control unit | Input             | Locomotive unit | Pick and place unit | Sensing unit | Electronics |
|:------------:|:-----------------:|:---------------:|:-------------------:|:------------:|:-----------:|
|              |Material           |       0         |          0          |       0      |      0      |
|              |Data               |       1         |          0          |       1      |      0      |
|              |Energy             |       0         |          0          |       0      |      0      |
|              |spatial arrangement|       0         |          0          |       0      |      0      |


JUSTIFICATION 


1)Control unit sends input data in the form of Bluetooth signal for actuation in response with locomotory unit.(DATA)


2)The sensing unit sends the output data of the total number of boxes to the control unit.(DATA)


### LOCOMOTIVE UNIT :
|Locomotive unit | Input             | Control  unit   | Pick and place unit | Sensing unit | Electronics |
|:--------------:|:-----------------:|:---------------:|:-------------------:|:------------:|:-----------:|
|                |Material           |        0        |          0          |       1      |     0       |
|                |Data               |        1        |          1          |       0      |     0       |
|                |Energy             |        0        |          1          |       0      |     1       |
|                |Spatial arrangement|        0        |          1          |       0      |     0       |

JUSTIFICATION
 

1)Locomotory unit senses the shape of boxes in response to sensing unit(MATERIAL)


2)Locomotory unit responses the input data provided by control unit for actuation(DATA)


3)Locomotory unit sends data in response to pick and place the object(DATA)


4)Energy is transferred from locomotive to pick and place unit in order to achieve arm movement.(ENERGY)


5)Power is transferred from electronics to locomotive unit for movement.(ELECTRONICS)

### PICK AND PLACE UNIT :

| Pick and place unit | Input             | Control  unit   | locomotive unit     | Sensing unit | Electronics |
|:-------------------:|:-----------------:|:---------------:|:-------------------:|:------------:|:-----------:|
|                     |Material           |        0        |         0           |      1       |     o       |
|                     |Data               |        0        |         1           |      1       |     0       |
|                     |Energy             |        0        |         1           |      1       |     1       |
|                     |spatial arrangement|        0        |         1           |      0       |     0       |


JUSTIFICATION
 
1)The pick and place unit senses the shape of boxes in response to sensing unit(MATERIAL)

2)Pick and place unit receives data  to pick and place the boxes in response to locomotory unit(DATA)

3)Pick and place unit receives the shape sensing data in response with the sensing unit.(DATA)

4)Energy is transferred from locomotive to pick and place unit in order to achieve arm movement.(ENERGY)

5)Sensing unit requires energy for shape sensing in response to pick and place unit.(ENERGY)

6)Pick and place robot is longitudinally aligned to locomotive unit.(SPATIAL ARRANGEMENT)
  

### SENSING UNIT :
| Sensing unit | Input             | Control  unit   | locomotive unit     | Pick and place unit | Electronics |
|:------------:|:-----------------:|:---------------:|:-------------------:|:-------------------:|:-----------:|
|              |Material           |        0        |         0           |          1          |     0       |
|              |Data               |        0        |         0           |          1          |     0       |
|              |Energy             |        0        |         0           |          0          |     1       |
|              |spatial arrangement|        0        |         0           |          0          |     0       |

## **GEOMETRIC LAYOUT**
JUSTIFICATION

1)The pick and place unit senses the shape of boxes in response to sensing unit(MATERIAL)

2))Pick and place unit receives data  to pick and place the boxes in response to locomotory unit(DATA)


