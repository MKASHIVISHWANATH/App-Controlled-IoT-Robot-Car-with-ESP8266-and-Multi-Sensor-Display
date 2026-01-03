🚗 IoT Wi-Fi Robot Car with ESP8266 & Multi-Sensor Telemetry
A wireless, smartphone-controlled robot car powered by the NodeMCU ESP8266. This project goes beyond simple movement by integrating a Multi-Sensor Display, allowing the user to view real-time temperature, humidity, and obstacle distance data on their phone while driving.

📋 Table of Contents
Features
Hardware Required
Software & Libraries
Circuit & Pin Configuration
Blynk App Setup
Installation & Usage
Future Scope

✨ Features
Wireless Control: Drive the robot using a virtual joystick via Wi-Fi.
Real-Time Telemetry: Live streaming of environmental data to the app.
Obstacle Distance: Ultrasonic sensor feedback to prevent collisions.
Climate Monitoring: Onboard DHT11 sensor for Temperature & Humidity.
IoT Integration: Uses the Blynk Cloud for global connectivity (optional) or local Wi-Fi control.

🛠 Hardware Required
Component	                     Description
NodeMCU (ESP8266)	             The main microcontroller (Wi-Fi enabled).
L298N Motor Driver	           H-Bridge driver for DC motors.
DC Gear Motors (2x/4x)	       For vehicle movement.
Robot Chassis	                 Acrylic base, wheels, and caster wheel.
DHT11 Sensor	                 Temperature and Humidity sensor.
HC-SR04	                       Ultrasonic distance sensor.
Power Supply	                 2x 18650 Li-ion batteries (7.4V) or similar.
Jumper Wires	                 M-M, M-F, F-F cables.

💻 Software & Libraries
1. Motor Driver (L298N)
   NodeMCU Pin	         L298N Pin	        Function
D0 (GPIO 16)	            ENA	              Speed Control (Left)
D1 (GPIO 5)	              IN1	              Motor Left (+)
D2 (GPIO 4)	              IN2	              Motor Left (-)
D3 (GPIO 0)	              IN3	              Motor Right (+)
D4 (GPIO 2)	              IN4	              Motor Right (-)
D5 (GPIO 14)	            ENB	              Speed Control (Right)

2. Sensors
NodeMCU Pin	    Sensor Pin	  Description
D6 (GPIO 12)	  Trig	        HC-SR04 Trigger
D7 (GPIO 13)	  Echo	        HC-SR04 Echo
D8 (GPIO 15)	  Data	        DHT11 Signal

📱 Blynk App Setup
Download the Blynk IoT app (iOS/Android).
Create a New Project -> Choose Device: NodeMCU -> Connection: Wi-Fi.

🔮 Future Scope
Camera Integration: Adding an ESP32-CAM for live video feed.
Autonomous Mode: Updating code to allow the car to drive itself using the ultrasonic sensor.
Voice Control: Integrating Google Assistant or Alexa via IFTTT.

📄 License
This project is open-source. Feel free to modify and distribute.


