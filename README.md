# Digimon Adventure (PSP) — Traducción al español

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/psp/digimon-adventure)**.

Traducción al **español de España** de *Digimon Adventure* (デジモンアドベンチャー, PSP, Namco Bandai
Games, 2013), el juego que repasa la primera serie de anime de Digimon —de la llegada a la Isla File a
la batalla final contra Apocalymon—, con episodios extra protagonizados por héroes de otras
temporadas. Nunca salió de Japón.

La traducción está hecha **directamente desde el japonés** y se reparte como **parche**: no incluye
el juego. Necesitas tu propia copia para aplicarlo.

## Estado

Última versión: **[v1.1](../../releases/tag/v1.1)**.

| Parte | Estado |
|---|---|
| Guion de todos los episodios (historia, episodios secundarios, Mazmorra Digital y héroes invitados) | **14.026 cuadros de diálogo traducidos** (100 %) |
| Enciclopedia Digimon, técnicas, DigiPiezas, objetos, materiales, resúmenes de episodio, ayudas | **2.548 textos del ejecutable traducidos** (100 %) |
| Menús | **278 textos** de menú traducidos (100 %) |
| Texto dentro de imágenes | **45 imágenes**: cabeceras de pantalla, botones del anillo de combate, avisos de combo y de vínculo, aviso legal y las capturas de los tutoriales |
| Caracteres españoles | **á é í ó ú ü ñ Á É Í Ó Ú Ü Ñ ¡ ¿ « »** añadidos a la fuente del juego |
| Texto proporcional | Sí: cada letra ocupa su anchura real, sin cortes a mitad de palabra |
| Instalación de datos | Funciona: los datos de instalación se generan cifrados a partir del juego traducido |
| Vídeos | 69 subtítulos en 16 vídeos. Se conserva el audio japonés. |
| Revisión durante una partida | **Parcial**: episodios 1 y 2 completos (ver abajo) |

El logotipo, el copyright y los vídeos se quedan como en el original. Los nombres siguen la forma
japonesa (Taichi, Yamato, Koushiro, Jou…; Piyomon, Tailmon, Vamdemon…) para que coincidan con las
voces japonesas del juego.

### Comprobaciones y trabajo pendiente

La traducción la han hecho y revisado por partes varios agentes de IA, con una biblia de términos
común, una revisión editorial independiente cotejada con el japonés (unas 500 correcciones
registradas) y comprobaciones automáticas (caracteres disponibles en la fuente, ancho de cada línea
en píxeles con las medidas reales del juego, número de líneas, límites de bytes). **No ha tenido una
revisión humana independiente.**

Se ha comprobado en emulador (PPSSPP) con la imagen exacta que genera este parche:

- Arranque, menú del título, partida nueva y el **episodio 1 completo** y el **episodio 2 completo**
  (con sus dos ramas de elección), además del comienzo del episodio 3 y de un episodio secundario.
- Diálogos y opciones de elección (unos 400 cuadros vistos en pantalla en la última ronda), nombres de
  hablante, tutoriales, combates (anillo de órdenes, técnicas, objetos, defender, huir, resultados,
  subida de nivel, derrota), menú principal y todos sus submenús, Biblioteca (enciclopedia, historia,
  vídeos, tutoriales) y Sistema.
- Guardar y cargar partida, título de la partida guardada en castellano, e **instalación de datos**:
  los datos instalados son los del juego traducido y el juego los lee.
- Siete rondas de pruebas en emulador en las versiones anteriores. Las pruebas de vídeo de la 1.1 se detallan en los cambios.

**No se ha jugado de principio a fin** ni se ha probado aún en una PSP o PS Vita reales (la v1.0.1
corrige un cuelgue en PS Vita con Adrenaline, reproducido y comprobado en emulador). Del episodio 3 en adelante
el guion se ha revisado con herramientas y lectura, no en pantalla.

Limitaciones conocidas:

- El texto más pequeño (botones del título, avisos de DigiPieza obtenida, barra de ayuda) se lee bien,
  pero con algún hueco irregular entre letras por el redondeo a píxeles del motor.
- En la lista de episodios, la etiqueta «NEW» tapa el final de los títulos largos hasta que juegas el
  episodio (en la confirmación y en la biblioteca se ven enteros).
- Dos botones gráficos del anillo de combate van abreviados por espacio: «Plan» (Estrategia) y
  «Digievo.».
- Algunas etiquetas emergentes de combate (por ejemplo «Emboscada» o «Sexto sentido») no se han visto
  en pantalla durante las pruebas.
