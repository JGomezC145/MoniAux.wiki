# MoniAux

MoniAux es un sistema embebido basado en ESP32-S3 diseñado como una plataforma de monitoreo y control con pantalla TFT, teclado matricial, encoder rotativo y conectividad WiFi. Permite interacción mediante comandos Serial, sincronización horaria automática y actualizaciones de firmware por OTA.

Este repositorio contiene el firmware principal del dispositivo.

> [!WARNING]
> Este proyecto requiere la aplicación MoniAuxServer para su funcionalidad completa: sincronización de títulos, estados personalizados, procesamiento de entradas, etc. Repositorio del servidor: [MoniAuxServer](https://github.com/JGomezC145/MoniAuxServer)

## Características clave

- Pantalla TFT (128x128) con interfaz SPI
- Entrada por teclado 3x4 y encoder rotativo
- Indicadores de estado (WiFi y Serial)
- Control de color RGB desde comandos
- Conexión WiFi con reconexión automática
- Actualizaciones OTA con progreso visual
- Comunicación bidireccional por Serial

## Requisitos básicos

- ESP32-S3
- Pantalla ST7735
- Keypad 3x4
- Encoder rotativo con pulsador
- Arduino IDE o PlatformIO
