# Estructura del Proyecto

```
MoniAux/
├── include/
│   ├── mainConfig.h
│   ├── secret.h
│   ├── input.h
│   ├── display.h
│   ├── wifi_ota.h
│   ├── serial_comm.h
│   ├── credentials.h
│   ├── globals.h
├── src/
│   ├── main.cpp
│   ├── display.cpp
│   ├── wifi_ota.cpp
│   ├── serial_comm.cpp
│   ├── input.cpp
│   ├── credentials.cpp
│   ├── globals.cpp
├── platformio.ini
└── README.md
```

Cada módulo está separado por responsabilidad: entrada, salida, comunicación, conectividad y configuración.