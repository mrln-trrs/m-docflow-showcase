# 0004 · Compilación en una caché aislada y salida versionada

- **Estado:** aceptada · diciembre de 2026

## Contexto

Los archivos temporales de LaTeX saturaban OneDrive y sobrescribir el PDF hacía perder versiones.

## Decisión

Se compila en la carpeta temporal del sistema; en el curso solo aparece el PDF con nombre TIPO-SIGLAS-AAAA-MM-DD-HHMMSS.pdf y su historial.

## Consecuencias

Cero archivos basura y todas las entregas conservadas. A cambio, la carpeta de salida crece con cada versión.
