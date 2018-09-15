##  PROBLEM DEFINITION


Design a locomotive pick and place robot for a cargo warehouse which should be wireless, rugged in nature, aesthetically pleasing and user friendly. The robot shouldn’t exceed the cost of rs 4000 and must weigh at most 2kg. It must be capable of lifting boxes of different shapes (spherical and cuboidal) and sizes weighing in the range of 10g to 20g. The height, length and width of robot shouldn’t exceed 15cm/10cm/10cm respectively. The robot should pick up the boxes from the conveyor belt, sense their shapes and put them in their respective bins all by its own under the programmed instructions of the user.Finally it should display output of the count of sorted shapes in their respective bins.



##  **FUNCTIONS TO BE PERFORMED:-**
  
1) Movement of the robot from conveyor to respective bins.

2) Pick and place object.

3) Display the output of sorting shapes.

4) Switch on/off mechanism.



##  USE CASE DIAGRAM:-


![](https://user-images.githubusercontent.com/42509446/45267629-aff11180-b48d-11e8-84e7-1e942dfd5fd9.png)

## **INTERACTIONS:-**
## **TABLE 1**
### **USE CASE 1 :- ACTIVATION**

|STEPS|	USER INTERACTIONS	|  ROBOT ACTIONS       |
|:---:|:-----------------------:|:--------------------:|
|1    |	SWITCH ON	        |                      |
|2    |                         |RECEIVES THE COMMAND  |
|3    |	                        |SWITCHES THE ROBOT ON |

## **TABLE 2**
### **USE CASE 2 :- MOVEMENT FROM CONVEYOR TO BINS**

|STEPS|	USER INSTRUCTIONS|	ROBOT ACTIONS      |
|:---:|:----------------:|:-----------------------:|
|4    |		         |    SENSES THE ACTUATION |
|5    |		         |    MOVES TO THE CONVEYOR|
|6    |		         |    STOPS AT THE CONVEYOR|

## **TABLE 3**
### **USE CASE 3 :- PICK AND PLACE MECHANISM**

|STEPS|	USER INSTRUCTIONS |	ROBOT ACTIONS                |
|:---:|:-----------------:|:--------------------------------:|
|7    |		          |PICKS THE OBJECT                  |
|8    |		          |SENSES ITS SHAPE                  |
|9    |		          |MOVES TOWARDS THE RESPECTIVE BINS |
|10   |		          |PLACES THE OBJECT INTO THE BINS   |
|11   |		          |MOVES BACK TO THE CONVEYOR        |

## **TABLE 4**
### **USE CASE 4 :- DISPLAYING OUTPUT**
  
|STEPS|	USER INTERACTIONS |	ROBOT ACTIONS                                         |
|:---:|:-----------------:|:---------------------------------------------------------:|
|12   |		          |  DISPLAYS THE COUNT OF BOXES AFTER SORTING BASED ON SHAPES|
|13   |	SWITCH OFF	  |                                                           |
|14   |		          |RECEIVES THE COMMAND                                       |
|15   |		          |STOPS THE PROCESS                                          |




## **BLACK BOX REPRESENTATION:-**

![](https://user-images.githubusercontent.com/42509446/45267424-a6fe4100-b489-11e8-884b-3113a1d7be1d.png)


## **GLASS BOX REPRESENTATION**:-

![](https://user-images.githubusercontent.com/42509446/45267607-5ee11d80-b48d-11e8-86ba-effbc1b24d24.png)


##  **MORPHOLOGICAL CHART**

|Function	  |Mean 1   |	  Mean2        |	Mean 3       |	Mean4          |
|:---------------:|:-------:|:----------------:|:-------------------:|:---------------:|
|communication	  |Bluetooth|	WiFi	       |      Wired          |switch           |         
|sensing	  |IR	    |  Ultasonics      |    Light switch     |	               |      
|Base movement	  |Wheels   |rack and pinion mechanism |   Tracked wheels    |                 | 
|Pick and place	  |Gripper  |Magnetic picking  |     Top hook        |   Forklift      |


#  CONCEPT DESIGN 1

### Design consists of the following features:-
1) Wheels with belt for movement.

2) End effector with grippers can be used to hold the objects.

3) Actuation process can be achieved by using wifi controlled mobile.

4) I R sensors can be used for shape sensing.

![](https://user-images.githubusercontent.com/42507841/45581998-fc8d8000-b8c5-11e8-84a8-a32c1874873a.jpg)

# CONCEPT DESIGN 2:-      

### Design consists of following features:-

1) Movement is done by the rack and pinion mechanism.

2) End effector with grippers can be used to hold the objects.

3) IR sensors can be used for shape sensing.
4) Actuation process can be achieved by using a bluetooth control mobile.

![](![](https://user-images.githubusercontent.com/42582162/45581642-ab7a8d80-b8bf-11e8-9ee2-209afb272ad2.jpg))
# CONCEPT DESIGN 3:-

### Design consists of the following features:-
1) Wheels are used for movement.

2) Forklift is used to pick and place the objects.

3) Light switch can be used for object shape sensing.

4) Actuation process can be achieved by using  WIFI module. 


![](![](https://user-images.githubusercontent.com/42582162/45581683-4bd0b200-b8c0-11e8-9031-2d8d532bbe51.jpg))
#  CONCEPT DESIGN 4 :-

### Design consists of the following features:-	
1) Wheels are used for movement.

2) Top Hook is used to pick the objects.

3) Light switch can be used for object shape sensing.
 
4) Robot can be controlled by using  wired device(joystick).

![](![](https://user-images.githubusercontent.com/42582162/45581708-b84bb100-b8c0-11e8-8e43-2d56d453c1d5.jpg)      )