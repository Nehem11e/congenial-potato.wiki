The initial steps are to get the ESP32 to speak the openHPSDR protocol. To include some of the functionality of the Hermes Lite 2.

# ESP32 Packet Flow

## Listen For Discovery Packet
The ESP32 should listen for Discovery Packets that will get sent by the host device(the following screen shots are from [openHPSDR_Ethernet_Protocol_v4.3.pdf](https://github.com/Nehem11e/congenial-potato/blob/main/openHPSDR_Ethernet_Protocol_v4.3.pdf)):

![image](https://github.com/Nehem11e/congenial-potato/assets/171144347/b7a8e7d8-709e-4d45-a221-ad8810791282)

## Respond with Discovery Reply Packet
![image](https://github.com/Nehem11e/congenial-potato/assets/171144347/1e95938f-bf17-4000-a7a2-9837fb54b80a)

## Transceiver Setup - TRANSMITER SPECIFIC PACKET
![image](https://github.com/Nehem11e/congenial-potato/assets/171144347/610c0374-e112-4a02-9d44-c3641734939a)

## Data Communication
After the host knows that the ESP32 is there then data can be sent back and forth. Either via **DDC Audio Packets** or **DUC I&Q Data Packets**

### ESP32 should listen for DUC I&Q DATA PACKETs
![image](https://github.com/Nehem11e/congenial-potato/assets/171144347/eae925cd-9d91-4531-a485-c768b23e41f0)

### ESP32 Resend I&Q Data
After receiving I&Q Data the ESP32 should loop it back and send it back to the host in a DDC PACKET
![image](https://github.com/Nehem11e/congenial-potato/assets/171144347/5406278f-695f-4750-b17d-d9bd62b69080)


