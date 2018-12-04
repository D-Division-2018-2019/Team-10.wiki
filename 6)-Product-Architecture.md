

## **CLUSTERING OF SUB-SYSTEM**

![](https://user-images.githubusercontent.com/42507841/45582920-2ea6de00-b8d6-11e8-8c9a-a17977378b99.png)

## **SUB SYSTEMS**

1) Control unit.

2) Pick and place unit.

3) Locomotive and conveyor unit.

4) Display unit.

## **COMPONENT HIERARCHY** 

![inkedflowchart new](https://user-images.githubusercontent.com/42582162/49427594-b27fb080-f7c9-11e8-8726-2bc3b24d1417.jpg)


## **Interactions between subsystems**

### CONTROL UNIT :
| Control unit | Input             | Locomotive unit | Pick and place unit | Display unit |
|:------------:|:-----------------:|:---------------:|:-------------------:|:------------:|
|              |Material           |       0         |          0          |       0      |      
|              |Data               |       1         |          0          |       1      |      
|              |Energy             |       0         |          0          |       0      |  
|              |Spatial arrangement|       0         |          0          |       0      |


JUSTIFICATION:- 


1) Control unit sends input data in the form of Bluetooth signal for actuation in response with locomotory unit.(DATA)


2) Display unit displays the total count of boxes in response to control unit.(DATA)


### LOCOMOTIVE UNIT :
|Locomotive unit | Input             | Control  unit   | Pick and place unit | Display unit | 
|:--------------:|:-----------------:|:---------------:|:-------------------:|:------------:|
|                |Material           |        0        |          0          |       0      |            
|                |Data               |        1        |          1          |       0      |            
|                |Energy             |        0        |          1          |       0      |            
|                |Spatial arrangement|        0        |          1          |       0      |            

JUSTIFICATION:-
 

1) Locomotory unit responses the input data provided by control unit for actuation.(DATA)


2) Locomotory unit sends data in response to pick and place the object.(DATA)


3) Energy is transferred from locomotive to pick and place unit in order to achieve arm movement.(ENERGY)


4) Pick and place robot is longitudinally aligned to locomotive unit.(SPATIAL ARRANGEMENT)



### PICK AND PLACE UNIT :

| Pick and place unit | Input             | Control  unit   | Locomotive unit     | Display unit |
|:-------------------:|:-----------------:|:---------------:|:-------------------:|:------------:|
|                     |Material           |        0        |         0           |      0       |            
|                     |Data               |        0        |         1           |      0       |            
|                     |Energy             |        0        |         1           |      0       |            
|                     |Spatial arrangement|        0        |         1           |      0       |            


JUSTIFICATION:-


1) Pick and place unit receives data  to pick and place the boxes in response to locomotory unit.(DATA)

2) Energy is transferred from locomotive to pick and place unit in order to achieve arm movement.(ENERGY)

3) Pick and place robot is longitudinally aligned to locomotive unit.(SPATIAL ARRANGEMENT)
  

### DISPLAY UNIT :
| Display unit | Input             | Control  unit   |  Locomotive unit    | Pick and place unit | 
|:------------:|:-----------------:|:---------------:|:-------------------:|:-------------------:|
|              |Material           |        0        |         0           |          0          |            
|              |Data               |        1        |         0           |          0          |            
|              |Energy             |        0        |         0           |          0          |            
|              |Spatial arrangement|        0        |         0           |          0          |            


JUSTIFICATION:-

1)Display unit receives data to display total count of the boxes in response to locomotory unit.(DATA)



## **GEOMETRIC LAYOUT**

![](https://user-images.githubusercontent.com/42507841/46005202-5f56f680-c0d2-11e8-8f7f-0bee43c876ca.jpg)
