Welcome to the Multirotor wiki!

Toolchain Setup
=====================

The two most common OSes are Windows and Linux. To be able to develop for ST32 controllers follow one of the following guides:

- [[Linux-toolchain-setup]]
- [[Toolchain-windows-setup-(no-virtualbox)]]


Programming the Board
=============================

openocd programming
-------------------------

Linux
~~~~~~~~~~~~~~

sudo openocd -f /usr/local/share/openocd/scripts/board/st_nucleo_f4.cfg -c "program *compiled elf file* verify reset exit"



Attaching sensors and using I/O pins
========================================

5V tolerant?
----------------------

Not all pins are 5V tolerant! See here: http://developer.mbed.org/blog/entry/Hands-on-ST-Nucleo-board-with-a-shield/