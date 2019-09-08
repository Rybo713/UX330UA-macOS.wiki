# Welcome to the UX330UA-macOS Updating Guide
![UX330UAK](https://laptoping.com/specs/wp-content/uploads/2017/05/Asus-Zenbook-UX330UA-AH54-AH5Q-2.png)

## For Updating: 
* Use the guide from https://github.com/hieplpvip/ASUS-ZENBOOK-HACKINTOSH/wiki/Basic-Instruction
* Reboot
* Done!

## OR

### Must use APFS (No HFS+J Support)
* Clone my repo
* Replace my EFI folder with your EFI folder.
* Use KextBeast to install the latest kexts to /Library/Extensions
* Reboot with boot flag `-f`
* Open Terminal and type `sudo kextcache -i /`
* Then type `sudo reboot now`
* Done!

## Credits:
* hieplpvip (For the amazing Asus Zenbook Guide) https://github.com/hieplpvip/ASUS-ZENBOOK-HACKINTOSH
* the-darkvoid (For the modified VoodooI2C Kext and CPUFriendDataProvider) https://github.com/the-darkvoid/XPS9360-macOS
abn6x (For the guide to undervolt) https://www.insanelymac.com/forum/topic/331775-guide-how-to-undervolt-your-haswell-and-above-cpu/