# 0003 · Motor TeX integrado (Tectonic)

- **Estado:** aceptada · diciembre de 2026

## Contexto

TeX Live o MiKTeX ocupan gigabytes y latexmk necesita Perl.

## Decisión

Integrar Tectonic (XeTeX + xdvipdfmx) dentro del binario: la primera compilación descarga solo los paquetes que usa el documento y después compila sin red.

## Consecuencias

Instalación mínima y resultados reproducibles. A cambio, el motor es siempre XeTeX y el binario pesa más.
