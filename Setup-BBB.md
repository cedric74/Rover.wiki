
###  Load at boot time uEnv.txt

cat /boot/uEnv.txt

### Expanding File System Partition on mSD 

http://elinux.org/Beagleboard:Expanding_File_System_Partition_On_A_microSD

### Wifi

`#WiFi Example`
`allow-hotplug wlan0`
`#auto wlan0`
`iface wlan0 inet static`
    `wpa-ssid "******"`
    `wpa-psk  "*******"`
    `address ********`

### PWM

Link:
http://www.blaess.fr/christophe/2013/07/06/beaglebone-black-et-pwm/

4 PWM : P8_13, P9_14, P9_21, P9_31, P9_42

### PRU 

Link:
https://www.element14.com/community/community/designcenter/single-board-computers/next-gen_beaglebone/blog/2013/05/22/bbb--working-with-the-pru-icssprussv2

Step 1: Get the PRU system enabled on the BBB board


Compile this with "dtc -O dtb -o PRUIO-00A0.dtbo -b 0 -@ PRUIO-00A0.dts"

Then copy the .dtbo file to '/lib/firmware' 

Load the .dtbo:

`
echo PRUI > /sys/devices/bone_capemgr.9/slots
cat /sys/devices/bone_capemgr.9/slots
 0: 54:PF--- 
 1: 55:PF--- 
 2: 56:PF--- 
 3: 57:PF--- 
 4: ff:P-O-L Bone-LT-eMMC-2G,00A0,Texas Instrument,BB-BONE-EMMC-2G
 5: ff:P-O-- Bone-Black-HDMI,00A0,Texas Instrument,BB-BONELT-HDMI
 6: ff:P-O-L Bone-Black-HDMIN,00A0,Texas Instrument,BB-BONELT-HDMIN
 7: ff:P-O-L Override Board Name,00A0,Override Manuf,am33xx_pwm
 8: ff:P-O-L Override Board Name,00A0,Override Manuf,bone_pwm_P9_14`
***

***

***
