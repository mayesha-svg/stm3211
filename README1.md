# Milestone 2 – Digital Input and Serial Telemetry

## Objective
To implement GPIO digital input and USART2 serial communication using bare-metal CMSIS programming on the STM32 Nucleo-F446RE.

## Hardware
- STM32 Nucleo-F446RE
- USB cable
- On-board B1 push-button

## Software
- Keil µVision 5
- STM32F4xx_DFP version 2.17.1
- CMSIS
- PuTTY

## GPIO Configuration
- PC13: Push-button input with internal pull-up
- PA2: USART2 transmitter (AF7)
- PA3: USART2 receiver (AF7)

## USART2 Configuration
- Clock frequency: 16 MHz
- Baud rate: 9600 bps
- Data bits: 8
- Stop bits: 1
- Parity: None
- Flow control: None
- BRR: 0x0683

## Expected Result
The system transmits a startup message to PuTTY. Each detected push-button press generates the message "EVENT: Button Pressed!".

## Demonstration Video
https://youtube.com/shorts/ljyKV9SdGSc?feature=share

-MAYESHA MUSTAFA ESHIKA (A21EB3011)