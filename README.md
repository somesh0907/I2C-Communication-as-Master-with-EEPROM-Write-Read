# I2C Master Communication with EEPROM on 8051 Microcontroller

## Project Overview

This project demonstrates how to implement the I2C (Inter-Integrated Circuit) protocol on an 8051 microcontroller acting as an I2C master to communicate with an external EEPROM (e.g., 24LC02). The microcontroller writes a byte of data to a specified memory location in the EEPROM and reads it back to verify successful communication.

## Hardware Setup

- **Microcontroller:** 8051 (e.g., AT89C51)
- **Peripheral:** EEPROM 24LC02 or similar I2C EEPROM
- **Connections:**
  - SDA (Data line) connected to P1.0
  - SCL (Clock line) connected to P1.1
  - Pull-up resistors (typically 4.7 kΩ) connected to SDA and SCL lines
- **Power supply** and ground connections as per standard practice

## How It Works

1. **I2C Start Condition:**  
   The master generates a start condition by pulling SDA low while SCL is high.

2. **Addressing EEPROM for Write:**  
   The master sends the EEPROM’s 7-bit address followed by a write bit (`0`). The EEPROM acknowledges if the address matches.

3. **Sending Memory Address and Data:**  
   The master sends the internal memory address inside the EEPROM to write to, followed by the data byte.

4. **I2C Stop Condition:**  
   The master sends a stop condition to end the transmission.

5. **Read Operation:**  
   The master repeats the start condition, sends the EEPROM address with the read bit (`1`), and reads back the byte stored at the specified memory address.

6. **Acknowledge Handling:**  
   The master checks for acknowledgment (ACK) bits after each byte to ensure proper communication.

## Code Explanation


#include <reg51.h>
#include <intrins.h>

#define SDA P1_0
#define SCL P1_1

void I2C_Start(void);
void I2C_Stop(void);
bit I2C_Write(unsigned char dat);
unsigned char I2C_Read(bit ack);
void Delay_us(unsigned int);

void main() {
    unsigned char data_write = 0x55;  // Data byte to write to EEPROM
    unsigned char data_read;

    //Write data byte to EEPROM at memory address 0x00
    I2C_Start();
    I2C_Write(0xA0);       // EEPROM address + write bit
    I2C_Write(0x00);       // Memory address 0x00
    I2C_Write(data_write); // Write data
    I2C_Stop();

    Delay_us(5000);        // Wait for EEPROM write cycle

    // Read back the data from EEPROM
    I2C_Start();
    I2C_Write(0xA0);       // EEPROM address + write bit (to set memory address)
    I2C_Write(0x00);       // Memory address 0x00
    I2C_Start();
    I2C_Write(0xA1);       // EEPROM address + read bit
    data_read = I2C_Read(0); // Read byte without ACK (last byte)
    I2C_Stop();

    while(1); // Infinite loop
}


* `I2C_Start()` and `I2C_Stop()` generate the start and stop conditions on the bus.
* `I2C_Write()` sends a byte and returns ACK status.
* `I2C_Read()` reads a byte and sends an ACK/NACK based on the argument.
* `Delay_us()` is a simple delay function for timing.

## How to Use

1. Connect the EEPROM SDA and SCL pins to P1.0 and P1.1 on your 8051 board, respectively, with pull-up resistors.
2. Load the code into your Keil IDE and compile for the target microcontroller.
3. Program the generated HEX file onto your 8051 development board or simulate in Proteus.
4. Power up the system; the microcontroller will write `0x55` to EEPROM address `0x00` and then read it back.
5. Use debugging or serial output (optional) to verify the read data.

## Extending the Project

* Add support for multiple memory addresses with loops to write/read arrays.
* Implement error handling for missing acknowledgments.
* Create functions for random read, current address read, and page write modes.
* Interface with other I2C devices such as sensors, RTCs, or DACs.

## Prerequisites

* Keil µVision IDE or equivalent for compiling 8051 code.
* Proteus or real hardware for simulation/testing.
* Basic knowledge of I2C protocol and 8051 microcontroller programming.

---

## Contact and Contributions

For any questions, suggestions, or bug reports, please open an issue or submit a pull request.

---

**Thank you for exploring the I2C Master Communication with EEPROM project!**


