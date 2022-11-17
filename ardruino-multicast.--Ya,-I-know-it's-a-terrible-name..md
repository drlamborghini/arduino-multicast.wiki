Welcome to the arduino-multicast wiki!

Welcome to the arduino-multicast wiki!

This is my first attempt at programming an Arduino system. There is a lot thrown in here specifically to learn the Arduino development tools and libraries so it may look like a lot of code for such a small feature set.

The system intent is to read environmental sensors and system conditions and then multicast information as ASCII text.

Why mulitcast? The answer is that it's an easy way to get information out of the Arduino system without worrying about servers and connections. As this is a supposed to be a learning project, simpler is better.

I've coded a multicast receiver that runs on Ubuntu Linux and will include that code in a separate project.

I've chosen the SparkFun Thing Plus - ESP32 WROOM (USB-C) (https://www.sparkfun.com/products/20168) as the Arduino board because of it's feature set and a built-in I2C (Qwicc) eco-system for attaching other circuits. I'm not much for soldering and the Qwiic bus just works.

Other boards include:

SparkFun Atmospheric Sensor Breakout - BME280 (Qwiic)](https://www.sparkfun.com/products/15440) SEN-15440
SparkFun MOSFET Power Controller](https://www.sparkfun.com/products/11214) PRT-11214
SparkFun Ambient Light Sensor - VEML7700 (Qwiic)](https://www.sparkfun.com/products/18981) SPX-18981
Also, because I want this system to operate remotely using solar power

Lithium Ion Battery - 2Ah](https://www.sparkfun.com/products/13855) PRT-13855
SparkFun Sunny Buddy - MPPT Solar Charger](https://www.sparkfun.com/products/12885) PRT-12885
Also uses ESP32 ultra low power mode to extend battery life The first version included an http server for testing


