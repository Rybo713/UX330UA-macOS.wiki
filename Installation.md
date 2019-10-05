# Welcome to the UX330UA-macOS Installation
![UX330UAK](https://laptoping.com/specs/wp-content/uploads/2017/05/Asus-Zenbook-UX330UA-AH54-AH5Q-2.png)

## Note: Use the Tools.sh to disable TouchID and gatekeeper.
## For Installation: 
* Use the guide from https://github.com/hieplpvip/ASUS-ZENBOOK-HACKINTOSH
* Use modified kexts down below
* Look at ForceKextsToLoad Section and follow the instructions there.
* Reboot
* Done!

## OR

### Must use APFS (No HFS+J Support)
* Use my repo and copy everything from my CLOVER folder to your newly installed CLOVER folder.
* Use KextBeast provided in Tools folder and install all kexts from my /L/E folder to your /L/E folder
* Use KextBeast to install X86PlatformPluginInjector.kext to /L/E
* Look at ForceKextsToLoad Section and follow the instructions there.
* Reboot
* Done!

## For modified kexts: Use kexts from Library/Extensions from my repo
* VoodooI2C
* VoodooI2CHID
* CPUFriend
* CPUFriendDataProvider (Only for i5-7200U)

## ForceKextsToLoad
Looking at your config.plist, you will notice an entry in KernelAndKextPatches/ForceKextsToLoad for IONetworkingFamily.kext and IOGraphicsFamily.kext. This is intended only for installation scenarios and should probably be removed for post-install.

## For HFS+J Support
Put [HFSPlus.efi](https://raw.githubusercontent.com/JrCs/CloverGrowerPro/master/Files/HFSPlus/X64/HFSPlus.efi) into /drivers64UEFI folder in Clover.

## For SATA3 Drive Support
Put [SATA-100-Series-Unsupported.kext](https://markwithtech.com/attachment.php?aid=14) into /Kexts/Other in Clover.

## Credits:
* hieplpvip (For the amazing Asus Zenbook Guide) https://github.com/hieplpvip/ASUS-ZENBOOK-HACKINTOSH
* the-darkvoid (For the modified VoodooI2C Kext and CPUFriendDataProvider) https://github.com/the-darkvoid/XPS9360-macOS
abn6x (For the guide to undervolt) https://www.insanelymac.com/forum/topic/331775-guide-how-to-undervolt-your-haswell-and-above-cpu/