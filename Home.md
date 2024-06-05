# Introduction

# Components
## Front end
The front end is any device with speakers, microphone, and a web browser. This approach makes the use of this radio device agnostic

## Micro Controller
An ESP32-S3 connected to the front end device through wifi. 
It also interfaces with a si5351 CMOS clock generator
It also interfaces with the RF board for relay switching and PA level specification.

## RF Generator
A si5351 is used to generate the RF signal 

## RF Board
the RF board will be very similar to that of the uSDX
