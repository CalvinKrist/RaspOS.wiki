1. From page 102 of the `BCM2837 ARM Peripherals`, we see that GPIO pins 14 and 15 needs to be set to mode ALT5. We see how to do this on page 92 of the `BCM2837 ARM Peripherals`. Example code is below.
```
selector = get32(GPFSEL1);
selector &= ~(7<<12);                   // clean gpio14
selector |= 2<<12;                      // set alt5 for gpio14
selector &= ~(7<<15);                   // clean gpio15
selector |= 2<<15;                      // set alt5 for gpio 15
put32(GPFSEL1,selector);
```
2. The GPIO pins 14 and 15 must be set to NEITHER pull up nor pull down. The exact mechanisms for how to do this ar eon page 101 of the `BCM2837 ARM Peripherals`. Example code is below.
```
put32(GPPUD,0);
delay(150);
put32(GPPUDCLK0,(1<<14)|(1<<15));
delay(150);
put32(GPPUDCLK0,0);
```
3. At this point, the GPIO pins are configured for the Mini UART. From here, we manipulate the Mini UART registers to control it. This documentation starts on page 8 of the `BCM2837 ARM Peripherals`. An example configuration is shown below.
```
put32(AUX_ENABLES,1);                   //Enable mini uart (this also enables access to its registers)
put32(AUX_MU_CNTL_REG,0);               //Disable auto flow control and disable receiver and transmitter 
put32(AUX_MU_IER_REG,0);                //Disable interrupts from receiving and transmitting
put32(AUX_MU_LCR_REG,3);                //Enable 8 bit mode
put32(AUX_MU_MCR_REG,0);                //Set RTS line to be always high
put32(AUX_MU_BAUD_REG,270);             //Set baud rate to 115200
put32(AUX_MU_IIR_REG,6);                //Clear FIFO

put32(AUX_MU_CNTL_REG,3);               //Finaly, enable transmitter and receiver
```