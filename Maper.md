# Maper
**¿Como usar el maper?**
* El maper es una herramienta complementaria que nos puede servir para identificar aquellos carácteres que no correspondan 
con nuestra distribución de teclado.

1. Cargamos el scketch **maper.ino**
2. Abrimos la consola serial y escribimos por consola aquellos carácteres no coincidentes, esta nos devolverá la posición correspondiente en el array **_asciimap**.
3. ahora abrimos el archivo del idioma correspondiente: **es_es.h** en la ruta:
* **C:\Users\usuario\Documents\Arduino\libraries\Arduino_keyboard_LBDL\src**
* Y buscamos la posición en la cual debería coincidir, ejemplo:
* **0x2e,             // ¡      [173]  posicion 173**
4. Ahora abrimos el scketch **map_esp_es.ino**
* Y añadimnos la sustitución del carácter del siguiente modo:
* por ejemplo para el carácter **¡** la consola serial en el maper nos devolvió el 161 pero debería de estar en el 173.
*     case 161: // ¡
*      in=173;
De este modo se realizxará la sustitución correspondiente.