Meteora 

Sistema meteorológico basado en ESP32 que lee datos de sensores, los envía a una computadora y los guarda en una base de datos MySQL.

Proyecto escolar individual, presentado en una expo técnica.

¿Cómo funciona?
[Sensores] → [ESP32 (C++)] → [Python en la PC] → [MySQL]
La ESP32 lee los valores de los sensores (programada en C++).
Los datos viajan a la computadora, donde un script en Python los recibe.
Python guarda cada lectura en una base de datos MySQL, con fecha y hora.
Python también consulta una API meteorológica para tener datos de referencia.
Tecnologías
Parte	Tecnología
Microcontrolador	ESP32
Firmware	C++
Procesamiento	Python
Base de datos	MySQL
Datos externos	API meteorológica
Sensores
<!-- Completá con los que usaste. Ejemplo: -->
[SENSOR 1] — mide [temperatura / humedad / presión / etc.]
[SENSOR 2] — mide [...]
Estructura del repositorio
<!-- Ajustá a los nombres reales de tus carpetas y archivos -->
meteora/
├── firmware/      # Código C++ de la ESP32
├── python/        # Scripts que reciben y guardan los datos
├── database/      # Script SQL con la estructura de las tablas
└── README.md
Cómo usarlo
Requisitos
Placa ESP32 y los sensores conectados
Arduino IDE o PlatformIO
Python 3
MySQL
Pasos
Base de datos: importá el script SQL de database/ en tu servidor MySQL.
Firmware: abrí el código de firmware/, configurá tu red y subilo a la ESP32.
Python: instalá las dependencias y configurá tus credenciales de MySQL y de la API.
bash
pip install -r requirements.txt
python main.py
Los datos de los sensores empiezan a guardarse en la base de datos.


Conexiones
<!-- Opcional: tabla de pines -->
Sensor	Pin de la ESP32
[SENSOR 1]	[GPIO ?]
[SENSOR 2]	[GPIO ?]
