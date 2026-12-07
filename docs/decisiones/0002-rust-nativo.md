# 0002 · Un binario nativo en Rust, sin intérpretes

- **Estado:** aceptada · diciembre de 2026

## Contexto

La versión anterior dependía de Node, Python, Perl (latexmk, biber), TeX Live o Docker: instalaciones pesadas y frágiles en cada computadora.

## Decisión

Reescribir la herramienta en Rust como un solo ejecutable por sistema y procesador, sin lenguajes interpretados ni en el producto ni en las pruebas.

## Consecuencias

Se instala copiando un archivo y arranca al instante. A cambio, cada pieza (incluido biber) se reescribió y se verifica contra la salida de la versión anterior.
