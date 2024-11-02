#### Step-by-Step Guide
1. **Hardware Connections**: Connect the Arduino Uno and ATTiny84 as follows:
   | ATTiny84 Pin | Arduino Pin |
   |--------------|-------------|
   | VCC          | 5V          |
   | GND          | GND         |
   | MOSI         | D11         |
   | MISO         | D12         |
   | SCK          | D13         |
   | RESET        | D10         |

   add a 10 uF electrolytic capacitor between Arduino-RESET (positive) and Arduino-GND (negative).
   
2. **Arduino IDE Setup**:
     Please, notice that during these steps neither the ATTiny nor the capacitor are needed, therefore they can be
     temporarily disconnected.

   - Install the ATTiny core in the Arduino IDE:
     Add this link  
     ```
        https://raw.githubusercontent.com/damellis/attiny/ide-1.6.x-boards-manager/package_damellis_attiny_index.json
     ```
     to your Preferences/Additional boards manager URLs inside IDE preferences.

     Then install the "attiny" library by "David A. Hellis".

   - Set up the Arduino Uno as an ISP:
     Inside Arduino IDE, in your tool tab select: 
     programmer = "AVR ISP" and load the "Arduino ISP" sketch from file/examples/arduinoISP.

3. **Uploading Code**:
   - Connect both the ATTiny84 and the capacitor as described in point 1.
   - In your tools tab select: board = "ATTiny24/44/84", Clock = "Internal 1 MHz", Processor = "ATTiny84", Programmer = "Arduino as ISP"
     then click on "Burn bootloader".
   - At this point you can normally upload your code by clicking the upload button inside your IDE.
