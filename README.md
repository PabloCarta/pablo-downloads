# PABLO · Descargas

[**Descargar la última versión de PABLO Client**](https://github.com/PabloCarta/pablo-downloads/releases/latest)

## PABLO Client 0.6.3 · Fortnite 17.30

Última versión publicada del launcher. Compilación experimental para cinco plataformas, generada desde una misma revisión privada y con siete paquetes de distribución.

| Sistema | Descarga |
| --- | --- |
| Windows x64 | [ZIP](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.3/PabloClient-17.30-0.6.3-Windows-x64.zip) |
| macOS Apple Silicon (ARM64) | [ZIP](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.3/PabloClient-17.30-0.6.3-macOS-arm64.zip) |
| macOS Intel (x64) | [ZIP](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.3/PabloClient-17.30-0.6.3-macOS-x64.zip) |
| Linux Intel/AMD (x64) | [AppImage](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.3/PabloClient-17.30-0.6.3-Linux-x86_64.AppImage) · [TAR.GZ](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.3/PabloClient-17.30-0.6.3-Linux-x64.tar.gz) |
| Linux ARM64 | [AppImage](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.3/PabloClient-17.30-0.6.3-Linux-arm64.AppImage) · [TAR.GZ](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.3/PabloClient-17.30-0.6.3-Linux-arm64.tar.gz) |

[Notas de la versión 0.6.3](https://github.com/PabloCarta/pablo-downloads/releases/tag/client-v0.6.3).

### Instalación y alcance

En Windows y macOS, extrae el ZIP completo y abre PABLO Client. En Linux, utiliza el AppImage con permisos de ejecución o extrae el TAR.GZ y abre el ejecutable `pablo-client`. Según la distribución, AppImage puede necesitar FUSE. El paquete incluye 7-Zip para la arquitectura correspondiente y no requiere instalar Node.js.

El programa gestiona una copia local del cliente histórico y verifica su coincidencia con un catálogo comunitario. Utiliza únicamente archivos de procedencia legítima que tengas autorización para usar. Los archivos del juego no forman parte del paquete de distribución.

- **Windows:** se solicita el arranque normal del ejecutable Windows; el juego no está validado.
- **macOS ARM64 e Intel:** CrossOver o Wine debe instalarse por separado. La verificación de archivos de contenido puede reutilizar resultados dentro de una misma sesión en la instalación gestionada; los ejecutables se vuelven a verificar. Se ha observado un HTTP 403 al solicitar el módulo Wine64 de Easy Anti-Cheat.
- **Linux x64 y ARM64:** la aplicación permite gestionar y verificar los archivos. No está habilitado el arranque de Fortnite.

La compilación de las cinco plataformas ha terminado correctamente, con pruebas automatizadas y comprobaciones de apertura del launcher en macOS y Linux. No se han validado el lobby, el modo Creativo histórico ni las partidas. PABLO no sustituye los controles de seguridad del juego.

### SHA-256 de los siete paquetes publicados

| Archivo | SHA-256 |
| --- | --- |
| PabloClient-17.30-0.6.3-Windows-x64.zip | `37f48fe162874930838fdbfffbd6b74300d4b2a6d1367827b52a5e3055389751` |
| PabloClient-17.30-0.6.3-macOS-arm64.zip | `2fc1a5285602df209515f2d209559d439dee3199211acacf8310f81e27653408` |
| PabloClient-17.30-0.6.3-macOS-x64.zip | `ca58d5f08d493aa4acb570993f4490bc82414551684fd28aa3199152b4c67d14` |
| PabloClient-17.30-0.6.3-Linux-x86_64.AppImage | `29dc331416637e358828f130fd42146408968099fbbb5f553ba33df3f392ff09` |
| PabloClient-17.30-0.6.3-Linux-x64.tar.gz | `dcb194db5c6e93bcddb8e98edcca8fe61c05df7e39e262112fe24e7965fd7fa9` |
| PabloClient-17.30-0.6.3-Linux-arm64.AppImage | `4e368f2484e47a6c08202d07d4800697c392e332ea10aa70c1333c0fca2e3378` |
| PabloClient-17.30-0.6.3-Linux-arm64.tar.gz | `b0a91518f53de5592953cc10e22c900613f670bf232300fec68ff64a43f6d39b` |

## Versiones anteriores

- [PABLO Client 0.6.2](https://github.com/PabloCarta/pablo-downloads/releases/tag/client-v0.6.2): Windows x64 y macOS ARM64.
- [PABLO Launcher 0.4.2](https://github.com/PabloCarta/pablo-downloads/releases/tag/v0.4.2): generación anterior destinada al juego propio. Depende de los paquetes de su generación; no equivale a compatibilidad de Fortnite 17.30.

## Compatibilidad y firmas

Las versiones actuales son experimentales. Windows no dispone de certificado de editor. Las compilaciones de macOS utilizan firma ad hoc, sin notarización ni Developer ID; revisa cualquier advertencia del sistema y la procedencia del paquete. Consulta las notas de cada release.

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
