# STM32 Digital Logic Analyzer

Electrical Engineering Capstone Project – A digital logic analyzer based on the **STM32F446RE** microcontroller.

## Repository Structure
* **`Firmware/`** – Embedded firmware code (STM32CubeIDE project).
* **`host-gui/`** – PC host software (Python), including the dependencies file (`requirements.txt`).
* **`Hardware/`** – KiCad files (electrical schematics and PCB layout).
* **`Docs/`** – Project documentation and reports.

## Development Environments
* **Firmware:** STM32CubeIDE
* **Host GUI:** Python 3.x
* **Hardware:** KiCad

## Build & Run Instructions
*To be updated as development progresses.*
* **Firmware:** Import the project inside `Firmware/` into STM32CubeIDE, build, and flash to the STM32F446RE board.
* **Host GUI:** Install the required dependencies using:
  ```bash
  pip install -r host-gui/requirements.txt
