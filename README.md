# PABLO · Descargas

## PABLO Creativo 0.4.0 — construcción y edición

Juego individual desarrollado con código y recursos propios para recrear las
mecánicas del creativo de Fortnite 17.00. Se abre directamente sin launcher ni
cuenta y funciona sin conexión después de descargar y extraer el paquete.
La réplica no requiere archivos originales. El código de desarrollo es privado.

[Notas y descargas de Creativo 0.4.0](https://github.com/PabloCarta/pablo-downloads/releases/tag/creative-v0.4.0).

| Sistema | Descarga | Inicio |
| --- | --- | --- |
| Windows x64 | [PabloCreative-0.4.0-Windows-x64.zip](https://github.com/PabloCarta/pablo-downloads/releases/download/creative-v0.4.0/PabloCreative-0.4.0-Windows-x64.zip) | Extraer todo y abrir `PABLO Creativo.exe`. |
| macOS Apple Silicon | [PabloCreative-0.4.0-macOS-arm64.zip](https://github.com/PabloCarta/pablo-downloads/releases/download/creative-v0.4.0/PabloCreative-0.4.0-macOS-arm64.zip) | Extraer y abrir `PABLO Creativo.app`. |
| macOS Intel | [PabloCreative-0.4.0-macOS-x64.zip](https://github.com/PabloCarta/pablo-downloads/releases/download/creative-v0.4.0/PabloCreative-0.4.0-macOS-x64.zip) | Extraer y abrir `PABLO Creativo.app`. |
| Linux x64 | [PabloCreative-0.4.0-Linux-x86_64.AppImage](https://github.com/PabloCarta/pablo-downloads/releases/download/creative-v0.4.0/PabloCreative-0.4.0-Linux-x86_64.AppImage) | Dar permiso de ejecución y abrir. |
| Linux x64, alternativa | [PabloCreative-0.4.0-Linux-x64.tar.gz](https://github.com/PabloCarta/pablo-downloads/releases/download/creative-v0.4.0/PabloCreative-0.4.0-Linux-x64.tar.gz) | Extraer y ejecutar `pablo-creative`. |
| Navegador de escritorio | [PabloCreative-0.4.0-Web.zip](https://github.com/PabloCarta/pablo-downloads/releases/download/creative-v0.4.0/PabloCreative-0.4.0-Web.zip) | Extraer y abrir `PABLO-Creativo/index.html`. |

### Qué cambia

Cuatro piezas, paredes en bordes, construcción continua y edición con cuadrícula.
Los huecos se atraviesan, dejan pasar disparos y se guardan. Hay confirmación,
restauración y cancelación, pico, plano/lápiz y agacharse con colisión real.
Se conservan isla exterior, armas propias, dianas, reto y copias JSON.

### Controles

| Acción | Tecla |
| --- | --- |
| Movimiento / mirada | WASD o flechas / ratón |
| Saltar / correr / agacharse | Espacio / Shift / Ctrl |
| Activar vuelo estando de pie | F |
| Subir / bajar en vuelo | Espacio / Ctrl |
| Construcción / equipo | B |
| Pared / suelo / escalera / tejado | 1 / 2 / 3 / 4 en construcción |
| Cambiar selección / equipar pico | Rueda / X |
| Colocar / disparar / pico | Clic izquierdo |
| Girar / recargar | R |
| Material / apuntar | M o clic derecho / clic derecho con arma |
| Editar / confirmar | G |
| Seleccionar casillas | Clic o arrastrar por cuadrícula |
| Restablecer edición | R o clic derecho, confirmar después |
| Reto / pausa | T / Esc |

Mantener clic construye continuamente. En pausa puedes ajustar sensibilidad,
construcción continua y confirmación de edición al soltar clic. Si falla la
captura del ratón, arrastra para mirar; Q usa arma/pico y V coloca/selecciona.

Las islas se guardan localmente; exporta un JSON antes de mover el juego o borrar
datos. Las versiones viejas no garantizan conservar los nuevos tejados/ediciones.
No se sincronizan islas entre equipos.

### Alcance de esta entrega

Todavía no equivale a todo Creative 17.00: mapa y modelos propios, tres armas con
parámetros propios, patrones de edición limitados, sin dispositivos/galerías ni
multijugador. Las paredes y suelos permiten recortes; escaleras, media anchura;
tejados, pendientes por dos esquinas contiguas. Un paso editado no tiene aún hoja
de puerta. Hay hasta 400 piezas en el claro central y materiales ilimitados.

Se comprobaron física, geometría, controles y guardado mediante pruebas;
**el renderizado y los FPS con una GPU real no se han verificado**.
Se necesita WebGL 2 y aceleración gráfica. Windows sin certificado de editor;
macOS con firma ad hoc y sin notarización. Consulta las notas de versión.

## PABLO Launcher 0.4.1 — descarga separada y creativo anterior

El launcher continúa disponible en
[PABLO Launcher 0.4.1](https://github.com/PabloCarta/pablo-downloads/releases/tag/v0.4.1)
para Windows x64, Linux x64, macOS Apple Silicon y macOS Intel.

**Launcher 0.4.1 sigue descargando Creativo 0.1.0.** Ese paquete anterior permite
explorar y construir; no incluye las mejoras visuales, las armas ni el reto
descritos arriba para 0.4.0. Para jugar a 0.4.0, utiliza una de las seis descargas
directas de esta página. La integración de esta entrega en el launcher será
una actualización posterior.

Para utilizar el creativo anterior desde el launcher:

1. Descarga y extrae el paquete completo de **PABLO Launcher 0.4.1** para tu
   sistema. En Linux también puedes usar el AppImage con permiso de ejecución.
2. Abre PABLO Launcher y, en Inicio, pulsa **Descargar creativo**.
3. La sección Descargas muestra el progreso real y permite pausar o reanudar.
4. Cuando estén todos los archivos descargados y verificados, pulsa **Jugar en
   solitario**.
5. Entra en tu isla. Las construcciones se guardan en tu ordenador.

El archivo `.pablogame` de
[Creativo 0.1.0](https://github.com/PabloCarta/pablo-downloads/releases/tag/creative-v0.1.0)
lo utiliza el launcher; no se abre directamente con doble clic. La primera
descarga requiere Internet. Las partidas individuales posteriores pueden
utilizar el juego ya instalado sin conexión.

### Controles del creativo 0.1.0 integrado en el launcher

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

El creativo individual no exige iniciar sesión. Si Discord ya está conectado
en el launcher, puede utilizar el nombre visible del perfil. Las cuentas y los
grupos de Discord son funciones distintas de una partida multijugador: tener
una cuenta o un grupo no implica que haya un servidor de partidas activo.

## Compatibilidad y firmas

El creativo necesita **WebGL 2 y aceleración gráfica**. Los paquetes de macOS
requieren **macOS 13 o posterior**. Las aplicaciones de escritorio incluyen su
propio entorno de ejecución; no necesitas instalar Node.js. Comprueba en las
notas de cada release los requisitos específicos de su versión.

Son compilaciones preliminares. Windows no dispone de certificado de editor.
Los paquetes de macOS utilizan firma de desarrollo **ad hoc**, sin Developer ID
ni notarización de Apple; esa firma no acredita la identidad del editor. El
sistema puede mostrar un aviso al abrirlos. En macOS, si el sistema bloquea la
aplicación, revisa su aviso en **Ajustes del Sistema → Privacidad y seguridad** y
utiliza **Abrir igualmente** sólo si identificas el paquete.

## Código y licencias

El código de desarrollo se mantiene en un **repositorio privado**. Este
repositorio contiene documentación, licencias y versiones empaquetadas para
descargar. Los archivos automáticos **Source code (zip)** y **Source code
(tar.gz)** que GitHub añade a Releases corresponden únicamente a los documentos
y las licencias de este repositorio de distribución: no contienen el código
fuente del juego ni del launcher y no son los paquetes que debes instalar.

El código propio se distribuye como software propietario según
[LICENSE](LICENSE). Los componentes de terceros conservan sus licencias en
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) y en los avisos de cada paquete.
Publicar una descarga no concede permiso para modificar este repositorio ni
para redistribuir versiones modificadas del código propio.

El propietario publica las actualizaciones. No se incluyen credenciales de
GitHub ni de Discord en los archivos de distribución. Las sumas SHA-256
acompañan a cada release.
