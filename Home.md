# Introduction

In recent years several small transceivers have been built around the si5351 clock generator and a microcontroller. There services are compact and inexpensive but the limited power of the microcontroller (ATMEGA328P in the case of the uSDX) result in inferior performance due to a lack of resources. 

The heart of the "POTAtato" concept is to offload the computationally intensive work of filtering and demodulating the receive audio and creating the TX phase+magnitude data using the processing power of a smartphone, tablet, or laptop computer. Am ESP32 module replaced the 328p and streams TX/RX data as well as control signals to a single page web app which is responsible for all the command and control, audio im/out, and signal processing functions.

# Components
## Front end
The front end is any device with speakers, microphone, a web browser, and WiFi. This approach makes the use of this radio device agnostic.

## Micro Controller
An ESP32-S3 connected to the front end device through wifi. 
It also interfaces with a si5351 CMOS clock generator
It also interfaces with the RF board for relay switching and PA level specification.

## RF Generator
A si5351 is used to generate the RF signal 

## RF Board
the RF board will be very similar to that of the uSDX

# Block Diagram
![image](https://github.com/Nehem11e/congenial-potato/assets/171144347/862e193e-2f44-4cad-9847-0a13f6fd8985)


# References Repositories
## High Performance SDR
https://openhpsdr.org/

## Web based SDR
Receive only
https://www.openwebrx.de/

Receive and Transmit
https://james.ahlstrom.name/quisk/docs.html

https://github.com/F4HTB/Universal_HamRadio_Remote_HTML5

## Web based waterfall
https://github.com/ddcc/d3-waterfall

https://github.com/ccorcos/webaudio-waterfall

## FFT
https://toughengineer.github.io/demo/dsp/fft-perf/

## Audio Streaming
### Audio Streaming on Arduino
https://github.com/pschatzmann/arduino-audio-tools

### Audio Streaming on Web App
https://webrtc.github.io/samples/

https://webrtc.github.io/samples/src/content/insertable-streams/audio-processing/


