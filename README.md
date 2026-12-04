# Interplanet Cotizador

Aplicación de escritorio de Interplanet para crear y dar seguimiento a cotizaciones de redes y telecomunicaciones.

Este repositorio **solo publica los instaladores**. No contiene código fuente.

## Descargar

Ve a [Releases](../../releases/latest) y elige el archivo de tu sistema:

| Sistema | Archivo |
| --- | --- |
| Windows (64 bits) | `Interplanet-<versión>-instalador.exe` |
| Linux (64 bits) | `Interplanet-<versión>-linux-amd64.tar.gz` |

Los demás archivos de cada versión (`interplanet-<versión>-…`, `update.json`, `SHA256SUMS`) los usa la propia aplicación para actualizarse o sirven para comprobar la descarga.

## Instalar

- **Windows:** ejecuta el instalador. Se instala para tu usuario, sin permisos de administrador. Como el instalador aún no lleva firma de código, Windows puede mostrar un aviso de SmartScreen: elige «Más información» y «Ejecutar de todas formas».
- **Linux:** descomprime el paquete y ejecuta `./instalar.sh`. Instala en tu carpeta de usuario, sin `sudo`. Requiere GTK 3 y WebKitGTK 4.1.

## Actualizar

La aplicación avisa cuando hay una versión nueva, muestra las novedades y se actualiza cuando tú lo confirmas. Tus datos y tu configuración se conservan.

## Licencia de uso

Para cotizar se necesita una licencia de Interplanet.
