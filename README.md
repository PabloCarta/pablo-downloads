# PABLO · Descargas oficiales

Aquí se publican los paquetes de **PABLO Launcher** para Windows, Linux y macOS,
y los archivos de **PABLO Creativo** que el launcher descarga por separado.

## Descargar y jugar

Abre [Releases](https://github.com/PabloCarta/pablo-downloads/releases) y elige
el paquete de tu sistema en la versión del launcher que quieras instalar.
Descomprime el ZIP completo en Windows o macOS; en Linux puedes usar AppImage
(con permiso de ejecución) o el paquete tar.gz.

1. Abre PABLO Launcher.
2. En Inicio, pulsa **Descargar creativo**.
3. La sección Descargas muestra el progreso real y permite pausar o reanudar.
4. Cuando estén todos los archivos descargados y verificados, pulsa **Jugar en solitario**.
5. Entra en tu isla. Las construcciones se guardan en tu ordenador.

El archivo `.pablogame` de las releases del creativo lo utiliza el launcher.
No se abre directamente con doble clic. La primera descarga requiere Internet;
las partidas individuales posteriores pueden utilizar el juego ya instalado sin conexión.

## Primera fase: una isla para un jugador

PABLO Creativo es un prototipo 3D original con personaje, cámara en tercera persona,
movimiento, salto, vuelo y construcción de paredes, suelos y rampas. Esta fase es
individual. Los grupos de Discord y el futuro multijugador son funciones distintas;
la existencia de una cuenta o grupo no implica que haya un servidor de partidas activo.

| Acción | Control |
| --- | --- |
| Moverse y mirar | WASD y ratón |
| Saltar / correr | Espacio / Mayúsculas |
| Activar vuelo | F |
| Subir / bajar en vuelo | Espacio / Control |
| Pared / suelo / rampa | 1 / 2 / 3 |
| Girar / cambiar material | R / M |
| Colocar / retirar pieza | Clic izquierdo / clic derecho |
| Pausar | Esc |

## Compatibilidad y estado

El launcher se distribuye para Windows x64, Linux x64, macOS Apple Silicon y macOS
Intel. Los paquetes de macOS requieren macOS 13 o posterior. El creativo necesita
WebGL 2 y aceleración gráfica. Consulta las notas de cada release para conocer
las comprobaciones realizadas y las limitaciones de esa versión.

Son compilaciones preliminares. Windows no tiene certificado de editor; macOS
utiliza firma de desarrollo ad hoc, sin Developer ID ni notarización de Apple.

Este proyecto es independiente de Epic Games. El creativo utiliza código y
recursos propios; no contiene los archivos, el motor, los mapas o los personajes
de Fortnite. La integración de Fortnite y sus servicios sigue siendo una tarea
separada del prototipo aquí distribuido.

## Código y licencias

El código de desarrollo se mantiene en un repositorio privado. Este repositorio
contiene documentación, licencias y versiones empaquetadas para descargar.
Los archivos automáticos **Source code** que GitHub añade a Releases sólo
corresponden a los documentos de este repositorio de distribución.

El código propio se distribuye como software propietario según [LICENSE](LICENSE).
Los componentes de terceros conservan sus licencias en
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) y en los avisos de cada paquete.
Publicar una descarga no concede permiso para modificar este repositorio ni para
redistribuir versiones modificadas del código propio.

El propietario publica las actualizaciones. No se incluyen credenciales de GitHub
ni de Discord en los archivos de distribución. Las sumas SHA-256 acompañan a cada release.
