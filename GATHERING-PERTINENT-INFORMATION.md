# Gathering Pertinent Information

## 👍 INTRODUCTION 
Now a day’s robots are very useful in various industrial and domestic operations using different mechanisms such as hydraulic, kinematic chain etc. I have made a functional robot that can be used in pick and place operation such as loading and unloading machines, placing components on circuit boards, moving parts off conveyor belts etc. using stud mechanism which is very simple, cheap and easy to manufacture. Use of this mechanism can replace other costly and complex mechanisms.

## 👍 Existing solutions to the problem: 
It's night-time and you're on your desk, burning the midnight oil to finish off with your project which is due the next day. There are tons of things left to do and it seems to be taking forever to finish! Only if you had more than two more hands! . What if you were told that it is now possible for you to have more than two hands? What if you were told that there exists 'something' that could grab stuff for you and hand it over to you while you carry on with your work?
Behold the Pick-and-Place Robotic Arm! The existing solutions to the problem are BLUETOOTH CONTROLLED PICK & PLACE ROBOT, Pick and Place Robotic Arm Implementation Using Arduino, Design and Implementation of Pick and Place Robotic Arm, Pick and place robot with stud mechanism, Design and Implementation of Pick and Place Robotic Wireless Control of Pick and Place Robotic Arm Using an Android Application. The automatically sensed pick and place robot with colour sensors are RGB LED are the best pick and place robot in the existing world.[[1]](http://en.wikipedia.org/wiki/Android_(operating_system) )[[2]](https://play.google.com/store/apps/details?id=com.gundel.bluecontrol&hl=en)

## 👁 DIY Projects
Yes we have gone through DIY projects by instructables.com, forum.arduino.cc
 Pick N Place robot is a basic level robot for beginners and leaders to learn all about the laws & concepts of Physics, Electronics & Mechanics hence it helps one to inherit this knowledge as one is implementing it. It helps you to get a feel of what robotics is all about.

Features:

Arduino programming
Bluetooth Application based Android smartphone control
Wheel with track belt drive
Pick and place operation by gripper
Easy circuit implementation


Robotic arm kit(which includes 4 geared motors, 4 wheels with track belts and arm gripper)
Arduino Uno R3 board (or any other arduino board)
HC05 or HC06 Bluetooth module
2 X L293D motor driver IC
12V Battery
and

Android Smartphone or Tablet
Android App and Arduino code (download it from Github)





About Robot body: The Robotic arm kit is made of two section. The bottom driving unit takes the robot to left, right, forward and backward motion. The top gripper unit is to pick and place any object. The driving unit has two motors and also the gripper unit has two motors. The Robot is strong enough to handle a task like bomb diffusing, transporting, rescue operation etc.

How It Works: The robot is connected to the smartphone via bluetooth and takes command from that. Each time when we touch the button on the screen of the phone, robot activates in action.

The arduino board receives the command from the bluetooth module and provides the digital signal to the motor driver IC L293D. Motor driver IC takes signal from the arduino pins and drive the motors by using 12V battery power. Two motors are for grippers and the other two motors are for tracking wheel drivers.
 Mechatronic design can be defined as the integrated design of mechanical systems and their embedded control system. Two main challenges in designing mechatronic systems are treated in this manuscript: challenges in modeling mechatronic systems and challenges in optimizing mechatronic systems. Modeling methodologies, model-reduction strategies, control system evaluation have been discussed in order to overcome some of the challenges regarding modeling issues. Regarding the optimization issues, two methodologies have been proposed: the nested and the direct strategies. In this manuscript, the design of a mixed kinematic pick-and-place robot demonstrates the main challenges regarding mechatronic design. It can be concluded that, for this case study, tighter performance requirements and robustness have been achieved using more advanced control strategies, such as the ones derived using model-based control design. These control strategies can only be considered when using the nested design strategy. In both strategies, design tradeoffs can be evaluated qualitatively and quantitatively aiding the designer during mechatronic design of robotic systems. 
https://youtu.be/ZZheS9Cbj4I

(PDF) Mechatronic design concept and its application to pick-and-place robotic systems. Available from: https://www.researchgate.net/publication/257810833_Mechatronic_design_concept_and_its_application_to_pick-and-place_robotic_systems [accessed Aug 28 2018].

This is the most advance version of “Pick and Place Robot” perhaps and most popular and widely used in recent industries. A person from a remote place can comfortably control the motion of robotic arm without any wire connection.

Again there are two systems one at the transmitter side in which a software program written in VC++ generates control signals. These signals are encoded and transmitted by RF transmitter chip. At another end RF receiver chip will demodulate these signals and decoder will decode it. Finally 89C51 will take desired controlling action on robotic arm.   

This one is similar kind of project as pick n place robot but there are two major changes

1)     The mechanical structure is wirelessly controlled from a remote computer

