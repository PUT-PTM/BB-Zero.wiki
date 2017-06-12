# Welcome to the BB-Zero wiki!

## About BB-Zero

  BB-Zero is balancing robot. It uses widely known techniques to balance and here we want to describe it in few words.

### Reading angle

  The key part of balancing robot is calculating it's current position. Basically you can use just accelerometer or just gyroscope but what we used is something which uses both of them - **complementary filter**. It takes useful values from both sensors. It means that it is using low-pass filter on accelerometer (to cut-off too high signal frequencies) and high-pass filter on gyroscope (to cut-off too low signals) and then combines it to output. There are more solutions to read the angle but it's relatively simple in implementation and gives results that are good enough.

### Response to angle change

  Reading current angle gives us the posibility to determine where is the target position to balance. Now we have to response to value that we are reading from complementary filter and there is a time for PID regulator. There are many ways to set best values and each case is different so for this informations search in the Internet. It really depends on implementation and motors that you are using.

## Getting started

  Check out the releases tab and download the newest release. It contains the source code if you want to change something and also binary files so you can use it in CoFlash to program your STM.