## Problem Definition 
### "Design a  gesture-controlled robot which ensures safe operations with user interaction,should be affordable and rugged. The dimensions of the robot should be nearly  20X20X20 cm and its weight should not exceed 4 kg. It should be able to move on terrine and smooth surface as well and should be able to cut the wire and pick and place the bomb to the desired location. The cost of the robot should not exceed INR 4000 and it should be completed within 2 months."

## List of inputs and outputs of the system

|Contents|Inputs|Outputs|
|--------------|-----------|----------------|
|Energy|Electrical energy |Mechanical energy|
|Material| Non-disposed bomb|Disposed bomb|
|Data|Gestures|Beep sound|


## Black Box
![image](https://user-images.githubusercontent.com/46952231/52625060-2c24d080-2ed6-11e9-9d34-0ff67e96a1ad.png)




## List of Functions of the system
|1.Movements|
|----------------|
|•	Accepting the gestures and moving to the desired location| 

|2.Diffusion|
|-----------|
|•	Robot receives messages via gestures|
|•	It reads and analyses those gestures |
|•	It cuts the wire |
|•	Dismantles the bomb |

|3.Holding and Placing|
|---------------------|
|•	After diffusing the bomb it holds the bomb and gets ready  to move |
|•	It reverses the direction of motion when gestures are passed |
|•	It returns to its original position |
### ## User-interaction and System behavior:
	
|Operation  |User interaction    |	System behavior|
|----------------|------------|---------------|
|1.	Switch on/off |   	Press the switch on or power it on|  •	It computes the full connection of the circuit|
|                     |                                           |  •      Energy starts flowing|
|                     |                                           |  •	Displays “power on”|
|                     |  	Power off button pressing      	 |  •      It disconnects the circuit|
|                     |                                           |  •	Energy stops flowing|
|                     |                                            |  •	Displays “power off”|
|2.	Movements |  	Instructs the device to move 	|  •	Read the instruction|
|                 |                                     |  •	Move in the specific direction|                
|3.	Detection  |     Instructing the device         | • Sense the obstacle in the gesture direction| 
|                  |                                    | •  Notify the presence| 
|4.	Operation  |      Instructing the device        | •  Choose the specific wire to be cut off| 
|                  |                                    |•	Cut the wire as gestured by the user|
|5.	Holding and Placing    |  Instructing the device  |•	Pick up the bomb|
|                              |                          |•	Place it to the desired location|

	

## Functional tree
![image](https://user-images.githubusercontent.com/46952231/52563556-c417b100-2e27-11e9-9b85-cf2310b8346c.png)

## Glass Box
![image](https://user-images.githubusercontent.com/46952231/52631344-980e3580-2ee4-11e9-8a7a-9ed75102ef36.png)

## Morphological chart

|Function|Mean-1|Mean-2|Mean-3|Mean-4|
|----------|-----------|-------------|-----------|------------|
|Gesture sensor controller|![image](https://user-images.githubusercontent.com/46952231/52806578-5b426a00-30af-11e9-9b9e-28d6fc9de3d8.png)|![image](https://user-images.githubusercontent.com/46952231/52806331-bc1d7280-30ae-11e9-8729-d0126708a288.png)|![image](https://user-images.githubusercontent.com/46952231/52806912-2f73b400-30b0-11e9-9ba2-9edd571e8630.png)||
|Movement|![image](https://user-images.githubusercontent.com/46952231/52801168-524b9b80-30a3-11e9-90ca-8da9bd2f159c.png)|![image](https://user-images.githubusercontent.com/46952231/52803566-529a6580-30a8-11e9-832a-a68b1f5d996e.png)|![image](https://user-images.githubusercontent.com/46952231/52804228-b3766d80-30a9-11e9-9afa-98841d86cade.png)|![image](https://user-images.githubusercontent.com/46952231/52804024-34813500-30a9-11e9-9250-75c7b7e09ced.png)|
|Diffusion|![image](https://user-images.githubusercontent.com/46952231/52804304-efa9ce00-30a9-11e9-9f49-111cf975aff1.png)|![image](https://user-images.githubusercontent.com/46952231/52804667-c63d7200-30aa-11e9-8675-547e28fbc70e.png)|![image](https://user-images.githubusercontent.com/46952231/52805154-fc2f2600-30ab-11e9-95af-1e85e8222c6b.png)|![image](https://user-images.githubusercontent.com/46952231/52805627-fe45b480-30ac-11e9-953b-be097f215b9c.png)|
|Holding|collector|Open container|collector|collector

## Conceptual designs
### Design 1: 

![image](https://user-images.githubusercontent.com/46956675/52700745-ad479a80-2f9e-11e9-83b1-bf2c0ce12c41.png)

### Design 2:

![image](https://user-images.githubusercontent.com/46956675/52700888-f992da80-2f9e-11e9-9485-068ba77cbb17.png)

### Design 3:

![image](https://user-images.githubusercontent.com/46956675/52702221-cb62ca00-2fa1-11e9-8838-8ababcfd7e66.png)

### Design 4:

![image](https://user-images.githubusercontent.com/46956675/52692402-ceea5700-2f89-11e9-8139-8666146b17c1.png)

### Robotic hand(Sub-component):

![image](https://user-images.githubusercontent.com/46956675/52692332-a1051280-2f89-11e9-85ff-d013612bf2db.png)

### Lifting sub-component:

![image](https://user-images.githubusercontent.com/46956675/52692463-fd683200-2f89-11e9-9033-7805bac8cf6b.png)