2)     The mechanical structure a robotic arm is actually working instrument in industries not just simple project

Here a man from a remote place of around 50-100 mts range sitting on his chair with his computer can easily control the mechanism by the keyboard or mouse. An ASK transmitter attached with computer transmits the controlling codes. These codes are received by ASK receiver, decoded and given to 89C51 which then controls the motion of robotic arm. So as per user command through computer the motion of robotic arm is controlled from a remote place without any wire connection.

### YouTube videos:
1.https://www.youtube.com/watch?v=lu735ECpGXc](https://www.youtube.com/watch?v=lu735ECpGXc.


2.[Automated pick and place](https://www.youtube.com/watch?v=ykByBydPCe4)



3.Exclusive Digi-key Tools
Embedded computers Hardware Integrated Circuits Connectors Transducers Circuit Protection
https://youtu.be/B0oQB6HWP18


4.https://youtu.be/1C_9PN-yDVg





















 

## 🧠Information collected by various sources 


Sl.no|Components of parts used|Mechanism/working principle used|Links|
-----|-----------------------|--------------------------------|-----|
(1)|Evive|Programming by arduino|https://www.instructables.com/id/Pick-and-Place-Robotic-Arm/|
(2)|Robotic arm kit|Induction motor|https://www.instructables.com/id/Pick-and-Place-Robotic-Arm/ |
(3)|Sub parts:|
  |a.|2 Metal Servo and accessories|-|-|
  |b.|2 Micro Servo and accessories|-|-|
  |c.|1 Acrylic Part: Top Inner Bearing Disc|-|-|
  |d.|1 Acrylic Part: Outer Bearing Disc|-|-|
  |e.|1 Acrylic Part: Bottom Inner Bearing Disc|-|-|
  |f.|2 Acrylic Part: Middle Inner Bearing Disc|-|-|
  |g.|3 Acrylic Part: Middle Outer Bearing Disc|-|-|
  |h.|1 Acrylic Part: Racquet Shaped Link -1|-|-| 
  |i.|1 Acrylic Part: Racquet Shaped Link -2|-|-|
  |j.|1 Acrylic Part: Support Link|-|-|
  |K.|1 Acrylic Part: Servo Holder |-|-|
  |l.|1 Acrylic Part: Gripper Plate|-|-|
  |m.|1 Acrylic Part: Gripper Part1|-|-|
  |n.|1 Acrylic Part: Gripper Part2|-|-|
  |o.|1 Acrylic Part: Gripper Part |-|-|
  |p.|1 Acrylic Part: Gripper Claw 1|-|-|
  |q.|1 Acrylic Part: Gripper Claw 2|-|-|
  |r.|2 Acrylic Part: Gripper Link|-|-|
  |s.|1 Bearing, 3 M2 bolts of 12 mm|-|-|
  |t.|35 M3 bolts of 8 mm|-|-|
  |u.|8 M3 bolts of 20 mm|-|-|
  |v.|10 M4 bolts of 16 mm|-|-|
  |w.|2 M2 Nuts|-|-|
  |x.|5 M3 Nuts|-|-|
  |y.|6 M4 Nuts|-|-|
(4)|Pick and place robot basement| Using nut and bolt mechanism |https://en.wikipedia.org/wiki/Robot|
(5)|Colour sensors| Sparkfun and Adafruit|https://www.instructables.com/id/Everything-you-need-to-know-about-colour-sensors/|

## Material description with images and their mechanism 

### Robotic arm kit:

1. ### Robotic Arms With 2 DOF
A robotic arm with two degrees of freedom allows simple tasks like grasping objects or sorting and move objects. Used by beginners or hobbyists in different projects, these simple kits can become a good start to begin building skills in electronics and programming.
More or less programmable, the kits could be used for simple tasks like grasp small objects and lift, or even more, a robotic platform like Mr. Tidy with two degrees of freedom of the arm is able to sort and move objects.
Stacker Robot Kit

2. ### Stacker Robot Kit
The Stacker kit is a simple robotic arm with two degrees of freedom attached to a wheeled platform. The structure of the arm allowed two more additional degrees of freedom by integrating a differential drive for the rolling base.
This robot kit was designed for educational and hobby purposes. So the package includes electronics and remote control. The wheels are driven by two rotation servos, while one servo is used to lift the arm and another servo for open and close the gripper.
Features:
1.dimensions:24,7-cm H x 19,6-cm W x 26-cm D;

2.customizable framework;

3.large electronics compartment;

4.omni-directional movement;

5.stainless steel castor;

6.3-inch drive wheels;

7.gripper spread: 10,7-centimeters;

3. ### Khepera III

This small robotic arm kit is engineered with two degrees of freedom and a wide range of applications. It could be used for a maximum payload of 50 grams while the entire weight of the kit is around 500 grams. Attached to a mobile robot platform, the arm can grasp and transport small objects.

Even is not included in the Khepera III package, the gripper can be interfaced using the KoreBot II embedded PC extension. The robot kit can be programmed a list of API’s and is good to know that is compatible with VREP simulation environment.
Features:
1.2 degrees of freedom;

2.Can lift a maximum weight of 50 grams;

3.Has a total weight of 0.5 kilograms;

4.Compatible with VREP simulation environment;

5.Robotic Arms with 4 DOF

5.With four degrees of freedom, these robotic arms are part of the kits designed to lift up or down objects, rotate and place the object in different areas.

6.In the following, I explore several robotic arm kits with four degrees of freedom special designed for educational or hobbyist robotic projects.

4. ### MeArm DIY Robot Arm Kit



MeArm is a robotic arm developed for Arduino users. The Arduino board is not included and the kit comes disassembled. The OS Motion Control software allows users to record and run arm movements, just like an industrial robot.

5. ### Dobot Magician Standard Version

Dobot Magician is a programmable robotic arm that supports programming languages like C ++, C #, Python and Java. The arm has four degrees of freedom and can communicate via WiFi, Bluetooth, or USB. The chassis is made of an aluminum alloy and the robot can lift up to 500 grams.
The kit comes with a vacuum pump and a gripper writing and drawing kit.
Features:
1.13 extension ports

2.Weight: 4Kg

3.Controller: Dobot Integrated Controller

4.Power: 12V / 7A DC

For more information reg


6. ### AL5D

AL5D is the most advanced robotic arm from a series of many more robotic arms from Lynxmotion. With four degrees of freedom, the Lynxmotion kit is based on Hitec servos while the arm is designed to reach high distances for its size with a horizontal length of 25 centimeters and a maximum payload of 370 grams. The values are available for AL5D, which is the most advanced robotic arm from its series.

The AL5D has four degrees of freedom, which could be increased with another one degree of freedom by adding a rotating wrist joint. Built from aluminum, the arm has a high resistance to a significant load applied to its size.
Based on ATMEGA168-20PU microcontroller capable of controlling at the same time up to 32 servo motors, the robotic arm could be enhanced with many more controls based on Lynx software and RS232 interface.
Another software called RIOS is used to write programming code and to upload the program into the microcontroller.
Features:
1.ATMEGA168-20PU microcontroller;

2.payload of 370 grams;

3.Horizontal reached distance of 25 centimeters;

4.Arm construction is based on aluminium;

5.RIOS software is used to write and upload scripts into microcontrollers;
Mini Robot Arm


7. ### Mini Robot Arm

Designed and built by Arexx, the Mini robotic arm kit is perfect for hobbyists who tries to enter into the world of mechanics, electronics, and programming.

The kit is based on ATMEGA64 microcontroller and support C programming lines written in Open Source Tools. Using USB interface, the C program can be uploaded in the microcontroller with the Uploader software.
With a flexible structure, the Mini Robot Arm could be enhanced with sensors for environmental reactions.
Features:
1.ATMEGA64 microcontroller;

2.I/O inputs and outputs;

3.I2C bus;

4.4 mini-servos;

5.2 maxi-servos;

6.Metal chassis and plastic based arm;

7.rm length 260 mm;

8.Height 320 mm;

9.Base diameter 150 mm;

10.power supply 6 to 12V;

12.USB interface;


This is the information taken from the link [[14]](https://www.intorobotics.com/robotic-arm-kits-for-your-next-project/) 




Images


1)![https://cdn.instructables.com/FCY/PUQF/JKWUSUON/FCYPUQFJKWUSUON.LARGE.jpg](https://cdn.instructables.com/FCY/PUQF/JKWUSUON/FCYPUQFJKWUSUON.LARGE.jpg)

2)![https://cdn.instructables.com/FA3/94JZ/JKWUT0XM/FA394JZJKWUT0XM.LARGE.jpg](https://cdn.instructables.com/FA3/94JZ/JKWUT0XM/FA394JZJKWUT0XM.LARGE.jpg)

3)![https://cdn.instructables.com/FAJ/3BYR/JKWUSZMQ/FAJ3BYRJKWUSZMQ.LARGE.jpg](https://cdn.instructables.com/FAJ/3BYR/JKWUSZMQ/FAJ3BYRJKWUSZMQ.LARGE.jpg)


4)![https://cdn.instructables.com/F1Y/3ELW/JKWUT0XZ/F1Y3ELWJKWUT0XZ.LARGE.jpg](https://cdn.instructables.com/F1Y/3ELW/JKWUT0XZ/F1Y3ELWJKWUT0XZ.LARGE.jpg)

The pick and place robot functions finally after manufacturing and running on arudino
Figure 1,2,3,4 are the pick and place robotic arm designs in the link [[3]](https://cdn.instructables.com/FCY/PUQF/JKWUSUON/FCYPUQFJKWUSUON.LARGE.jpg)
### Colour sensors:

For more information about sensors refer the link https://www.instructables.com/id/Everything-you-need-to-know-about-colour-sensors/
     And
https://www.vexrobotics.com/228-3012.html

Images

1.
![https://cdn.instructables.com/F55/55UE/I11YTTEV/F5555UEI11YTTEV.LARGE.jpg](https://cdn.instructables.com/F55/55UE/I11YTTEV/F5555UEI11YTTEV.LARGE.jpg)

2.
![https://cdn.instructables.com/FGF/0SHM/I11YTSET/FGF0SHMI11YTSET.LARGE.jpg](https://cdn.instructables.com/FGF/0SHM/I11YTSET/FGF0SHMI11YTSET.LARGE.jpg)

3.
![https://cdn.instructables.com/FIZ/MKL5/I12KGZCT/FIZMKL5I12KGZCT.LARGE.jpg](https://cdn.instructables.com/FIZ/MKL5/I12KGZCT/FIZMKL5I12KGZCT.LARGE.jpg)

4.


These are the colour sensors we are going to use in Robotic arm. Refer link [[4]](https://cdn.instructables.com/F55/55UE/I11YTTEV/F5555UEI11YTTEV.LARGE.jpg)
### Robotic base:

The information regarding this is given in the link https://en.wikipedia.org/wiki/Robot

4.

![13](http://fab.cba.mit.edu/classes/863.12/people/dsawada/images/final-base-1.jpg)

This image is taken from link
[[13]](http://fab.cba.mit.edu/classes/863.12/people/dsawada/images/final-base-1.jpg)

## Applications of pick and place robot

1.Defense Applications: It can be used for surveillance and also to pick up harmful objects like bombs and diffuse them safely.

2.Industrial Applications: These robots are used in manufacturing, to pick up the required parts and place it in correct position to complete the machinery fixture. It can be also used to place objects on the conveyer belt as well as pick up defective products from the conveyer belt.

3.Medical Applications: These robots can be used in various surgical operations like in joint replacement operations, orthopedic and internal surgery operations. It performs the operations with more precision and accuracy. 

1,2,3 are the application are of the link [[5]](https://www.elprocus.com/pick-n-place-robot/) 

For more applications of pick and place robot refer the link  https://www.dbhrobot.com/Industrial-robot/?ads=m1&gclid=EAIaIQobChMI-N77htyR3QIVBhOPCh3a7AEmEAAYASAAEgJoU_D_BwE

## Direct solutions

1.Industrial robot:

This is the robot which can replace pick and place robot because in this there are many functions embedded in one such as  manufacturing ,packaging, and finishing of all the products.[[7]](http://www.ia.omron.com/products/category/robotics/industrial-robots/articulated-robots/index.html)

2.Axis handling robot:
 
This is known as accuracy robot which is known for stiffness. This machine is well known for cutting and payloading.[[8]](http://www.directindustry.com/prod/abb-robotics/product-30265-1579388.html)


3.Pharmatectual robot:

This is the robot which is used for medicine industry which functions all in one.[[9]](http://www.pharmtech.com/using-robotics-pharmaceutical-manufacturing) 

4.Defence robot:

This is the robot which can lift the missiles and shoot itself.[[10]](https://www.robotshop.com/en/defense-security-surveillance.html)

5.Delta robot:

This robot has combination of high performance robots of servo motors with the kinematics. It has vision of what to pick.The best robot of modern times.[[11]](http://www.omron-ap.co.in/data_pdf/cat/I001-E4-01_Pick%20%26%20Place%20Brochure.pdf?id=3389)    



 ##  Cost estimation 
 |Sl.no| Parts| Online price| Retail price|
 |-----|------|-------------|-------------|
 |1|Robotic arm kit with sub components| Rs.3698/-|Rs.4000/-|
 |2|Robotic base| Rs.500/-| Rs 790/-|
 |3|Colour sensors| Rs.400/-|Rs.600/-|
 |4|Evive|Rs.500/-|Rs.400/-|
 ||Total price|Rs.5098/-|Rs.5430/-| 
## References: 

### AUTHORS AND THEIR JOURNALS:

1. Guangming Song. [2011] “Automatic Docking System for Recharging Home Surveillance Robots” IEEE Transactions on Consumer Electronics, Vol. 57, No. 2.

2. JingFuJin and Shang Li Yuen. [2013] “A Practical Robotic Grasper With Robust Performance for pick and place tasks” IEEE transactions on industrial electronics, vol. 60, no. 9

3. KangGeon Kim,Ji-Yong Lee and Bum-Jae You. [2011] “Providing Services Using Network-Based Humanoids in a Home Environment” IEEE Transactions on Consumer Electronics, Vol. 57, No. 4.

4. Leon Bodenhagen and Andreas R.Fugl. [2014] “An Adaptable Robot Vision System Performing Manipulation Actions With Flexible Objects” IEEE transactions on              

5. Jacquier E, Polson NG, Rossi PE (1993) Priors and models for multivariate stochastic volatility. Unpublished manuscript, Graduate School of Business, University of Chicago. 
 
6. L. Righetti, A. Ijspeert, Design methodologies for central pattern generators: an application to crawling humanoids, in: G.S. Sukhatme, S. Schaal, W. Burgard, D. Fox (Eds.), Proceedings of Robotics: Science and Systems, MIT Press, 2006. 
 
 7.Stuart Russell and Peter Norvig. Artificial Intelligence: A Modern Approach (Second Edition). Prentice Hall, 2003. 
 
8.  Lu SQ, Ito T, Voges K (2008) An analysis of long memory in the SSE’s      component index. 9th International Business Information Management      Association Conference. Information Management in Modern Organizations: Trends and Challenges. Morocco, pp 910–960. 
 
9.  R.M. Haralick, L.G. Shapiro, Computer and Robot Vision, vol. I, Addison        Wesley,1992. 
 
10.  V.N. Vapnik, Statistical Learning Theory, Wiley-Interscience, 1998. 
 
11. R.R. Murphy, An Introduction to AI Robotics, The MIT Press, 2000, USA. 
 
12.  Y. Nagai, K. Rohlfing, Can motionese tell infants and robots what to  imitate, in: Proceedings of the 4th International Symposium on Imitation  in Animals and Artifacts, AISB, 2007, pp. 274–302. 
 
13. G. Pezzulo, G. Baldassarre, M. Butz, C. Castelfranchi, J. Hoffmann, From actions to goals and vice-versa: theoretical analysis and models of the ideomotor principle and tote, in: Anticipatory Behavior in Adaptive Learning Systems,Springer Verlag, 2007. 
 
14. F. Wörgötter, A. Agostini, N. Krüger, N. Shylo, B. Porr, Cognitive agents a procedural perspective relying on the predictability of object- actioncomplexes,OACs, Robotics and Autonomous Systems 57 (2009) 410– 419. 
 
15. L. Montesano, M. Lopes, A. Bernardino, J. Santos-Victor, Learning object affordances: from sensory-motor maps to imitation, IEEE Transactions on Robotics , 2008). 
 
16. John Iovine.,“Robots,Androids, andAnimations 12 Incredible Projects You Can Build”, Second Edition,McGraw-Hill.2002

17. Mohamed Naufal bin Omar,“Pick and place robotic arm controlled by Computer”, UniversititeknikalMalaysia, Melaka April 2007.
 
18. Yanjianghuang, ryosukechiba, tamioarai, tsuyoshiueyama and junota. ,“Integrateddesign of multi-robot system for pick-and-place tasks”, Proceeding of theIEEE International conference on robotics and biomimetic (ROBIO) Shenzhen, china, December 2013.

19. Sungwookmoon ,youngjinkim, ho junmyeong , changsookim, namjucha,and dong hwankim . ,“Implementation of smart phone environment remote controland monitoring System for android operating system-based robot platform” ,The 8thinternational conference on ubiquitous robots and ambient intelligence (URAI 2011) Tc1-1 Nov. 23-26, 2011 in songdoconventia, incheon, korea 978-1-4577-0723-0 / 11 /$26.00 2011 IEEE 

20. ATMEL ATmega48A/PA/88A/PA/168A/PA/328/P [DATASHEET] 2 Atmel-8271I-AVR- ATmega-Datasheet10/2014.

21. SGS Thomson Microelectronics L293D - L293DD [DATASHEET] PUSH-PULLFOUR CHANNEL DRIVER WITH DIODE .June 1996. 

22. Fairchild semiconductor KA78XX/KA78XXA 3-Terminal 1A Positive Voltage Regulator Data sheet.2001 Fairchild Semiconductor Corporation. 

### WEB PAGES

[1]http://en.wikipedia.org/wiki/Android_(operating_system. April 2015. 

[2]https://play.google.com/store/apps/details?id=com.gundel.bluecontrol&hl=en .April 2015. 

[3](https://cdn.instructables.com/FCY/PUQF/JKWUSUON/FCYPUQFJKWUSUON.LARGE.jpg)
   (https://cdn.instructables.com/FA3/94JZ/JKWUT0XM/FA394JZJKWUT0XM.LARGE.jpg)
   (https://cdn.instructables.com/FAJ/3BYR/JKWUSZMQ/FAJ3BYRJKWUSZMQ.LARGE.jpg)
    (https://cdn.instructables.com/F1Y/3ELW/JKWUT0XZ/F1Y3ELWJKWUT0XZ.LARGE.jpg
 
[4]  (https://cdn.instructables.com/F55/55UE/I11YTTEV/F5555UEI11YTTEV.LARGE.jpg)
      (https://cdn.instructables.com/FGF/0SHM/I11YTSET/FGF0SHMI11YTSET.LARGE.jpg)
      (https://cdn.instructables.com/FIZ/MKL5/I12KGZCT/FIZMKL5I12KGZCT.LARGE.jpg)

[5]https://www.elprocus.com/pick-n-place-robot/

[6]https://www.dbhrobot.com/Industrial-robot/?ads=m1&gclid=EAIaIQobChMI-N77htyR3QIVBhOPCh3a7AEmEAAYASAAEgJoU_D_BwE

[7]http://www.ia.omron.com/products/category/robotics/industrial-robots/articulated-robots/index.html

[8]http://www.directindustry.com/prod/abb-robotics/product-30265-1579388.html


[9]http://www.pharmtech.com/using-robotics-pharmaceutical-manufacturing

[10]https://www.robotshop.com/en/defense-security-surveillance.html

[11]http://www.omron-ap.co.in/data_pdf/cat/I001-E4-01_Pick%20%26%20Place%20Brochure.pdf?id=3389

[12] http://thestempedia.com/projects.

[13]http://fab.cba.mit.edu/classes/863.12/people/dsawada/images/final-base-1.jpg

[14]https://www.intorobotics.com/robotic-arm-kits-for-your-next-project/


















                                                                                                    












                                                                                                    
















