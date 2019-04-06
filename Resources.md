* [ARMv8 Intruction set](https://static.docs.arm.com/100898/0100/the_a64_Instruction_set_100898_0100.pdf)
* [BCM2837 ARM Peripherals manual](https://cs140e.sergio.bz/docs/BCM2837-ARM-Peripherals.pdf)
    * This is the board used by the Pi 3 B and 3 B+. Older Pi's used the BCM2835 or the BCM2836
* [Interupt / timer documentation](https://github.com/raspberrypi/documentation/blob/master/hardware/raspberrypi/bcm2836/QA7_rev3.4.pdf)
    * Info on `Generic ARM Timer` found on page 13
* [Excelent list of memory mapped registers](https://github.com/raspberrypi/linux/blob/rpi-3.6.y/arch/arm/mach-bcm2708/include/mach/platform.h)
    * This is the header from a Linux distro. Consider implementing the same at some point
