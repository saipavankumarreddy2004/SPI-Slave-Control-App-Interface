# SPI Top Architecture
![SPI Top Architecture](https://raw.githubusercontent.com/saipavankumarreddy2004/SPI-Slave-Control-App-Interface/main/docs/spi_top_architecture.jpeg)
## 1. Project Overview

The SPI Slave Controller is designed using Verilog HDL and integrated with an AMBA APB (Advanced Peripheral Bus) interface.

The architecture consists of four major functional blocks that work together to perform SPI communication, data transmission, data reception, and control operations.

## 2. Main Architecture Blocks

### 2.1 APB Slave Interface

The APB Slave Interface acts as the communication bridge between the APB master and the SPI controller.

**Inputs:**
- PCLK
- PRESET_n
- PADDR
- PWRITE
- PSEL_i
- PENABLE
- PWDATA
- SS_i
- MISO data
- Receive data

**Outputs:**
- PRDATA
- PREADY_o
- PSLVERR_o
- CPOL_o
- CPHA_o
- LSBFE_o
- SPPR_o
- SPR_o
- SPI interrupt request
- Send data
- MOSI data

**Function:**

It handles APB read and write operations and transfers configuration and data information to the SPI controller.

### 2.2 Baud Rate Generator

The Baud Rate Generator generates the serial clock required for SPI communication.

**Inputs:**
- PCLK
- PRESET_n
- SPI Mode
- SPPR_i
- SPR_i
- CPOL_i
- CPHA_i
- SPI Wait Control
- SS_i

**Outputs:**
- SCLK_o
- MOSI send clock
- MISO receive clock
- Baud Rate Divisor

**Function:**

It generates the required SPI clock timing based on the baud rate configuration and SPI mode settings.

### 2.3 Shift Register

The Shift Register handles serial data transmission and reception.

**Inputs:**
- PCLK
- PRESET_n
- Send data
- MOSI data
- MISO data
- CPOL
- CPHA
- LSBFE
- Serial clock signals

**Outputs:**
- MOSI_o
- Data_MISO_o
- Receive_Data_o

**Function:**

It shifts data bit by bit during SPI communication. It supports transmitting data through MOSI and receiving data through MISO.

### 2.4 SPI Slave Control Select

This module manages the SPI slave control and selection operations.

**Inputs:**
- PCLK
- PRESET_n
- MSTR_i
- SPISWAI_i
- SPI_MODE_i
- Send_Data_i
- BaudRateDivisor_i

**Outputs:**
- Receive_Data_o
- SS_o
- TIP_o

**Function:**

It manages slave selection, transfer control, and communication status during SPI operations.

## 3. Communication Signals

| Signal | Description |
|---|---|
| PCLK | APB system clock |
| PRESET_n | Active-low reset |
| MOSI | Master Out Slave In |
| MISO | Master In Slave Out |
| SCLK | SPI serial clock |
| SS | Slave Select |
| CPOL | Clock Polarity |
| CPHA | Clock Phase |
| PSEL | APB Select |
| PENABLE | APB Enable |
| PWRITE | APB Write Control |
| PWDATA | APB Write Data |
| PRDATA | APB Read Data |

## 4. Working Principle

1. The APB master communicates with the APB Slave Interface.
2. The APB interface receives configuration and data information.
3. The Baud Rate Generator produces the required SPI clock signals.
4. The SPI Slave Control Select module manages slave selection and transfer control.
5. The Shift Register performs serial data transmission and reception.
6. MOSI and MISO signals are used for SPI data communication.
7. Received data is transferred back through the APB interface.

## 5. Technologies Used

- Verilog HDL
- AMBA APB Protocol
- SPI Protocol
- ModelSim Simulation
- Digital Logic Design

## 6. Project Objective

To design and implement an SPI Slave Controller integrated with an APB interface using Verilog HDL, enabling efficient serial communication through configurable clock generation, slave selection, and serial data transfer.

## 7. Simulation and Verification

The design includes individual Verilog testbenches for functional verification of the implemented modules.

Simulation is performed using ModelSim to verify module operation and communication signals. nn
