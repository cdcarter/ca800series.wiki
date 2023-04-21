CA801 SBC

- Runs at 3.3V
- Main processor: 65c816
- Memory: 128k Byte SRAM [(AS6C1008-55PCN)](https://www.mouser.com/ProductDetail/Alliance-Memory/AS6C1008-55PCN?qs=E5c5%252Bmu3i39qb4Qta5D2qg%3D%3D&countryCode=US&currencyCode=USD)
- Co Processor: Raspberry Pi Pico (or USB-C clone!) and MCP23017 GPIO Expander to connect to A15..A0)
  - Bootstrap as much of the RAM memory map as you could possibly want, before starting 65816 processor
  - During normal operation, can read/write to it as if it were a UART, the characters written will be echoed to the serial terminal (and vice versa). The control registers also allows the 816 to control the onboard LED (and maybe even the wifi chip... i2c...something...)

## Pre-Startup
The Pico is connected directly to the CA800 data bus and the control lines (D0..D7, RESB, PHI2, RWB), and through an I2C bus (SDA0, SCL0) and a GPIO expander, it is connected to A15..A0). While holding the RESB low, the Pico will load a ROM image and copy it into the RAM at the appropriate addresses.
The Pico also has direct connection to A16. The default behavior is to load into Bank 0. 
Can we pretend there's a block file system the way MicroPython seems to do and support programming over USB?

### Pin Assignment
GPIO 0 = Primary I2C bus Clock
GPIO 1 = Primary I2C bus Data
GPIO 2 = D0
GPIO 3 = D1
GPIO 4 = D2
GPIO 5 = D3
GPIO 6 = D4
GPIO 7 = D5
GPIO 8 = D6
GPIO 9 = D7
GPIO 10 = RESB
GPIO 11 = PHI2
GPIO 12 = RWB
GPIO 13 = A16 (Bank Bit)
GPIO 14 = RESERVED (A17 Bank Bit)
GPIO 15 = A0 
GPIO 16 = A1
GPIO 17 = A2
GPIO 18 = CS0
GPIO 19 = CS1B
GPIO 20
GPIO 21
GPIO 22
[break for wifi pins]
GPIO 26
GPIO 27
GPIO 28

Options for 6 remaining pins:
- A15, A14, IOREQ (could we do address decoding in time, definitely with enough state machines)
- clock qualified RD/RW lines (would take multiple state machines? but definitely doable in time)
- Tx/Rx or full SPI CLK/MOSI/MISO/CS for talking to another Pico (maybe the wireless eats this)
- do VPA/VPB make anything better?
- with VPA/VPB (or even just with low PHI2) can we latch and output the bank bit?
- and or is there a clock stretching answer here? which would mean there's PHI2O and CLKO...

## During regular operations
After startup, the Pico will provide the 4?8?MHz square wave PIO program in an unused state machine, the system clock. 
The Pico will have a chip select, probably like a c22 with 1 pin active low 1 pin active high. 
At least 3 registers... 
1) 'UART' (really just writing to stdlib on the pin) Tx/Rx 
2) Board control / bank control
3) 

## How many cycles is 35/55/85ns at various MHz?
...and other overclocking questions?

### References
- PicoTube project, which connects to a 6502 bus via PIO. Cascading state machines and neat stuff, 
  - https://github.com/dp111/PicoTube/blob/master/bus6502.pio
  - https://github.com/dp111/PicoTube/blob/master/tube-ula.c


## TODO:
[ ] Price out DIP SRAMs that offer 256k, 512k, 1024k, 2048k bytes of storage. I thought the 128k was a 512k but it'll do for now).