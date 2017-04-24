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