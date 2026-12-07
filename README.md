# Log_For_Arduino_Tech_2

Week 1: Introduction to Arduino

13.10.2026

During the first week, we mainly focused on getting familiar with the Arduino and its basic functions. We worked with the Arduino IDE and learned how to upload our written code to the Arduino.

The first exercise was to make an LED blink. During this exercise, we were introduced to the functions pinMode(), digitalWrite() and delay().

Afterwards, we learned how to use a breadboard and how the different connections within it work. We also discussed why resistors are important when working with LEDs and what purpose they serve within an electrical circuit.

What I found particularly interesting was how a few lines of code could already create a physical reaction. Since I had mainly worked with Python before, the direct connection between software and hardware was something new to me.

Week 2: Breadboard and Basic Components

20.10.2026

During the second week, we focused more on building electrical circuits. This included understanding the difference between series and parallel circuits.

One of the exercises was to connect three different LEDs to the Arduino and create a traffic light system. The LEDs were supposed to light up both simultaneously and in a specific order.

Furthermore, we were introduced to RGB LEDs. Unlike a regular LED, an RGB LED can display different colours by combining individual colour values.

We also learned about the analogWrite() function, which allows us to control the brightness of the individual colours.

This lecture helped me understand how many different possibilities there are, even when working with only a few components, and how these components can be controlled through code.

Week 3: Analog and Digital Inputs and Outputs

27.10.2026

During the third week, we mainly focused on the difference between analog and digital signals.

While a digital signal generally distinguishes between two states, an analog input can also measure different values between these states.

We worked with the functions digitalRead(), analogRead() and analogWrite(). Additionally, we learned how PWM can be used to change the brightness of an LED.

One of the exercises was to gradually increase and decrease the brightness of an LED. This could be achieved by using a loop and adjusting the speed of the changes with the delay() function.

Other components introduced during the lecture included the potentiometer, the tilt switch and the photoresistor.

What I found particularly interesting was the possibility of collecting information from the physical environment and processing it within the code.

The Serial Monitor and Serial Plotter can also be used to display the different values, making them easier to understand and analyse.

Week 4: Buzzers, Ultrasonic Sensor and Buttons

03.11.2026

During the fourth week, we were introduced to additional components that allow us to create more possibilities for interaction with the Arduino.

These components included the buzzer, the ultrasonic sensor and different buttons.

When working with the buzzer, we learned how to generate different frequencies and produce different sounds. By using the tone() function, we can determine which frequency should be played.

The ultrasonic sensor allows us to measure the distance between the sensor and an object. One possible application would be to activate a buzzer whenever an object gets too close to the sensor.

Furthermore, we learned how to connect buttons to the Arduino and read their current state through a digital input. This also included learning about pull up and pull down resistors.

Another exercise was to combine multiple buttons with a buzzer in order to create a small musical instrument.

This lecture showed me that the Arduino can be used to create not only visual but also acoustic reactions.

Week 5: Servo Motors and Joystick

10.11.2026

During the fifth week, we started working more extensively with motors. The main focus was on servo motors and how they can be controlled using the Arduino.

Exercise 1: Controlling a Servo Motor

In the first exercise, I connected the servo motor directly to the Arduino. For this setup, I used the 5V and GND connections as well as digital pin 9.

Afterwards, I used the Servo library to define different positions and move the motor accordingly.

What I found particularly interesting was that changing the code allowed me to control not only the position of the motor but also the sequence and speed of its movements.

Exercise 2: Controlling a Servo Motor with a Potentiometer

In the second exercise, I extended my previous setup by adding a potentiometer.

This allowed me to control the servo motor manually. Whenever I turned the potentiometer, the position of the servo motor changed accordingly.

The functions analogRead() and map() were particularly important for this exercise. They allow the values received from the potentiometer to be converted into a suitable angle for the servo motor.

I found this exercise particularly interesting because I could directly see how a manual input was translated into a physical movement.

Exercise 3 and 4: Joystick

Another part of the lecture was the introduction of the joystick. The joystick allows us to read analog values from two different axes as well as the state of its integrated button.

By combining a joystick with two servo motors, it is possible to control movements in different directions.

I think this combination could be useful for a future interactive project in which the user is able to control the movement of an object.

Week 6: Stepper Motors

17.11.2026

During the sixth week, we were introduced to another type of motor called the stepper motor.

Unlike the servo motor from the previous week, the stepper motor moves in individual steps. This allows movements to be controlled precisely and makes it possible to perform complete rotations.

