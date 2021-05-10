# Purpose
The purpose of these wiki pages is to have a central place to document the status and methods of using the MOTU audio interfaces "Ultralite AVB" and "828ES" under Linux. The main discussion for **both** of these devices is found in the "Ultralite AVB" thread over at the linuxmusicians forum (see links below).  

Those audio interfaces both support AVB and both also support usage as a USB device.
We shall discern the various usage modes within this wiki.  
<br />

# Status overview
| Operating mode | Status | Approach required for stable use | Reference URLs | Dedicated page |
| -------------- | ------ | ----------------- | --- | --- |
| AVB mode       | Reportedly working | AVB driver provided by <br /> Drumfix at https://github.com/Drumfix/avb4linux | [Ultralite AVB thread at linuxmusicians](https://linuxmusicians.com/viewtopic.php?f=6&t=18046&start=510) | Not yet defined. |
| USB Proprietary mode | Reportedly working | USB driver provided by <br /> Drumfix at <https://github.com/Drumfix/motu-avb-usb> | [Ultralite AVB thread at linuxmusicians](https://linuxmusicians.com/viewtopic.php?f=6&t=18046&start=510) | [USB-proprietary-mode](https://github.com/shellwalker-coder/motu-avb-usb/wiki/USB-proprietary-mode) |
| USB Audio Class compliant mode (*) | Channel drifting issues | None known yet | [Ultralite AVB thread at linuxmusicians](https://linuxmusicians.com/viewtopic.php?f=6&t=18046&start=510)| [USB-Audio-Class-compliant-mode](https://github.com/shellwalker-coder/motu-avb-usb/wiki/USB-Audio-Class-compliant-mode)|

*) The devices are advertised as being USB Audio class compliant. However there have been various reports of issues experienced when using these devices under Linux. Refer to https://github.com/shellwalker-coder/motu-avb-usb/wiki/USB-Audio-Class-compliant-mode for more details.




