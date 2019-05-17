The boot loader is a simulate ROM bootloader, which starts at $0000.

It's main job is to copy part of itself into the Kernal area of RAM, and then switch to executable mode.

Once switch to executable mode the ROM is no longer accessible.