# Arduino-digital-and-analog-I-O-programming-
Aim 
To read a digital push button, control an LED, read an analog potentiometer and generate a variable LED brightness signal. 
Learning Objectives 
•	Use pinMode (), digitalRead () and digitalWrite (). 
•	Read an ADC channel using analogRead (). 
•	Use PWM through analogWrite () on a board/pin that supports it. 
Required Components / Software 
•	Arduino Uno/Nano 
•	LED + 220 ohm resistor 
•	Push button 
•	10 kOhm potentiometer 
•	Breadboard and jumpers 
•	USB cable 
Theory 
Digital I/O uses discrete HIGH/LOW states. Analog input is converted by the ADC into a digital count. PWM can approximate an analog output by changing duty cycle. Arduino provides built-in examples for Blink, button input and analog read, making this experiment suitable as the first embedded programming exercise. 
 
 
Connection / Tag Table 
Point 	Connection / Tag 	Purpose 
LED 	D8 -> 220 ohm -> LED anode; 
LED cathode -> GND 	Output 
Button 	D2 -> button -> GND 	Use INPUT_PULLUP; logic becomes active LOW 
Potentiometer 	Ends to 5 V and GND; wiper -> 
A0 	Analog input 
PWM LED 	D9 -> 220 ohm -> LED 	PWM output 
 
Procedure 
1)	Connect the LED, push button and potentiometer. 
2)	Upload the program below. 
3)	Open Serial Monitor at 115200 baud. 
4)	Press the button and obse rve the LED. 
5)	Rotate the potentiometer and observe the ADC value and PWM brightness. 
6)	Record minimum, midpoint and maximum readings. 
 
Program / Logic 








Result 
The student successfully demonstrates digital input/output, ADC reading and PWM control. 
