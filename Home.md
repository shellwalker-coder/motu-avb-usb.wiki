# Purpose
The purpose of these wiki pages is to have a central place to document the status and methods for using the MOTU audio interfaces "Ultralite AVB" and "828ES" under Linux. The main discussion for **both** of these devices can be found in the ["Ultralite AVB" thread at linuxmusicians frum](https://linuxmusicians.com/viewtopic.php?p=89280#p89280). But since that thread has grown over 40 pages by now, it has become difficult (especially for newbies) to understand what the current situation is and solutions exist and under which conditions they work. Hence, this wiki ;-)

Those audio interfaces both support AVB and both also support usage as a USB device. Furthermore there appear to be 2 different type of "Ultralite AVB" devices on the market - an older type without ESS chips and a newer type _with_ ESS chips.
We shall discern the various usage modes within this wiki.  
<br />

# Status overview
| Operating mode | Status | Approach required for stable use | Dedicated page |
| -------------- | ------ | ----------------- | --- |
| AVB mode       | Reportedly working | AVB driver provided by <br /> Drumfix at https://github.com/Drumfix/avb4linux | Not yet defined. |
| USB Proprietary mode | Reportedly working | USB driver provided by <br /> Drumfix at <https://github.com/Drumfix/motu-avb-usb> | [USB-proprietary-mode](https://github.com/shellwalker-coder/motu-avb-usb/wiki/USB-proprietary-mode) |
| USB Audio Class compliant mode (*) <br /> [Devices **_without_** ESS chips] | Reportedly working ([link](https://linuxmusicians.com/viewtopic.php?p=132673#p132673)) | [New driver for Ultralite AVB](https://linuxmusicians.com/viewtopic.php?p=122814#p122814) | [USB-Audio-Class-compliant-mode](https://github.com/shellwalker-coder/motu-avb-usb/wiki/USB-Audio-Class-compliant-mode)|
| USB Audio Class compliant mode (*) <br /> [Devices **_with_** ESS chips] | Channel drifting issues | None known yet | [USB-Audio-Class-compliant-mode](https://github.com/shellwalker-coder/motu-avb-usb/wiki/USB-Audio-Class-compliant-mode)|


*) The devices are advertised as being USB Audio class compliant. However there have been various reports of issues experienced when using these devices under Linux. Refer to https://github.com/shellwalker-coder/motu-avb-usb/wiki/USB-Audio-Class-compliant-mode for more details.




