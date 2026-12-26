# Parche de traducción al castellano de *The Sanatorium of Romance 2: GREEN* (MSX2)

> [!WARNING]
> **Advertencia de contenido (+18 / NSFW)**
> Este repositorio contiene los archivos de traducción para *The Sanatorium of Romance 2: GREEN*, una obra original que incluye escenas gráficas de contenido sexual explícito. Al aplicar este parche, los textos traducidos reflejarán fielmente dicha temática adulta.

Traducción no oficial completa al castellano del juego *The Sanatorium of Romance 2: GREEN* (Momonoki House, 1991) de MSX2, que salió en formato disquete de doble densidad (720 KB) como disco B del número especial de la revista *Peach Up*, con el título *Peach Up Soushuuhen II (Warai)*. Dicho juego es un *Adventure Game*, tal como se definía en la época, con escenas bastante subidas de tono, tal como era habitual en los juegos de esta revista. Este juego es muy sencillo de jugar, solo hay que ir dando a las opciones y avanzar en la historia. Se trata de la secuela de *The Sanatorium of Romance*. En este caso tenemos dos protagonistas hospitalizados en el sanatorio, Mia y Ryo, y se enfoca en los intentos de este por entablar una relación amorosa con Mia, pero esta guarda un secreto...

El repositorio **no incluye el juego**: solo el parche IPS que convierte el juego al idioma castellano, con instrucciones para aplicarlo.
## Portada original
| |
|---|
| ![Portada original](images/cover.jpg) | 
| Portada original de *Peach Up Soushuuhen II (Warai)* | 


## Capturas
| | |
|---|---|
| ![Mia](images/captura1.png) | ![Ryo](images/captura2.png) |
| Mia | Ryo |

## Qué necesitas

El juego correspondiente en formato DSK, exactamente este:

| | Valor |
| --- | --- |
| Nombre habitual | `Peach Up Special 2 - Disk 2.dsk` |
| Tamaño | 737 280 bytes |
| CRC32 | `96ebfb74` |
| MD5 | `92a23b59c693f93b2bcf24c4ff3b5138` |
| SHA-1 | `98de913837eefe9fee84da4ff0368092349290f8` |

El parche es [`releases/SOR2_ES_v1.0.ips`](releases/SOR2_ES_v1.0.ips), también disponible en la página de la release v1.0.


## Cómo aplicar el parche

**Con Floating IPS o Lunar IPS** (Windows): «Apply Patch», elige el `.ips` y después el DSK en japonés. Trabaja sobre una copia, porque Lunar IPS modifica el fichero elegido.


El resultado debe ser este:

| | Valor |
| --- | --- |
| Tamaño | 737 280 bytes |
| CRC32 | `8ee5b3f1` |
| MD5 | `6a74e887f79f15fdc3a3888cf06cb5c5` |
| SHA-1 | `8e79a0b08812706f93979cf725b44edaf44c5213` |

## Qué hay en el repositorio

- `releases/SOR2_ES_v1.0.ips`: el parche.
- `docs/`: notas técnicas y otros datos.

**No se incluyen ni el disquete original ni el traducido.**

## Pruebas

Partida completa terminada por randamhajile en el ordenador MSX2 japonés Sony HB-F500 con fmpac (emulador openMSX).

## Créditos

* **Juego original:** サナトリウム・オブ・ロマンス 2 GREEN (The Sanatorium of Romance 2: GREEN), Momonoki House, 1991.
* **Traducción inicial e ingeniería inversa:** Claude.
* **Traducción final, revisión y edición:** randamhajile.
* **Imagen de carátula:** Desgalitxat MSX (2007). *MSX Collection Covers* [DVD-ROM].
* **Licencia:** Este es un proyecto de traducción realizado por fans sin ánimo de lucro. No se distribuye ningún archivo original del juego; para aplicar el parche es necesario disponer de una copia legítima del mismo.
