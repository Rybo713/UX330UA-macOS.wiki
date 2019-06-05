# Warning: Experimental Branch (No Support)
## OpenCore Bootloader
# Welcome to the UX330UA-macOS Installation
![UX330UAK](https://laptoping.com/specs/wp-content/uploads/2017/05/Asus-Zenbook-UX330UA-AH54-AH5Q-2.png)

## Note: Use the Tools.sh to disable TouchID and gatekeeper.
## For Installation: 
* Use the guide from https://github.com/hieplpvip/ASUS-ZENBOOK-HACKINTOSH
* Use modified kexts down below
* Replace CLOVER Bootloader with OpenCore Bootloader using the OpenCore folder in my repo.
* Reboot 
* Done
## OR

### Must use APFS (No HFS+J Support)
* Use my repo and replace everything from my OpenCore folder to your EFI folder.
* Use KextBeast provided in Tools folder and install all kexts from my /L/E folder to your /L/E folder
* Use KextBeast to install X86PlatformPluginInjector.kext to /L/E
* Reboot
* Done!

## For modified kexts: Use kexts from Library/Extensions from my repo
* VoodooI2C
* VoodooI2CHID
* CPUFriend
* CPUFriendDataProvider (Only for i5-7200U)

## Credits:
* hieplpvip (For the amazing Asus Zenbook Guide) https://github.com/hieplpvip/ASUS-ZENBOOK-HACKINTOSH
* the-darkvoid (For the modified VoodooI2C Kext and CPUFriendDataProvider) https://github.com/the-darkvoid/XPS9360-macOS
abn6x (For the guide to undervolt) https://www.insanelymac.com/forum/topic/331775-guide-how-to-undervolt-your-haswell-and-above-cpu/