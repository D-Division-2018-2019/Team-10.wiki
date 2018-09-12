##  👍 PROBLEM DEFINITION


Design a locomotive pick and place robot for a cargo warehouse which should be wireless, rugged in nature, aesthetically pleasing and user friendly. The robot shouldn’t exceed the cost of rs 4000 and must weigh at most 2kg. It must be capable of lifting boxes of different shapes (spherical and cuboidal) and sizes weighing in the range of 10g to 20g. The arm should pick up the boxes from the conveyor belt, sense their shapes and put them in their respective bins all by its own under the programmed instructions of the user.Finally it should display output of the count of sorted shapes in their respective bins.



## 👍  **FUNCTIONS TO BE PERFORMED:-**
  
1) Movement of the bot from conveyor to respective bins.

2) Pick and place object.

3) Display the output of sorting shapes.

4) Switch on/off mechanism.



##  👍 USE CASE DIAGRAM:-


![](https://user-images.githubusercontent.com/42509446/45267629-aff11180-b48d-11e8-84e7-1e942dfd5fd9.png)

## 👍 **INTERACTIONS:-**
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




## 👍 **BLACK BOX REPRESENTATION:-**

![](https://user-images.githubusercontent.com/42509446/45267424-a6fe4100-b489-11e8-884b-3113a1d7be1d.png)


## 👍 **GLASS BOX REPRESENTATION**:-

![](https://user-images.githubusercontent.com/42509446/45267607-5ee11d80-b48d-11e8-86ba-effbc1b24d24.png)


## 👍  **MORPHOLOGICAL CHART**

|Function	  |Mean 1   |	  Mean2        |	Mean 3       |	Mean4          |
|:---------------:|:-------:|:----------------:|:-------------------:|:---------------:|
|communication	  |Bluetooth|	WiFi	       |      Wired          |	keypad         |         
|sensing	  |IR	    |  Ultasonics      |    Light switch     |	               |      
|Base movement	  |Wheels   |Walking mechanism |   Wheels track      |	               | 
|Pick and place	  |Gripper  |Magnetic picking  |     Top hook        | Detachable claw |


#  👍 CONCEPT DESIGN 1

### Design consists of the following features:-
1) Wheels with belt for movement.

2) Magnet can be used at the end effector to hold metallic objects.  

3) Arm positions can be controlled by bluetooth module.

4) I R sensors can be used for shape sensing.


![](https://user-images.githubusercontent.com/42507841/45241674-ef432500-b30a-11e8-8d9e-2420ee6949ec.jpg)


# 👍  CONCEPT DESIGN 2:-

### Design consists of the following features:-	

1) 4 wheel mechanism is used for movement.

2) End effector with grippers can be used to hold the objects.

3) Arm positions can be controlled by WIFI module.

4) Ultrasonic sensing can be used as a mean for object shape sensing.


![](https://user-images.githubusercontent.com/42509446/45242195-bf951c80-b30c-11e8-803b-733321c12046.jpg)

# 👍 CONCEPT DESIGN 3:-

### Design consists of the following features:-
1) A web crawler kind of mechanism is used here for movement.

2) Normal grippers can be used to hold the objects.

3) Movement of the bot can be operated by using joystick commands.

4) I R sensors can be used for shape sensing.


![](https://user-images.githubusercontent.com/42509446/45242460-b9537000-b30d-11e8-8cc6-a2e39d009b1e.jpg)

# 👍  CONCEPT DESIGN 4 :-

### Design consists of the following features:-	

1) 2 cylindrical roller mechanism is used for locomotion.

2) End effector with adetachable claw can be used to hold the objects.

3) The movement command andcontrol can be done by a wired reote control.

4) Ultrasonic sensing can be used as a mean for object shape sensing.	

![](https://user-images.githubusercontent.com/42507841/45347480-d5833580-b5c9-11e8-8027-4ef353e829b6.jpg)	
 
     
 # CONCEPT DESIGN 5 :-      

### Design consists of following features:-

1)

![](https://user-images.githubusercontent.com/42509446/45416725-2bc1a880-b69e-11e8-8f6a-604972cfad81.jpg)




