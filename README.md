# Deiblo Launcher · Descargas

**Deiblo Launcher** es el nuevo nombre de PABLO Client. Las descargas son públicas; el repositorio de desarrollo permanece privado.

## Deiblo Launcher 0.6.6 — publicada el 8 de diciembre de 2026

[**Descargar la versión 0.6.6**](https://github.com/PabloCarta/pablo-downloads/releases/tag/client-v0.6.6) (versión experimental).

| Sistema | Descarga |
| --- | --- |
| Windows x64 | [ZIP](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.6/DeibloLauncher-0.6.6-Windows-x64.zip) |
| macOS Apple Silicon ARM64 | [ZIP](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.6/DeibloLauncher-0.6.6-macOS-arm64.zip) |
| macOS Intel x64 | [ZIP](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.6/DeibloLauncher-0.6.6-macOS-x64.zip) |
| Linux Intel/AMD x64 | [AppImage](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.6/DeibloLauncher-0.6.6-Linux-x86_64.AppImage) · [TAR.GZ](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.6/DeibloLauncher-0.6.6-Linux-x64.tar.gz) |
| Linux ARM64 | [AppImage](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.6/DeibloLauncher-0.6.6-Linux-arm64.AppImage) · [TAR.GZ](https://github.com/PabloCarta/pablo-downloads/releases/download/client-v0.6.6/DeibloLauncher-0.6.6-Linux-arm64.tar.gz) |

### Novedades

- Marca Deiblo Launcher.
- Servidor de comunidad incorporado por defecto: `https://pablo-community.onrender.com`.
- Inicio de sesión con Discord y gestión de grupos; espera acotada para el arranque en frío de Render.
- Observación local de eventos de integridad de Windows relacionados con BattlEye y diagnóstico de registros EAC, sin alterar los controles de seguridad.
- Biblioteca de builds locales y paquetes nativos del launcher para cinco destinos.

### Instalación y alcance

En Windows y macOS, extrae el ZIP completo y abre Deiblo Launcher. En Linux, utiliza el AppImage con permisos de ejecución o extrae el TAR.GZ y abre `pablo-client`. Según la distribución, AppImage puede necesitar FUSE.

La aplicación gestiona builds locales. Utiliza únicamente archivos legítimos que estés autorizado a usar. Los archivos originales del juego no forman parte del paquete. El launcher nativo no garantiza compatibilidad del juego histórico, anticheat, lobby, Creativo ni partidas. Windows y macOS pueden mostrar advertencias por las firmas de desarrollo; no desactives protecciones del sistema.

### Verificación de la publicación

La compilación local registrada por el propietario para la revisión 0e49274f25496d0e9e2cb68279dfead9dabc0c30 superó 53 pruebas seleccionadas en cada uno de los cinco destinos (incluidas pruebas HTTP/SSE con identidades simuladas). Mac Apple Silicon: prueba de apertura, importación y recuperación de biblioteca superada. Mac Intel y Windows: validación de paquete y arquitectura, sin prueba de apertura en los equipos de destino. Linux: validación del paquete, arquitectura y extractor dentro de contenedores, sin prueba gráfica nativa. Los siete archivos y los siete recibos SHA-256 están publicados; tamaños y hashes de los siete paquetes cotejados con GitHub.

La compilación de macOS usa firma ad hoc sin notarización. Windows no está firmado; el empaquetado cruzado omite la edición de recursos del ejecutable. La auditoría de npm indicó 12 vulnerabilidades (11 moderadas y 1 alta); evaluación y resolución pendientes, por lo que la release permanece experimental. No se ha probado el acceso al juego histórico. La VPN privada aún no está desplegada. El servidor de comunidad no es un servidor de partidas; conexión entre usuarios reales pendiente de validación.

### SHA-256

| Archivo | SHA-256 |
| --- | --- |
| DeibloLauncher-0.6.6-macOS-arm64.zip | `21bf60379c2e9335fe384df35cf99e196d555318cdd375ca12596e83cfc23710` |
| DeibloLauncher-0.6.6-macOS-x64.zip | `5cdab2d471ef77732cb07fa6f7f92cbb1c23511112d2137850ed6f1e27b23b8f` |
| DeibloLauncher-0.6.6-Windows-x64.zip | `c0e688fb5d88a1512149ea9c265e8086145f40a05090204be5e570349e7df7ac` |
| DeibloLauncher-0.6.6-Linux-x64.tar.gz | `df2f17e05b8bcd4a2ac7e91133993c01060b75625b4a5bb14584522596aa35ad` |
| DeibloLauncher-0.6.6-Linux-x86_64.AppImage | `5cc4a70afd7c3614cc74047f94bcc6458c34ab0709492fec44ef7c01a5bcce4d` |
| DeibloLauncher-0.6.6-Linux-arm64.tar.gz | `5b1637839bbfebbcd03d5f5891cff2e7626cba4830e2e070605258d4a020f1a7` |
| DeibloLauncher-0.6.6-Linux-arm64.AppImage | `2b45ac9a5005d0c371b6d449c26edd1a3f615429b8f53eac7e57a6e178c57c79` |

## Versiones anteriores

[0.6.5](https://github.com/PabloCarta/pablo-downloads/releases/tag/client-v0.6.5) · [0.6.3](https://github.com/PabloCarta/pablo-downloads/releases/tag/client-v0.6.3) · [Todas las versiones](https://github.com/PabloCarta/pablo-downloads/releases)

## Código y licencias

Código de desarrollo privado. Los archivos automáticos Source code que GitHub añade a las releases solo corresponden a este repositorio de distribución y no son los instaladores. Consulta [LICENSE](LICENSE) y [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
