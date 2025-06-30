# Despliegue del sistema

## Requisitos

- Placa ESP32-S3
- Pantalla ST7735 128x128
- Keypad 3x4
- Encoder rotativo
- Arduino IDE o PlatformIO

## Pasos

1. Configurar `include/secret.h` o `credentials.cpp` con SSID y password
2. Compilar con PlatformIO o Arduino
3. Cargar el firmware
4. Conectar por USB y abrir el monitor Serial
5. Verificar mensajes de inicio y enviar comandos

> [!NOTE]
> Si desea o no usar OTA recuerde configurar y activar esta opción en el archivo `platformio.ini`.  