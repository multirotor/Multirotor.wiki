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

sudo openocd -f /usr/local/share/openocd/scripts/board/st_nucleo_f4.cfg -c "program *compiled elf file* verify reset exit"