- La canción de apertura y los rótulos de las evoluciones y créditos siguen en japonés. Si encuentras una errata, un texto cortado o algo que no funciona, abre una
[incidencia](../../issues).

## Cómo aplicar el parche

1. Descarga el parche `.xdelta` de la sección **[Releases](../../releases)**.
2. Consigue tu copia del juego: **ISO japonesa** (NPJH-50686).
3. **Comprueba que tu copia es la correcta** antes de nada:

   | | |
   |---|---|
   | Archivo | `Digimon Adventure (Japan).iso` |
   | Tamaño | 1.673.494.528 bytes |
   | MD5 | `eba82c117b27857aba96f3de3c6a4975` |
   | SHA-256 | `fa9e15ba2699efd66cde7a7eea7327cca52e9c5ebb8993c9d58df4932073cb15` |

   ```bash
   md5sum "Digimon Adventure (Japan).iso"                    # Linux
   md5 "Digimon Adventure (Japan).iso"                       # macOS
   CertUtil -hashfile "Digimon Adventure (Japan).iso" MD5    # Windows
   ```

   Si no coincide, el parche fallará o dará un resultado corrupto.
4. Aplica el parche con una de estas herramientas:
   - **Windows**: [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases) o xdeltaUI.
   - **Linux / macOS**: `xdelta3 -d -s "Digimon Adventure (Japan).iso" parche.xdelta "Digimon Adventure (ES).iso"`
5. Comprueba que la ISO resultante mide **1.676.613.632 bytes** y tiene MD5 **`cf057bcf28df618b779730ae46f13e63`**.
6. Juega en **PPSSPP** (versión reciente), en una **PSP con firmware personalizado** o en **PS Vita con
   Adrenaline**. El parche lleva el ejecutable sin cifrar, como es habitual en las traducciones de PSP.

### Notas importantes

- **Datos de instalación:** la traducción usa su propia carpeta de instalación, así que los datos que
  instalaras con el juego japonés no se usan (puedes borrarlos). Si quieres instalar, hazlo desde la
  opción «Instalar datos» del juego traducido. Las partidas guardadas sí sirven.

## Cambios

### v1.1 — Subtítulos de vídeo

Se añaden 69 subtítulos en castellano a 16 vídeos. El juego los dibuja al reproducirlos y conserva la imagen y el audio japoneses. La canción de apertura, los rótulos de las evoluciones y los créditos originales se mantienen.

Se ha comprobado el dibujo de los 69 subtítulos en una prueba dirigida y se han reproducido tres de los vídeos en PPSSPP. Falta comprobar los demás en contexto y probar en PSP y PS Vita.

### v1.0.1 — 17 de octubre de 2026

- Corregida la pantalla negra tras los logos en PS Vita con Adrenaline (y en cualquier consola que
  cargue el juego en otra dirección de memoria, por ejemplo con plugins): unos saltos nuevos del motor
  de texto tenían la dirección fija. Si tienes la v1.0, aplica el parche nuevo sobre la ISO japonesa
  original.

### v1.0 — 16 de octubre de 2026

- Primera versión: traducción completa del texto del juego desde el japonés, imágenes con texto de
  menús, combate y tutoriales, y fuente con caracteres españoles y texto proporcional.

## Créditos

- Tiempos y referencia inglesa de los vídeos a partir de [los subtítulos de zlotny](https://github.com/zlotny/traduccion-castellano-digimon-adventure/tree/main/videos/subs). Redacción adaptada al guion de esta edición.
- Fuente de los subtítulos de vídeo, Liberation Sans Bold (SIL OFL).
- Traducción, revisión, herramientas y parche: johanderohan, con ayuda de IA.
- Cifrado de los datos de instalación con la biblioteca `libkirk` incluida en
  [PPSSPP](https://www.ppsspp.org/), emulador usado también para la depuración y las pruebas.
- Tipografías de los rótulos gráficos: Fira Sans, Noto Sans y Open Sans (licencia SIL OFL) y DejaVu Sans; el resto del texto usa la fuente del propio juego.

## Aviso

Este proyecto es una traducción hecha por afición, sin ánimo de lucro y sin relación alguna con
Bandai Namco Entertainment, Toei Animation ni Sony. Aquí no se distribuye el juego ni ninguna parte
de él: solo un parche que modifica una copia que ya tengas.

Si eres el titular de los derechos y quieres que retire esto, abre una incidencia y lo hago.
