# Finanzas — releases

Instaladores de **Finanzas**, una app de escritorio para llevar las finanzas personales
(datos guardados solo en tu equipo, en una base SQLite local).

Este repositorio **solo contiene las versiones publicadas**: el código fuente no está aquí.

## Instalar

Descarga `finanzas-app-<versión>-setup.exe` de la [última release](../../releases/latest) y ejecútalo.

## Actualizaciones

La app comprueba este repositorio al arrancar y cada 6 horas. Cuando hay una versión nueva la
descarga en segundo plano y la instala al cerrarse (o al pulsar «Reiniciar y actualizar»).
Tus datos (`%APPDATA%\finanzas-app\finanzas.db`) no se tocan.

> El instalador no está firmado: la primera vez Windows SmartScreen puede mostrar
> «Windows protegió su PC». Pulsa «Más información» → «Ejecutar de todas formas».
