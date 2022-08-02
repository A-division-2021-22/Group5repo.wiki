# MOTOR SIZING CALCULATION:

1)Mass of top layer=1kg
2)Mass of load=2.576kg
3)Total load=mass of top layer +mass of load
            = 1+2.576 
            = 3.6kg

4)Force=LSM*cofficient of friction
            =3.6*0.5
            =1.8

5)Torque=1.8*3.5*1.5
        =9.45kg/cm

The torque obtained is 9.45,Hence we require servo motor(TOWER PRO MG996R). 




# Power calculations:
Voltage=5v
Arudino UNO=1
servo motor=1
bluetooth sensor(ESP32WROOM32)=1

Power=200ma*1+100ma*1+8ma*1
     =200+100+8
     =308ma

P=308*Factor of safety
     =308*1.5
     =462ma 

The power