make the hex file of main code from your computer using Arduino IDE. 
Sketch-> verfiy/compile
Sketch-> Export compiled Binary
Sketch-> Show Sketch Folder

you can find of the path of the file by activate the 
      
      File->Prefrences-> Show verbose output during: compilation 

For me it is in the main folder. copy the file to odroid 
      cd main
      scp main.ino.eightanaloginputs.hex main root@192.168.1.199:./

download arduino IDE  **Linux ARM** from https://www.arduino.cc/en/main/software
unzip the folder
copy the folder to odroid


      scp -r arduino-1.8.2 root@192.168.1.199:./

connect to the odroid

      ssh root@192.168.1.199
      cd arduino-1.8.2
     ./install.sh
     cd ..
     /root/arduino-1.8.2/hardware/tools/avr/bin/avrdude -C/root/arduino-1.8.2/hardware/tools/avr/etc/avrdude.conf -v -patmega328p -carduino -P/dev/ttyArduino -b57600 -D -Uflash:w:/root/main.ino.eightanaloginputs.hex:i 


you should see output like below:
`avrdude: Version 6.3, compiled on Jan 17 2017 at 11:00:16
         Copyright (c) 2000-2005 Brian Dean, http://www.bdmicro.com/
         Copyright (c) 2007-2014 Joerg Wunsch

         System wide configuration file is "/home/mi/boroujeni/arduino-1.8.2/hardware/tools/avr/etc/avrdude.conf"
         User configuration file is "/home/mi/boroujeni/.avrduderc"
         User configuration file does not exist or is not a regular file, skipping

         Using Port                    : /dev/ttyUSB0
         Using Programmer              : arduino
         Overriding Baud Rate          : 57600
         AVR Part                      : ATmega328P
         Chip Erase delay              : 9000 us
         PAGEL                         : PD7
         BS2                           : PC2
         RESET disposition             : dedicated
         RETRY pulse                   : SCK
         serial program mode           : yes
         parallel program mode         : yes
         Timeout                       : 200
         StabDelay                     : 100
         CmdexeDelay                   : 25
         SyncLoops                     : 32
         ByteDelay                     : 0
         PollIndex                     : 3
         PollValue                     : 0x53
         Memory Detail                 :

                                  Block Poll               Page                       Polled
           Memory Type Mode Delay Size  Indx Paged  Size   Size #Pages MinW  MaxW   ReadBack
           ----------- ---- ----- ----- ---- ------ ------ ---- ------ ----- ----- ---------
           eeprom        65    20     4    0 no       1024    4      0  3600  3600 0xff 0xff
           flash         65     6   128    0 yes     32768  128    256  4500  4500 0xff 0xff
           lfuse          0     0     0    0 no          1    0      0  4500  4500 0x00 0x00
           hfuse          0     0     0    0 no          1    0      0  4500  4500 0x00 0x00
           efuse          0     0     0    0 no          1    0      0  4500  4500 0x00 0x00
           lock           0     0     0    0 no          1    0      0  4500  4500 0x00 0x00
           calibration    0     0     0    0 no          1    0      0     0     0 0x00 0x00
           signature      0     0     0    0 no          3    0      0     0     0 0x00 0x00

         Programmer Type : Arduino
         Description     : Arduino
         Hardware Version: 2
         Firmware Version: 1.16
         Vtarget         : 0.0 V
         Varef           : 0.0 V
         Oscillator      : Off
         SCK period      : 0.1 us

avrdude: AVR device initialized and ready to accept instructions

Reading | ################################################## | 100% 0.00s

avrdude: Device signature = 0x1e950f (probably m328p)
avrdude: reading input file "/tmp/arduino_build_326173/main.ino.hex"
avrdude: writing flash (18612 bytes):

Writing | ################################################## | 100% 5.11s

avrdude: 18612 bytes of flash written
avrdude: verifying flash memory against /tmp/arduino_build_326173/main.ino.hex:
avrdude: load data flash data from input file /tmp/arduino_build_326173/main.ino.hex:
avrdude: input file /tmp/arduino_build_326173/main.ino.hex contains 18612 bytes
avrdude: reading on-chip flash data:

Reading | ################################################## | 100% 3.79s

avrdude: verifying ...
avrdude: 18612 bytes of flash verified

avrdude done.  Thank you.`
