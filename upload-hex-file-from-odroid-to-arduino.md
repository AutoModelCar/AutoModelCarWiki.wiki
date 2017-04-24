make the hex file of main code from your computer using Arduino IDE. 
Sketch-> verfiy/compile
Sketch-> Export compiled Binary

you can find of the path of the file by activate the File->Prefrences-> Show verbose output during: compilation 
scp -r /tmp/arduino_build_386682/main.ino.hex

download arduino IDE Linux 32 bits from https://www.arduino.cc/en/main/software
unzip the folder
copy the folder to odroid

      scp -r arduino-1.8.2 root@192.168.1.199:./

connect to the odroid
ssh root@192.168.1.199
