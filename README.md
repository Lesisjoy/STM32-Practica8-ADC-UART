# Practica8_ADC — Lectura ADC y Envío por UART

Proyecto STM32CubeIDE para STM32F0 Discovery. Lee una señal analógica con el ADC y envía el valor de voltaje calculado por USART1.

## Funcionamiento

1. Lee `lecturaADC` (valor crudo 0–4095) con el ADC del STM32.
2. Convierte a `voltaje` en volts (referencia 3.3 V).
3. Transmite el resultado por USART1 para monitoreo en terminal serie.

## Hardware

- Señal analógica conectada al pin ADC (configurable en CubeMX).

## Herramientas

- STM32CubeIDE
- HAL Library (STM32F0xx) — ADC, USART
- Microcontrolador: STM32F051 (Discovery board)
