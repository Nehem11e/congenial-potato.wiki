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

# Block Diagram
![image](https://github.com/Nehem11e/congenial-potato/assets/171144347/862e193e-2f44-4cad-9847-0a13f6fd8985)


# Reference Repositories

## Web based SDR
https://www.openwebrx.de/

## FFT
https://toughengineer.github.io/demo/dsp/fft-perf/

## Audio Streaming
### Audio Streaming on Arduino
https://github.com/pschatzmann/arduino-audio-tools

### Audio Streaming on Web App
https://webrtc.github.io/samples/src/content/insertable-streams/audio-processing/

https://webrtc.github.io/samples/src/content/insertable-streams/audio-processing/


