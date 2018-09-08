##  👍 PROBLEM DEFINITION


Design a locomotive pick and place robot for a cargo warehouse which should be wireless, rugged in nature, aesthetically pleasing and user friendly. The robot shouldn’t exceed the cost of rs 4000 and must weigh at most 2kg. It must be capable of lifting boxes of different shapes (spherical and cuboidal) and sizes weighing in the range of 10g to 20g. The arm should pick up the boxes from the conveyor belt, sense their shapes and put them in their respective bins all by its own under the programmed instructions of the user.Finally it should display output of the count of sorted shapes in their respective bins.



## 👍  **FUNCTIONS TO BE PERFORMED:-**
  
1) Movement of the bot from conveyor to respective bins.

2) Pick and place object.

3) Display the output of sorting shapes.



##  👍 USE CASE DIAGRAM:-

![](https://user-images.githubusercontent.com/42509446/45241283-6d9ec780-b309-11e8-8d20-02f4a1da92d5.png)






## 👍 **INTERACTIONS:-**

##  1) Movement of the bot from conveyor to the bins:-

| STEPS  |  USER INSTRUCTIONS                       |           ROBOT ACTIONS                                 |
|:------:|:----------------------------------------:|:-------------------------------------------------------:|
|    1   | Instruct the bot to move to the          |                                                         |
|    2   |                                          | Receive the command                                     |
|    3   | specifed direction(left,right,front,back)|                                                         |
|    4   |                                          | Accepts the command and moves to the specified direction|


## 2)Pick and place:-
|  STEPS |  User instructions                                   |  Robot actions          |
|:------:|:----------------------------------------------------:|:-----------------------:|
|   1    |  Instruct to pick                                    |                         |
|   2    |                                                      |  Recieves the command   |
|   3    |                                                      |  Picks the object       |
|   4    |                                                      | conveyor stops          |
|   5    |                                                      |  senses the shape       |
|   6    |  Instruct to move to the desired location            |                         | 
|   7    |                                                      |   recieves the command  |
|   8    |                                                      |   Places the object     |



## 👍 **BLACK BOX REPRESENTATION**:-


![](https://user-images.githubusercontent.com/42507841/45240113-1e569800-b305-11e8-8ccf-5acbfb912767.png)


## 👍 **GLASS BOX REPRESENTATION**:-

![](https://user-images.githubusercontent.com/42507841/45241609-a8552f80-b30a-11e8-9ff3-11d2d5ca4580.png)


## 👍  **MORPHOLOGICAL CHART**

|Function	  |Mean 1   |	  Mean2      |	Mean 3       |	Mean4          |
|:---------------:|:-------:|:--------------:|:-------------:|:---------------:|
|communication	  |bluetooth|	WiFi	     |wired          |	               |         
|sensing	  |IR	    |ultasonics	     |Light switch   |	               |      
|Base movement	  |wheels   |	Web crawler  |Wheel with belt|	roller         | 
|Pick and place	  |Gripper  |Magnetic picking|	Top hook     | Detachable claw |
|Control movements|mobile   |Gesture control |	joystick     |Remote controller|         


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

![](https://user-images.githubusercontent.com/42509446/45244540-e3a92b80-b315-11e8-9df6-456b26b1979f.jpg)	
 
     
        






