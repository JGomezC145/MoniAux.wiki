# Comandos por Serial

Estos comandos permiten interactuar con MoniAux desde una consola Serial o desde la aplicación MoniAuxServer.

> [!IMPORTANT]
> Para comunicarse por serial al dispositivo debe usar una velocidad de 115200 baudios.

> Los comandos de prueba (`UpdatePropsTitle`, etc.) están en desarrollo.

## Comandos principales

- `comm:scan`  
  Escanea redes WiFi disponibles

- `comm:conwf <SSID>;<PASS>`  
  Conecta a red WiFi

- `comm:diswf`  
  Desconecta del WiFi actual

- `comm:wfstat`  
  Muestra información de red

- `comm:restart`  
  Reinicia el dispositivo

- `comm:clearScreen`  
  Limpia la pantalla

- `comm:setRGB:R,G,B[,bright]`  
  Cambia color y brillo del LED RGB

- `comm:forceUpdateTime`  
  Fuerza actualización NTP

- `settime:HH:MM`  
  Establece hora manualmente

## Comandos especiales (en prueba)

- `UpdatePropsTitle:<texto>`
- `UpdatePropsArtist:<texto>`
- `UpdateState:<Playing|Paused|Stopped>`
- `imhere`