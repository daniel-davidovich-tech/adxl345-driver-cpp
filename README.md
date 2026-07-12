# ADXL345 C++ Driver

A C++ embedded driver library for the [ADXL345 accelerometer](https://www.analog.com/en/products/adxl345.html).

The library provides an interface for configuring the sensor and retrieving acceleration data via SPI or I2C. It is currently implemented for STM32 MCUs but is designed to be portable to other embedded platforms.
More details about ADXL345 and its registers can be found in the official [ADXL345 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL345.pdf).

## Features

- Full configuration support for the ADXL345
- SPI and I2C communication support
- Object-oriented C++ interface
- No dynamic memory allocation
- No exceptions required
- Designed for embedded systems and resource-constrained MCUs

## Architecture

The driver is separated into a device layer and a communication layer.

The base class `ADXL345` implements the sensor functionality, including:
- device identification
- measurement configuration
- data acquisition
- sensor settings

The communication layer is implemented by derived classes:

- `ADXL345_I2C` - I²C communication
- `ADXL345_SPI` - SPI communication

These classes provide the platform-specific register access functions:
- `_ReadFrom()`
- `_WriteTo()`

Porting the driver to another platform mainly requires implementing these communication functions for the target hardware.

## Error Handling

Most public methods return a `StatusType` value.

A return value of:
- `0` indicates success
- non-zero values indicate an error condition

## Code Example for the STM32
```cpp
#include "main.h"
#include <cstring>
#include <cstdio>
#include "adxl345.hpp"

using namespace std;

extern "C" void mymain(void);
extern I2C_HandleTypeDef hi2c1;
extern UART_HandleTypeDef huart2;

ADXL345::StatusType ADXL345_Setup(ADXL345 *adxl345) {
  ADXL345::StatusType status;

  status = adxl345->CheckDeviceID();
  if (status) return status;

  status = adxl345->SetRange(ADXL345::VAL_RANGE_16G);
  if (status) return status;

  status = adxl345->SetFullRes(true);
  if (status) return status;

  status = adxl345->SetMeasure(true);
  if (status) return status;

  return ADXL345::StatusType(0);
}

void mymain(void) {
  char str[128];
  size_t len;
  float data[3];
  ADXL345_I2C mpu(&hi2c1);
  ADXL345::StatusType status = ADXL345_Setup(&mpu);
  if (status) {
    sprintf(str, "Adxl345 set up failed: %hu\r\n", (unsigned short) status);
    len = strlen(str);
    HAL_UART_Transmit(&huart2, (uint8_t*)str, len, HAL_MAX_DELAY);
  }
  else {
    sprintf(str, "Adxl345 set up successful.\r\n");
    len = strlen(str);
    HAL_UART_Transmit(&huart2, (uint8_t*)str, len, HAL_MAX_DELAY);
  }
  while (true) {
    status = mpu.GetData(data);
    if (status) {
      sprintf(str, "Adxl345 reading measurement failed: %hu\r\n", (unsigned short) status);
      len = strlen(str);
      HAL_UART_Transmit(&huart2, (uint8_t*)str, len, HAL_MAX_DELAY);
    }
    else {
      sprintf(str, "[ %6.3f | %6.3f | %6.3f ]\r\n", double(data[0]), double(data[1]), double(data[2]));
      len = strlen(str);
      HAL_UART_Transmit(&huart2, (uint8_t*)str, len, HAL_MAX_DELAY);
    }
    HAL_Delay(100);
  }
}

```
