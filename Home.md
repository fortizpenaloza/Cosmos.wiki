Welcome to the IoT-Uca wiki!


## **Cómo configurar al IDE de Arduino para levantar Cosa como Core y adoptar ThingSpeak como library.**
***


Tenemos que reemplazar el Core de arduino con Cosa.
Hay que añadir ThinkSpeak como librería de Arduino.


### En mi PC la carpeta Libraries de Arduino está en el home; pero la carpeta con todo lo demás está en /Escritorio/Arduino ###


1) Clonar Cosa con Git (está en /Escritorio/Cosa_RepoLocal)

2) Clonar Cosa_ThingSpeak con Git (está en /Escritorio/ThingSpeak_RL)


3) Crear un directorio en /Arduino/libraries -> /hardware -> /Cosa (comando 'mkdir')

4) Dentro crear un link simbólico a donde está el repo local de Cosa => "ln -s ~/Escritorio/IOT-UCA/Cosa_RepoLocal/Cosa avr" (el link 'avr' lo usa el IDE de Arduino para levantar lo que sería el CORE)

5) Dentro de /Arduino/libraries crear un link simbólico al repo local de ThingSpeak "ln -s ~/Escritorio/IOT-UCA/ThingSpeak_RL/Cosa-ThingSpeak thingSpeak"

6) Abrir el Arduino de nuevo y fijase que en 'Archivo-Ejemplos' aparezcan los 3 de ThingSpeak; también fijarse que en Herramientas-Placa aparezcan las de Cosa.

[Cómo condigurar Git en Linux](https://github.com/iot-uca/IoT/wiki/Git-en-Linux)
