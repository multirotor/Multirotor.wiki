Welcome to the Multirotor wiki!

Toolchain Setup
=====================

The two most common OSes are Windows and Linux. To be able to develop for ST32 controllers follow one of the following guides:

- [[Linux-toolchain-setup]]
- [[Toolchain-windows-setup-(no-virtualbox)]]


Building
===========================

- make a "build" directory in the Mutirotor directory <code>mkdir build</code> (see out-of-source builds, http://voices.canonical.com/jussi.pakkanen/2013/04/16/why-you-should-consider-using-separate-build-directories/)
- switch to the build directory: <code>cd build</code>
- run <code>cmake ../</code> to run the cmake script CMakeLists.txt in the Multirotor directory
- run <code>make</code>
- now you can program the board with the binary file compiled in the build directory


Programming the Board
=============================

openocd programming
-------------------------

Linux

sudo openocd -f /usr/local/share/openocd/scripts/board/st_nucleo_f4.cfg -c "program *compiled elf file* verify reset exit"



Attaching sensors and using I/O pins
========================================

5V tolerant?
----------------------

Not all pins are 5V tolerant! See here: http://developer.mbed.org/blog/entry/Hands-on-ST-Nucleo-board-with-a-shield/

Debugging
=========================================

Using GDB
---------------------

ARM Eclipse Plugin with OpenOCD debugging

- Install GDB: sudo apt-get install gdb-arm-none-eabi
- Follow http://gnuarmeclipse.livius.net/blog/plugins-install/
- Select the "GNU ARM C/C++ OpenOCD debugging" plugin in the install dialogue
- When configuring GDB in Eclipse, change the line "${cross_prefix}gdb${cross_suffix}" in GDB Client Setup to "arm-none-eabi-gdb"
- Change the Config Options into "-f /usr/local/share/openocd/scripts/board/st_nucleo_f4.cfg"

