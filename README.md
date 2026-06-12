# STM32CppDrivers
Modern C++ drivers and peripheral abstractions for STM32 microcontrollers with a focus on clean architecture, type safety, and reusable embedded software components.
# STM32CppDrivers

Modern C++ drivers for STM32 microcontrollers.

A collection of reusable, type-safe, and modular peripheral drivers designed for embedded systems development using modern C++.

---

## Features

- Modern C++17/C++20 design
- Type-safe peripheral interfaces
- Hardware abstraction layer (HAL)
- Modular architecture
- Lightweight and efficient
- Easy integration into existing projects
- Suitable for bare-metal and RTOS-based applications

---

## Supported Peripherals

### Communication
- [ ] UART
- [ ] SPI
- [ ] I2C
- [ ] CAN
- [ ] USB

### Timers
- [ ] Basic Timers
- [ ] General Purpose Timers
- [ ] PWM Generation
- [ ] Input Capture
- [ ] Encoder Interface

### Analog
- [ ] ADC
- [ ] DAC

### Digital I/O
- [ ] GPIO
- [ ] EXTI Interrupts

### System
- [ ] DMA
- [ ] RTC
- [ ] Watchdog
- [ ] Clock Configuration

---

## Supported Devices

Current target devices:

- STM32F1 Series
- STM32F4 Series
- STM32G4 Series

Future support:

- STM32H7 Series
- STM32U5 Series
- STM32L4 Series

---

## Project Structure

```text
STM32CppDrivers/
│
├── drivers/
│   ├── gpio/
│   ├── uart/
│   ├── spi/
│   ├── i2c/
│   ├── adc/
│   └── timer/
│
├── core/
│   ├── cmsis/
│   └── startup/
│
├── examples/
│   ├── gpio_blink/
│   ├── uart_echo/
│   └── pwm_generation/
│
├── tests/
│
├── docs/
│
└── README.md
```

---

## Design Goals

This project aims to:

- Eliminate repetitive boilerplate code
- Provide clean and maintainable APIs
- Encourage object-oriented embedded development
- Leverage modern C++ features without sacrificing performance
- Support scalable embedded software architectures

---

## Example

### GPIO Output

```cpp
#include "gpio/GpioOutput.hpp"

int main()
{
    GpioOutput led(GPIOC, 13);

    while(true)
    {
        led.toggle();
    }
}
```

### UART Transmission

```cpp
#include "uart/Uart.hpp"

int main()
{
    Uart uart(USART1, 115200);

    uart.write("Hello STM32!\r\n");

    while(true)
    {
    }
}
```

---

## Requirements

- STM32 Microcontroller
- ARM GCC Toolchain
- CMake 3.20+
- C++20 Compatible Compiler

Recommended:

- STM32CubeMX
- STM32CubeProgrammer
- VS Code
- Qt Creator

---

## Build

```bash
mkdir build
cd build

cmake ..
cmake --build .
```

---

## Documentation

Documentation is located in the `docs/` directory.

Future documentation will include:

- Driver architecture
- Coding standards
- Porting guide
- Examples
- API reference

---

## Contributing

Contributions are welcome.

If you would like to:

- Add new drivers
- Improve existing drivers
- Report bugs
- Suggest enhancements

Please open an issue or submit a pull request.

---

## Coding Style

- C++20
- RAII where applicable
- No dynamic memory allocation in drivers
- Strong type safety
- MISRA-inspired practices
- Consistent naming conventions

---

## Roadmap

### Version 1.0
- GPIO
- UART
- SPI
- I2C
- Timers

### Version 2.0
- ADC
- DAC
- DMA
- CAN

### Version 3.0
- USB
- Ethernet
- RTOS Integration

---

## License

This project is licensed under the MIT License.

---

## Author

Ravi Kumar

Embedded Systems Engineer

Focused on:
- STM32 Development
- Modern Embedded C++
- Robotics
- Motion Control
- Industrial Automation
