All the details have already been described by the original author of the RFM95/LoWaWAN libraries for ATTiny84.  
Directly refer to his original [blog](https://www.iot-lab.org/blog/663/).

In my application a basic "reset_ttn_fcnt.sh" (Visible in /examples/bmp280_example/reset_ttn_fcnt.sh) executable shell script was created to reset all the frame counters and deactivate downlink messages. 

As a quick setup guide, the **main configurations** for the TTN are summarized here.  
While creating your TTN end-device ensure to check these configurations:
- Add a new End Device in V3 (Manual)
- Frequency Plan: select Europe 863-870 MHz (SF9 for RX2 – recommended)
- LoRaWAN version: 1.0.2
- Regional Parameter version: PHY v1.0.2 rev B

Select "Show advanced activation, LoRaWAN and Cluster setting":
- Activation by Personalization (ABP)
- Aditional LoRaWAN class capabilities: None (Class A only)
- Leave the selected tick box Use network’ s default MAC settings
- Set the ID and security parameters (needed in your secconfig.h file)
- Register the end Device.

Navigate to "Advances settings options" at "Network layer settings":
- The Frame counter width is probably 16 bit
- The RX1 Delay is 5 seconds
- The RX1 Data Rate Offset is 0
- Optional Resets Frame Counters Enabled
- The RX2 Data Rate Index for EU868 devices is 3
- The RX2 Frequency for EU868 devices is 869525000
- This setting is optional:
  The Factory Preset Frequencies for EU868 devices with 8 channels is:
  868100000, 868300000, 868500000, 867100000, 867300000, 867500000, 867700000, 867900000
- Status count periodicity: change this to 0. 
- Status time periodicity: set to 0
- Use ADR: disable this.

Install TTN client (information present in the linked blog) and run the command:

```
   ttn-lw-cli end-devices set --application-id my-app-id --device-id my-device-id --mac-settings.schedule-downlinks=false
```

to deactivate downlink messages.