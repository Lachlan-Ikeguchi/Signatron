# Signatron
## The idea
A handheld affordable multi-tool combining the features of a multimeter, an oscilloscope, signal generator, and a serial protocol reader / sender.  The target market are students and hobbyist roboticist.

## Requirements
To be successful, the device must:
### General
- Have a wheel selector with 4 positions for multimeter mode, oscilloscope mode, signal generator mode, and a serial interceptor mode.
- Cost at a maximum of $1000 AUD.
- Have an in-build power supply via battery.
- Charged using USB-C.
- Accessible safety features such as fuses and breaker switches for over current and over-voltage protection.
- Battery charge display.
- Removable SD card port used for message capture and measurement storage.
- Automatic circuit disconnection when over-voltage detected.

### Multimeter Mode
- Supports DC and AC.
- Measure voltage up to 60 DCV and 25 ACV.
- Measure current up to 10A.
- Measure capacitance.
- Measure inductance.
- Measure resistance.
- Validate connectivity.
- Dial to switch between the modes.

### Oscilloscope Mode
- Measure up to 50 MHz in bandwidth @ 250 MHz sampling rate.
- Have a 3.5 inch 480 by 320 display.
- Dial to move through phase.
- Dial to scale phase shown.
- Dial to scale shown amplitude.

### Signal Generator Mode
- Can produce a PWM with specified voltage amplitude, frequency, and duty cycle via existing dials.

### Serial Reader and Sender Mode
- Read and send SPI.
- Read and send I2C.
- Read and send CAN.
- Read and send UART over TTL and RS-485.
- Dial to switch between protocols.
- Buffer to send 32 bytes in a row.
- A row of buttons corresponding to 16 bits toggling on and off to append to the buffer with a specific "write" button.
- A clear writing buffer button.
- An intuitive display to read and see message being written.
- Capture messages and store them on SD.
- Scroll through messages.

## Architecture
### FPGA
- Used for hardware acceleration for heavy computation tasks.
- Used for high-speed measurements and processing, i.e. the oscilloscope.

### Microcontroller
- Used for everything else and manages the FPGA.

