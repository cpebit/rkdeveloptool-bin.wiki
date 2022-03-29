# USB driver setup for Windows (you only have to do this once)
- For setting up the generic usb driver we need Zadig, download here: https://zadig.akeo.ie/
- Start Zadig.
- Plug the device via USB.
- For the RK3308: Hold the reset button for 10 seconds, the LED should go off.
- For the RV1109: Press and hold the button while plugging in the USB cable.
- In Zadig do: Options --> list all devices.
- Select "Unknown device xxx" and validate the USB id is 2207 330E for RK3308 or 2207 110B for the RV1109 based boards.
- Leave everything default (WinUSB driver) and click "Install driver"
- Wait a while until the generic USB driver is installed.
- Download and install the Microsoft Visual C++ Redistributable: https://aka.ms/vs/16/release/vc_redist.x64.exe

# Flashing
- Download the flash tool: https://github.com/cpebit/rkdeveloptool-bin/archive/refs/heads/master.zip and unzip somewhere.
- Plug the device via USB.
- For the RK3308: Hold the reset button for 10 seconds, the LED should go off.
- For the RV1109: Press and hold the button while plugging in the USB cable.
- Now AAWireless is in maskrom mode
- Unpack image file (gz)
- Flash image
```
Windows
start a cmd window (don't use PowerShell) and run: flash_windows.bat <rk3308 or rv1109> <unpacked image file>

Linux
flash_linux.sh <rk3308 or rv1109> <unpacked image file>

MacOS
flash_macos.sh <rk3308 or rv1109> <unpacked image file>
```