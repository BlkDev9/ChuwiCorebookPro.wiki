## Tutorial

To install the EFI you will need the zip for your macOS System version.
_note that you can use the Catalina EFI for older versions of macOS but you will need to change the AirportItlwm for your macOS version, the Released EFI are Plug and Play and you will not need to change anything if you are using 10.15+_

Extract the EFI folder and use the [MountEFI](https://github.com/corpnewt/MountEFI/archive/refs/heads/update.zip) command to open up your EFI partition in macOS, put the folder in the partition and reboot from there.

## Monterey TroubleShooting

You will need to put this boot arg before installing `-x`, you will get freezes and problems if you don't put it, you can remove it only when you get to the desktop, otherwise you will encounter Lag and 3D acceleration disabled, after you remove it, everything will work as Expected...

BlkDev9 -

