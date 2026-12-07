# PABLO · Descargas

[**Descargar la última versión de PABLO Client**](https://github.com/PabloCarta/pablo-downloads/releases/latest)

## PABLO Client 0.6.2 · Fortnite 17.30

Última versión publicada del launcher. Compilación experimental para Windows x64 y macOS con Apple Silicon. El cliente histórico gestionado es Windows x64; la aplicación de Mac utiliza CrossOver/Wine para solicitar su apertura.

| Sistema | Descarga |
| --- | --- |
| Windows x64 | [PABLO Client 0.6.2 — ZIP](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.2/PabloClient-17.30-0.6.2-Windows-x64.zip) |
| macOS Apple Silicon (ARM64) | [PABLO Client 0.6.2 — ZIP](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.2/PabloClient-17.30-0.6.2-macOS-arm64.zip) |

[Notas de la versión 0.6.2](https://github.com/PabloCarta/pablo-downloads/releases/tag/client-v0.6.2).

### Instalación

Extrae el ZIP completo y abre PABLO Client. El programa gestiona una copia local del cliente histórico y verifica su coincidencia con un catálogo comunitario. Utiliza únicamente archivos de procedencia legítima que tengas autorización para usar. Los archivos del juego no forman parte del paquete de distribución.

En macOS se necesita CrossOver o Wine instalado por separado. La preparación del entorno no garantiza que Fortnite funcione: se ha observado un error HTTP 403 al solicitar el módulo Wine64 de Easy Anti-Cheat. El acceso al lobby, las partidas y el modo Creativo históricos no están validados. PABLO no sustituye los controles de seguridad del juego.

### SHA-256 de los ZIP publicados

- Windows: `51167f44b797455ff499d2fca315fb9bed725f41ff27693273fdd2ae29a3ab6d`
- macOS ARM64: `9ada896a9fed28b56eb706fb94d72624f052fbdc92e4c2fea55ce603e58dc486`

## Versiones anteriores · Linux y Mac Intel

La última versión publicada para estas plataformas es **PABLO Launcher 0.4.2**, destinada al juego propio de la generación anterior, no al cliente histórico 17.30.

| Sistema | Descarga del launcher anterior |
| --- | --- |
| Linux x64 | [AppImage](https://github.com/PabloCarta/pablo-downloads/releases/download/v0.4.2/PabloLauncher-0.4.2-Linux-x86_64.AppImage) |
| Linux x64 | [TAR.GZ](https://github.com/PabloCarta/pablo-downloads/releases/download/v0.4.2/PabloLauncher-0.4.2-Linux-x64.tar.gz) |
| macOS Intel | [ZIP](https://github.com/PabloCarta/pablo-downloads/releases/download/v0.4.2/PabloLauncher-0.4.2-macOS-x64.zip) |

[Notas de Launcher 0.4.2](https://github.com/PabloCarta/pablo-downloads/releases/tag/v0.4.2). Esta versión depende de paquetes de juego de su generación; no se debe confundir con compatibilidad de Fortnite 17.30. La versión 0.6.2 no ofrece compilaciones nativas para Linux ni Mac Intel.

## Compatibilidad y firmas

Las versiones actuales son experimentales. Windows no dispone de certificado de editor. La compilación ARM64 de macOS utiliza firma ad hoc, sin notarización ni Developer ID; revisa cualquier advertencia del sistema y la procedencia del paquete. Consulta las notas de cada release.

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
GitHub ni de Discord en los archivos de distribución. Las sumas SHA-256 de la versión actual figuran arriba.
