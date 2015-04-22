THIS PAGE IS UNDER CONSTRUCTION, THE SETUP GUIDE IS NOT FINISHED YET!

# Installations

A recommendation is to create a folder named Multirotor somewhere on your PC to gather everything.

## ST-link drivers
Download and install:
https://developer.mbed.org/teams/ST/wiki/ST-Link-Driver

## GCC-ARM
Download gcc-arm-none-eabi-4_9-2015q1-20150306-win32.zip 
https://launchpad.net/gcc-arm-embedded/+download

## Openocd 0.9
Download openocd-0.9.0-dev-150204220259 
Extract folder wherever you want.
http://www.freddiechopin.info/download/category/10-openocd-dev/

## Make
Download binaries (zip folder)
http://gnuwin32.sourceforge.net/packages/make.htm

----Building and compiling

1. Connect the board
2. Open cmd in the root folder
3. Type command "make.exe" 
4. Run the "ocd.bat"
5. Go to control panel->programs->Turn Windows features on or off
6. Select "Telnet client"
7. Proceed and activate it
8. Open cmd anyhwere
9. Type "telnet localhost 4444"
10. Type "reset halt"
11. Type "flash write_image erase <path-to-the-root>/build/blinkled.elf"
Example: flash write_image erase C:/Multirotor/blinkRepo/Multirotor/build/blinkled.elf
12. Type "reset run"
13. Now the green led should blink! 

Notes:
make clean does not function yet. Make sure to delete the build folder manually
if you want to rebuild. Hope this works for you!