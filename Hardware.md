# Hardware

## Pines de pantalla TFT (SPI2 en ESP32-S3)

```cpp
#define TFT_SCLK 6   // Clock SPI - SCL
#define TFT_MOSI 4   // MOSI SPI - SDA
#define TFT_MISO -1  // No se usa
#define TFT_CS   7   // Chip Select
#define TFT_DC   2   // Data/Command
#define TFT_RST  3   // Reset
```

| Pin  | GPIO | Descripción             |
|------|------|--------------------------|
| SCLK | 6    | Clock SPI (SCL)         |
| MOSI | 4    | Data SPI (SDA)          |
| MISO | -1   | No se usa               |
| CS   | 7    | Chip Select             |
| DC   | 2    | Data/Command            |
| RST  | 3    | Reset                   |
| VCC  | 3V3  | Alimentación            |
| GND  | GND  | Tierra                  |
| BLK  | 3V3  | Iluminación de pantalla |

## Teclado 3x4 (matricial)

```cpp
byte rowPins[ROWS] = { 10, 11, 12 };
byte colPins[COLS] = { 13, 14, 15, 16 };
```

```cpp
char keys[ROWS][COLS] = {
    { '1','2','3','4' },
    { '5','6','7','8' },
    { '9','A','B','C' }
};
```

Distribución física:  

<img src="https://github.com/JGomezC145/MoniAux/blob/main/resources/01.png" alt="Botones" width="350px">

Con sus debidos comandos:\
<img src="https://github.com/JGomezC145/MoniAux/blob/main/resources/02.png" alt="Comandos" width="380px">


Si desea crear esta botonera por su propia cuenta, puede usar este esquemático para guiarse:\
<img src="https://github.com/JGomezC145/MoniAux/blob/main/resources/03.jpg" alt="Comandos" width="450px">


## Encoder rotativo

```cpp
constexpr gpio_num_t ENC_A = GPIO_NUM_18;
constexpr gpio_num_t ENC_B = GPIO_NUM_17;
constexpr gpio_num_t ENC_SW= GPIO_NUM_9;
```

| Pin | GPIO | Descripción                   |
|-----|------|-------------------------------|
| CLK | 18   | Entrada A del encoder         |
| DT  | 17   | Entrada B del encoder         |
| SW  | 9    | Pulsador del encoder          |
| VCC | 3V3  | Alimentación del encoder      |
| GND | GND  | Tierra del encoder            |