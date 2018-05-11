[Working Project Link](https://youtu.be/hkuBzGHlp4M)

Welcome to the ECE387-Final-Individual wiki!

Alex Tutkovics

For my final project I connected my midterm project, the face tracker, to my arduino.  The arduino has a pir sensor and a led strip.  The pir sensor sends a signal to the arduino when it senses some movement.  When the arduino receives this pulse it turns on the led strip and also sends a HIGH pulse to the raspberry pi.  When the raspberry pi receives this signal, it starts its facial detection program.
![](https://cdn.instructables.com/FLS/R5D0/HZ9O2AF4/FLSR5D0HZ9O2AF4.LARGE.jpg)
In order to get facial detection to work on the pi, I had to download software called openCV.  OpenCV already had functions that could be called to connect my Raspberry Pi to a webcam. After the lengthy process of downloading and installing openCV on my Pi, I had to learn how to control servo motors using Python. I did this through many video tutorials, including the second link listed in references.
![](http://www.toptechboy.com/wp-content/uploads/2015/06/Raspberry-Pi-Servo.jpg)
