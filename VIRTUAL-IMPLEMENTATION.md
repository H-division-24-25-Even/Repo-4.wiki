# **3D MODELS OF ALL THE PARTS**

1. **BASE OF THE SCISSOR LIFT**








2.**SCISSORS OF THE SCISSOR LIFT**






3.**SUPPORTER OF THE SCISSOR LIFT**






4.**MAIN SLAB OF THE SCISSOR LIFT** 





# FINAL ASSEMBLY 







# CIRCUIT DIAGRAM 







# FLOW CHART 


![image](https://github.com/user-attachments/assets/36756a89-af21-4cc7-95b8-51ee12fd06d9)



**6.4 MOTOR SIZING**
# Motor Sizing

 Force calculation (as per Newton's second law):


F=mg(since the lift is moving in vertical direction )


m=2kg


g=9.8m/s 



F=2×9.8= 
19.6N
​
 
Torque = F * r Where,

  F = force acting on the body
  r = distance

Radius of lead screw

r=5.5cm=0.055m


Torque=19.6×0.055= 
1.078Nm
​
 
Convert to kg-cm:


1.078Nm× 
9.8


 = 
11kg-cm (approx)


| **RPM** | **Torque (kg-cm)** | **Model name**                                       |
|--------:|--------------------:|-------------------------------------------------------|
| 60      | 11                  | 60 RPM 12 V Low Noise DC Motor with Metal Gears      |



### 6.5 Battery sizing
# Battery Sizing

| **Sl.No.** | **Component**               | **Quantity** | **Operating voltage** | **Operating current of each component** | **Total current** |
|------------|-----------------------------|--------------|------------------------|------------------------------------------|-------------------|
| 2.         | Arduino Mega 2560           | 1            | 5 V                    | 100 mA                                   | 100 mA            |
| 3.         | HC – 04 Bluetooth module    | 1            | 3.3 V                  | 50 mA                                    | 90 mA             |
| 4.         | LED                          | 3            | 3.5 V                  | 50 mA                                    | 90 mA             |
| 5.         | DC Motor                    | 1            | 12 V                   | 300 mA                                   | 300 mA            |

**Total current consumption** = (100 + 90 + 90 + 300) mA  
**= 580 mA**

Factor of safety = 1.2

Total current consumption( with factor of safety) = 580 * 1.2


                                              = 696 mA

                                              = 0.696 A

Therefore we require an adapter of 5v , 0.6 A specification



6.6 **BILL OF MATERIALS**
# Bill of Materials

| Sl.No. | Part name       | Name of the consumable       | Specification             | Qty | Fabrication process if needed     |
|--------|------------------|-------------------------------|----------------------------|-----|------------------------------------|
| 1      | Frame            | Aluminium extrusion            | 20x20 mm, 1 meter          | 4   | Cutting, Drilling                 |
| 2      | Base Plate       | Acrylic Sheet                  | 300x300 mm, 5 mm thick     | 1   | Laser cutting                     |
| 3      | Fasteners        | M4 bolts and nuts              | Stainless Steel            | 50  | -                                  |
| 4      | Bearings         | Ball Bearing                   | 608ZZ                      | 4   | -                                  |
| 5      | Lead Screw       | Steel                          | 8 mm, 300 mm               | 1   | Threaded, Cutting                  |
| 6      | Coupler          | Shaft Coupler                  | 5 mm to 8 mm               | 1   | -                                  |
| 7      | Stepper Motor    | 28BYJ-48                       | 5V                         | 1   | -                                  |
| 8      | DC Motor         | Geared Motor                   | 12V, 60 RPM                | 1   | -                                  |
| 9      | Battery          | Li-ion                         | 12V, 2200 mAh              | 1   | -                                  |
| 10     | Arduino Board    | Arduino Mega 2560              | Original                   | 1   | -                                  |
| 11     | Bluetooth Module | HC-05                          | 3.3V – 5V                  | 1   | -                                  |
| 12     | Wires            | Hook-up wire                   | 22 AWG                     | 5m  | -                                  |
| 13     | Breadboard       | Solderless                     | Standard Size              | 1   | -                                  |
| 14     | Sensors          | Ultrasonic Sensor (HC-SR04)    | 5V                         | 3   | -                                  |
| 15     | Switch           | Push Button                    | Momentary type             | 2   | -                                  |
| 16     | LED              | Red LED                        | 3.5V, 20 mA                | 3   | -                                  |
| 17     | Resistors        | Fixed                          | 220Ω                       | 3   | -                                  |
| 18     | Capacitors       | Electrolytic                   | 100 µF                     | 2   | -                                  |
| 19     | Display          | OLED Display                   | 0.96", I2C                 | 1   | -                                  |
| 20     | Mounts           | Motor Mount                    | For 28BYJ-48               | 1   | 3D printing                        |
| 21     | PCB              | General Purpose                | 5x7 cm                     | 1   | Soldering                         |
| 22     | Heat Shrink Tube | Insulation                     | 2 mm                       | 1m  | Heat Gun                          |
| 23     | Glue             | Epoxy                          | 5 min curing               | 1   | -                                  |
| 24     | Spacer           | Nylon Spacer                   | M3, 10 mm                  | 6   | -                                  |
| 25     | Power Jack       | DC Barrel Jack                 | 5.5 mm x 2.1 mm            | 1   | Soldering                         |
| 26     | Charger          | Li-ion Charger                 | 12.6V, 2A                  | 1   | -                                  |
| 27     | Heat Sink        | Aluminum                       | Small size for IC          | 2   | Paste Application                 |
| 28     | Velcro Tape      | Nylon Hook & Loop              | 1 inch wide                | 1m  | Cutting                           |
| 29     | Enclosure        | ABS Plastic                    | Custom Box                 | 1   | Drilling, Mounting                |
| 30     | USB Cable        | Arduino USB Cable              | Type A to B                | 1   | -                                  |


​
 



 


