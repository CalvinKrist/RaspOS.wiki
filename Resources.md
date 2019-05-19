* [ARMv8 Intruction set](https://static.docs.arm.com/100898/0100/the_a64_Instruction_set_100898_0100.pdf)
* [BCM2837 ARM Peripherals manual](https://cs140e.sergio.bz/docs/BCM2837-ARM-Peripherals.pdf)
    * This is the board used by the Pi 3 B and 3 B+. Older Pi's used the BCM2835 or the BCM2836
* [Interupt / timer documentation](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2836/QA7_rev3.4.pdf)
    * Info on `Generic ARM Timer` found on page 13
* [Excelent list of memory mapped registers](https://github.com/raspberrypi/linux/blob/rpi-3.6.y/arch/arm/mach-bcm2708/include/mach/platform.h)
    * This is the header from a Linux distro. Consider implementing the same at some point
* [Full ARM Documentation.](https://static.docs.arm.com/ddi0487/ca/DDI0487C_a_armv8_arm.pdf?_ga=2.157161080.2134896525.1554409804-1120894666.1554134283)
    * 6666 pages. If you have a question, it can probably be answered here, although it will take work to find the answer
* [ARMv8 Exception and Interrupt Handling in AARch64](https://static.docs.arm.com/100933/0100/aarch64_exception_and_interrupt_handling_100933_0100_en.pdf)
* [Fundamentals of ARMv8](https://static.docs.arm.com/100878/0100/fundamentals_of_armv8_a_100878_0100_en.pdf)
    * Has lots of good information on interrupt and exception handling