Exercise 1: Moving the Stepper Motor

For this setup, I connected the stepper motor to a ULN2003 driver module, which was then connected to the Arduino.

During the lecture, we used the CheapStepper library to control the motor.

By using the moveDegrees() function, we can determine how many degrees the motor should rotate.

To make the movements easier to recognise, I created a small arrow out of paper and attached it to the motor. This allowed me to observe both the changes in position and the direction in which the motor was rotating.

Exercise 2: Understanding move() and moveTo()

Afterwards, we focused on understanding the difference between the functions move() and moveTo().

While move() allows us to perform a relative movement, moveTo() allows the motor to move towards a specific position within the coordinate system maintained by the program.

Furthermore, we learned about the difference between blocking and nonblocking functions.

This becomes particularly important when working with multiple components at the same time, as we might want the Arduino to process other instructions without having to wait for the motor to finish its movement.

Exercise 3: Combining a Stepper Motor with a Touch Sensor

In the next exercise, I extended my previous setup by adding a touch sensor.

The goal was to stop the motor whenever the sensor was touched. This allowed me to directly influence the movement of the stepper motor through physical interaction.

I found this exercise particularly interesting because the motor was no longer limited to following a predefined sequence. Instead, it was also able to react to an external input.

Exercise 4: Combining the Stepper Motor with LEDs

After extending the setup with the touch sensor, I also integrated LEDs into the circuit.

The LEDs were supposed to provide visual feedback for the different states of the motor.

The red LED was supposed to light up whenever the motor rotated counterclockwise, while the green LED was supposed to light up whenever the motor rotated clockwise.

Whenever the touch sensor was touched, the motor was supposed to stop and both LEDs were supposed to turn off.

I particularly enjoyed this exercise because I was able to combine several concepts from the previous lectures.

At this point, it was no longer just about controlling individual components, but about connecting different components and allowing them to interact with each other.

Week 7: DC Motors, Transistors and Relays

24.11.2026

During the seventh week, we focused on DC motors and their differences compared to servo motors and stepper motors.

While a servo motor is mainly used to control specific positions, a DC motor is particularly suitable for continuous movements and higher speeds.

An important part of the lecture was the introduction of transistors and diodes. We learned how a transistor can be used to control a motor and how a diode can protect the circuit from voltage spikes.

Another exercise was to control the speed of the motor using a potentiometer. Additionally, a button was supposed to be integrated into the circuit to turn the motor on and off.

What I found particularly interesting was the importance of distinguishing between the current state of the button and the actual state of the motor.

Towards the end of the lecture, we were also introduced to the relay module. This module allows the Arduino to control another electrical circuit.

Week 8: Arduino and Python Communication

01.12.2026

During the eighth week, we discussed possible ideas for our own Arduino projects and learned about the communication between Arduino and Python.

Since I had already worked with Python during Tech Basics I, I found this lecture particularly interesting. It provides an opportunity to combine my existing knowledge from the previous semester with the new concepts introduced throughout this course.

By using the Python library pyserial, it is possible to establish serial communication between the Arduino and a Python program.

This allows us to transfer data from the Arduino to Python as well as send instructions from Python to the Arduino.

One of the exercises involved using a DHT11 sensor to measure temperature and humidity and processing the collected information within Python.

Another exercise involved sending a command from Python to the Arduino, which would then make an LED blink twice.

What I find particularly interesting is the possibility of connecting physical components with a digital interface. For example, Pygame could be used to create an interface that reacts to the input received from a sensor.

I think this also provides several interesting possibilities for my own Arduino project.

Current Progress and Personal Reflection

Throughout the previous lectures, I have developed a better understanding of how hardware and software work together.

While I initially focused on building simple electrical circuits and making LEDs light up, I was later able to control motors, integrate sensors and combine different components.

So far, I have particularly enjoyed working with servo motors and stepper motors because they allow me to directly observe how the written code affects the physical environment.

I also find the possibility of connecting Python with the Arduino very interesting, especially because it allows me to build upon my existing knowledge from Tech Basics I.

Another aspect that I found interesting throughout the course was the process of gradually combining different components. While individual exercises initially seemed relatively simple, combining multiple components opened up many new possibilities for interaction.

My next goal is to combine the knowledge I have gained throughout the previous lectures and use it to develop my own interactive Arduino project.

I want to create something that is technically achievable within the available time while also providing an interesting way for users to interact with the project.
