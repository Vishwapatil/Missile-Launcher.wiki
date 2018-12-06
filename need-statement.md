Task 2.1: For the chosen need statement, write the problem definition 






 
Task 2.2: Write Use case diagram to represent the above system.













USER




Task 2.3: Functional Structure (Write detailed system sub functions for each Usecase)
 Use case 1
loading	Sub functions list
Fill the materials to be loaded manually
In magazine
Deliver missile ready for firing to launcher guide arm




Use case 2
contolling	Subfunctions List
Send signals
Receive signals
Read command
Move device left, right, forward, backward
Rotate launcher




Usecase 3
Launching miisile	Subfunctions List
Generate energy
Transfer it into missile 
Launch 4 missiles consecutively
reload



 




Task 2.4: List the inputs, outputs of the system and represent black box model 
Inputs	Outputs
1.Energy 	1.Energy 
2.Data 	2.Movement
3.Material	3.Material

















Task 2.5: Write the glass box representation of the above system
                          GLASS BOX REPRESENTATION



     Data                                                                                                              movement
        
    Energy                                                                                                              Energy	
      
  Material                                                                                                              Material

             Sensing                                              Movement                                           Transformation
            
           Load magazine                         Moving front and back                           Generate energy
          
           Deliver to magazine                   turn left and right                                   provide force to 
                                                                                                                                  missiles
                                                                Rotate launch pad                           
                                                                                                                            launch missiles
                                                                                                                               


Task 2.6: Complete the morphological chart by exploring the other alternative means of achieving the subfunctions. (You are allowed to use internet to explore means)


function	Mean1	Mean2	Mean3	Mean4
1.Movement	Wheels 	Chain drive	Robotic legs 	BO motors
2.Sensing	Accelerometer	Arduino	IMU sensor	Micro controller
3.storage	Cuboidal box	Cylindrical box	Conical box	Triangular prism
4. lauch rotator	Bottom wheel rotator	Dc / servo motors	Conveyer belt	Chain drive
5.control system and communication	Bluetooth	Wifi	Radio controlling	RF module
6.developing energy and launching	Electric spark	Hydraulic	spring	Battery
