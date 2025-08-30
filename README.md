# Smart Shoe for Health Fitness using IoT
##  Project Overview
This project introduces a **wearable IoT-based smart shoe** designed to promote health and fitness.  
The shoe tracks step count, reminds the user to stay hydrated, prevents over-exercise, and provides GPS tracking for safety.

## Features
- Step counting using **MEMS accelerometer + Ultrasonic sensor**  
- SMS alerts via **GSM module** to **Mobile**:  
  - "Warm up" reminder if idle for long  
  - "Rest for a while" when over-exercising  
  - "Take water" reminder every 30 seconds  
- **GPS live tracking** for safety  
- Notifications displayed on **LCD** and via buzzer.

## Technologies & Components
- **Arduino (C/C++)**  
- **Sensors**: Ultrasonic, ADXL345 MEMS accelerometer  
- **Modules**: GSM, GPS  
- **LCD Display, Buzzer**  
- Programming: Embedded C / Arduino IDE

## Working
1. When the shoe detects movement, step count is calculated.  
2. GSM module sends SMS alerts for rest, hydration, and warmup.  
3. GPS sends live location to concerned people.  
4. LCD displays real-time step count and movement status.

## How to Run
1. Open the Arduino code in the `Executed code/` file using **Arduino IDE**.  
2. Connect the sensors and modules as per pin configuration in the code.  
3. Upload the code to Arduino.  
4. Wear the shoe → system starts automatically.

## Output:
Screen shot of SMS notifications: <img width="333" height="256" alt="image" src="https://github.com/user-attachments/assets/ab3f55b4-5658-49e8-bf58-596c730230f7" />
The **location of the user** will also be sent to concerned people via SMS using the GSM module.

## Author
- Your Name (GitHub: [@keesaradeekshita](https://github.com/keesaradeekshita))
