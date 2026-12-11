# Zenith · Releases

Canal oficial de distribución y actualizaciones de **Zenith para Windows x64**.

**[Descargar la última versión](https://github.com/AlfonsoMazz/zenith-releases/releases/latest)**

## Instalar y actualizar

Descarga el archivo `Zenith-Setup-X.Y.Z-x64.exe` del release más reciente. Es un
único instalador compacto con la interfaz, el lector Google y el núcleo de Zenith.
Los motores locales **Voice V3** y **XTTS Legacy** se descargan opcionalmente desde
**Motores**, dentro de la aplicación.

Desde Zenith 1.5.0 puedes buscar, descargar e instalar nuevas versiones en
**Acerca de → Actualizaciones**. La aplicación avisa de versiones nuevas y tú
eliges cuándo instalar y reiniciar. Si usas una versión anterior a 1.5.0, instala
el nuevo paquete una vez para activar este canal.

Las actualizaciones conservan modelos, voces, audios, notas y ajustes existentes.
No necesitas volver a descargar modelos que ya estén disponibles.

## Archivos de cada release

- `Zenith-Setup-X.Y.Z-x64.exe`: instalador para una PC nueva o una actualización.
- `zenith-update.json`: manifiesto que usa el actualizador de Zenith.
- `SHA256SUMS.txt`: checksums de los archivos publicados.

El actualizador verifica el tamaño y SHA-256 del instalador contra el manifiesto
y el digest de GitHub antes de ejecutarlo.

Este repositorio distribuye **solo binarios y metadatos**. El repositorio de código
fuente tiene acceso privado independiente. No contiene voces personales,
grabaciones, bibliotecas de usuario, modelos, credenciales ni copias de datos.
