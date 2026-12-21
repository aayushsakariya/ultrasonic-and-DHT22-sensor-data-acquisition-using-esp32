# ultrasonic-and-DHT22-sensor-data-acquisition-using-esp32
OVERVIEW - esp32 acquires data from ultrasonic sensor and DHT22 sensor and when the readings from a sensor exceeds a preset value the LED starts blinking

This project is an ESP32-based monitoring and alert system developed and simulated using Wokwi. It uses an ultrasonic sensor to measure distance and a DHT22 sensor to monitor temperature and humidity.

The system continuously monitors sensor readings and compares them against predefined threshold values. Whenever a monitored parameter exceeds its specified limit, an LED starts blinking to indicate a warning condition.

Components Used:-

* ESP32 Development Board
* HC-SR04 Ultrasonic Sensor
* DHT22 Temperature and Humidity Sensor
* LED
* Current-limiting resistor
* Jumper wires

Features:-

* Real-time distance measurement.
* Temperature monitoring using DHT22.
* Humidity monitoring using DHT22.
* Threshold-based alert mechanism.
* LED blinking as a visual warning indicator.
* Virtual hardware simulation using Wokwi.

Working Principle:-

1. The ESP32 reads distance measurements from the ultrasonic sensor.
2. The DHT22 sensor provides temperature and humidity readings.
3. The ESP32 continuously compares the sensor readings with predefined threshold values.
4. If any monitored parameter exceeds its configured limit, the LED starts blinking.
5. When readings return within the specified limits, the alert condition is deactivated.
6. In this case the values are -- Ultrasonic sensor = 30,Temperature = 20 C and Humidity = 30
7. When distance is greater than 30 or temperature and humidity exceeds their preset values,the LED starts blinking.
   
Circuit Diagram:-

(circuit diagram png availabe in repository)

Technologies Used:-

* ESP32
* Embedded C/C++
* Arduino Framework
* Wokwi Simulator

Expected Output:-

* Live sensor readings are displayed through the Serial Monitor.
* LED remains off under normal conditions.
* LED blinks whenever a predefined threshold is exceeded.

Author
Aayush Sakariya
