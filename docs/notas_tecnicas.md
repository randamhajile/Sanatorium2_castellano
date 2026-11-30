# Sanatorium of Romance 2: Green — Notas técnicas del parche de traducción al castellano

Notas sobre los cambios hechos al disco original (`Peach Up Special 2 - Disk 2.dsk`, MSX2, 737.280 bytes) para traducir el juego del japonés al castellano. Este documento no contiene texto del juego.

**Aviso.** El parche solo contiene diferencias respecto al disco original y hay que aplicarlo sobre una copia propia. Las direcciones y la descripción del motor se obtuvieron por ingeniería inversa y no se han contrastado con documentación oficial. No se han probado en hardware real, solo en emulador.

## 1. Estructura del disco (lo relevante)

- Sistema operativo propio ("MOMODOS"). El bloque principal del juego está en el sector 554 del disco y se carga en RAM desde 0x4000.
- Las direcciones del tipo `0xNNNN` de este documento son direcciones de RAM, salvo que se indique otra cosa.
- Los primeros 0x800 bytes de RAM desde 0x4000 se sobrescriben en tiempo de ejecución con una superposición (*overlay*) que viene de los sectores 614 a 617. La parte que acaba en 0x45FF viene del sector 616 y tiene relleno de ceros: ahí caben el cargador y las tablas nuevas.
- El guion (texto, comandos de escena y tablas) está comprimido con LZSS en 25 sectores a partir del sector físico 618. Se descomprime en la memoria de vídeo (VRAM, desde 0x1C000) y el motor lo lee de ahí por el puerto de datos del VDP.
- Fuente original: glifos de 16×12 píxeles, 2 bytes por fila, 24 bytes por glifo, en el disco a partir de 0x51000 y cargados en VRAM a partir de 0xD000. El índice de glifo es el código del texto más 76.

## 2. Cambios

### 2.1 Disco y arranque
- Se ha quitado el segundo juego del disco y la pantalla de selección: el arranque va directamente a Sanatorium of Romance 2.
- Se ha saltado el fundido del menú (parche en el programa del menú, sector 1376).

### 2.2 Fuente
- Fuente latina nueva de 8×12 píxeles, con ñ, vocales acentuadas, ¿ ¡ « » y signos. Ocupa 18 sectores en 0x51000.
- Cada celda de 16×12 contiene dos letras: la letra izquierda va en el primer byte de cada fila y la derecha en el segundo.
- Códigos de texto: 0x00 a 0x73 son letras (0x00 es el espacio). 0x23 es salto de línea, 0x24 es fin de texto y 0x25 es prefijo de comando; el resto de códigos de control del motor no se han tocado.
- Los cuatro glifos grandes del rótulo "GREEN" (G, R, E, N) se han tomado de la fuente original, estirados al doble en horizontal, y ocupan dos celdas cada uno (códigos 0x74 a 0x7B).

### 2.2 bis. Rutinas de dibujo nuevas
Código propio en 0x7A1A–0x7BFF, antes libre (ceros). Sustituye al dibujo de una celda de 16×12 por una celda con dos letras:
- Rutina central: coge la letra izquierda y la derecha, las mezcla en una celda de 16 píxeles y la dibuja. Si el código de la letra izquierda es 0x74 o mayor (glifo grande), dibuja el glifo entero sin mezclar.
- Variantes para el diálogo, la narración, el menú, las líneas centradas, los objetos-letra y los créditos.
- Cálculo de centrado propio: el ancho de una línea es el número de celdas por 16 píxeles.
- Ganchos en el motor (sustituyen un `CALL` o un `JP` por una llamada a la rutina nueva): 0x73ED (diálogo), 0x7702 (narración), 0x6FCC (menú), 0x792B, 0x7652, 0x785A (créditos), 0x6F5F (variante de menú), 0x769D (centrado), 0x75AC, 0x7643, 0x7557.
- Variante de menú: el verbo "Pensar" muestra "En mí mismo" y "Mirar" muestra "A mí mismo" (antes ambos "Yo").

### 2.3 Texto y guion
- Se ha traducido todo el guion (448 fragmentos) y se ha recompuesto con la fuente nueva.
- El castellano es más largo y el guion no cabía en la ventana fija de VRAM del motor (0x3800 bytes máx.). El guion nuevo se divide en 3 segmentos que se cargan desde el disco según la escena: una parte común (cabecera, tablas, créditos, verbos y objetos) más los datos de escena de cada segmento. Cada segmento es un flujo LZSS aparte; el primero está en el sector 618 y los demás en sectores consecutivos a partir del sector físico 14, de 25 sectores cada uno.
- Los saltos de escena apuntan a direcciones globales (segmento y desplazamiento). La rutina que carga un segmento traduce el puntero global a uno local de la ventana.
- Cargador de segmentos: código nuevo en 0x44C0–0x459D (zona libre de la superposición) con una pequeña tabla de órdenes. Se activa con ganchos en los cuatro manejadores de salto de escena (0x71F4, 0x721A, 0x7240, 0x7266), en las cuatro llamadas a la rutina de lectura de punteros (0x78DD) y en otros dos puntos (0x4F97, 0x64A0).
- El cargador guarda y restaura el estado del búfer de gráficos (0x8000–0xBFFF) y el valor de C700 al cambiar de segmento. Sin eso se corrompían los gráficos al cargar un segmento a mitad de escena.
- Variables y buffers temporales del cargador: 0x45D0–0x45E1 (fuera de 0x8000–0xBFFF).

### 2.4 Créditos
- Los créditos se dibujan en una página oculta de VRAM (página 1) y se copian a pantalla por pasos de 3 segundos. Se ha modificado:
  - Cada registro (cargo / nombre) tiene ahora su posición X centrada según la longitud del texto en castellano (tabla en 0x788C, 20 registros).
  - La rutina de borrado entre pasos (datos en 0x6852) borra ahora todo el ancho de pantalla (512 píxeles) y más alto (96 filas).
  - Hay un paso nuevo, el 12 de 13, justo antes del paso del "(C)1991 Momonoki House": una pantalla con cuatro líneas (dos créditos de traducción). Dura 6 segundos en lugar de 3.
  - Para ello se ha ampliado la tabla de pasos (movida a 0x45E2), se ha subido el contador de pasos de 12 a 13 (en 0x67FE), se ha añadido una tercera tabla de registros (0x45AD) y una pequeña rutina de espera (0x45BE).
  - El texto de esa pantalla está en la parte común del guion y se dibuja con una llamada adicional al intérprete de créditos (0x77FE) justo antes de que el motor copie la página oculta.

## 3. Qué no se ha cambiado
- Gráficos, música, efectos de sonido, lógica del juego y el resto del motor.
- Texto japonés que pueda existir fuera del guion principal: no se ha hecho una comprobación exhaustiva.

## 4. Herramientas usadas
- Scripts propios en Python (Pillow, `struct`) para descomprimir y recomprimir el guion, reconstruir el disco y verificar que el guion recomprimido se descomprime idéntico.
- Un emulador Z80 y un desensamblador escritos para este proyecto, solo para analizar el código y probar el cargador. Las pruebas gráficas se hicieron en un emulador de MSX2 externo.

## 5. Créditos del parche
- Traducción inicial e ingeniería inversa: Claude (IA).
- Traducción final, revisión y edición: randamhajile.
