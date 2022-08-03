##  Motor sizing:

*Material: Acrylic

*Coefficient of resistivity:1.15

*Mass of top layer:1kg

*Coefficient of friction(acrylic):0.5



1)Mass of load: (l*b*h)* cofficent of resistivity 

              =(5.6*0.1*4)*1.15

               =2.576kg
        

2)Total load=mass of top layer +mass of load

            = 1+2.576 

            = 3.6kg

3)Force=LSM*cofficient of friction

            =3.6*0.5

            =1.8kg

4)Torque=1.8*3.5*1.5

        =9.45kg/cm

The torque obtained is 9.45,Hence we require servo motor(TOWER PRO MG996R). 




## Power calculations:

Voltage=1

Aurdino uno=1

Servo motor=1

Bluetooth sensor(ESP32WROOM32)=1


1)Power=200ma*1+100ma*1+8ma*1

     =200+100+8

     =308ma

2)P=308*Factor of safety

     =308*1.5

     =462ma 
so hence we require 5v 700ma adapter operating voltage(5)we need.

