# 0001 · Motor externo en lugar de plantillas copiadas

- **Estado:** aceptada · diciembre de 2026

## Contexto

Cada curso terminaba con sus propios scripts de compilación, carátulas y estilos duplicados; cambiar un estilo obligaba a editar varias carpetas.

## Decisión

m-docflow es un ejecutable aparte. El curso solo guarda su contenido y un archivo de configuración; formatos y estilos viven en la herramienta.

## Consecuencias

Un cambio de formato llega a todos los cursos al actualizar la herramienta. A cambio, la herramienta debe mantener la compatibilidad con proyectos antiguos (comando migrar).
