## Serial connection
1. Загружаешь Ubuntu и подключаешь USB кабель от уже включенной платы  
2. Устройство Silabs должно само определиться системой, проверяешь это командой  
urock@ubook:~$ lsusb  
Bus 001 Device 006: ID 10c4:ea60 Cygnal Integrated Products, Inc. CP210x UART Bridge / myAVR mySmartUSB light  

3. Устанавливаешь программу screen  
sudo apt-get install screen  
4. Проблема узнать имя USB устройства, но если у тебя подключено только одно, то скорее всего оно называется /dev/ttyUSB0  
проверяешь что оно есть в системе:  
ls -l  /dev/ttyUSB0  

5. Подключаешься к ком порту через screen  
urock@ubook:~$ sudo screen /dev/ttyUSB0 115200   

6. Должно что-то появиться  

7. Для отключения  
CNTL+SHIFT+A (одновременно), затем D или K  

TCP/IP PPP over serial
http://www.tldp.org/HOWTO/PPP-HOWTO/direct.html


## Ethernet Connection
1. Настроил прямое соединение через кабель. Ноутбук соединил прямо с платой, разъем на microzed
https://forums.xilinx.com/t5/Embedded-Linux/Zynq-Network-IP-address-configuration/td-p/359229
2. root@zynq:~# ifconfig eth0 192.168.1.24
3. Настроил на Ubuntu ноуте адрес 192.168.1.23
4. Проверил ssh соединение
ubook$ ssh root@192.168.1.24
OK