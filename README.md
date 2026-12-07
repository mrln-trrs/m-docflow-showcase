<div align="center">

# m-docflow

**Un solo ejecutable para compilar informes académicos y presentaciones con TeX, sin instalar nada más**

Rust · Tectonic (XeTeX) integrado · Beamer · biber en Rust

[Ver la página del proyecto](https://mrln-trrs.github.io/m-docflow-showcase/) ·
[Portafolio](https://mte-portafolio.vercel.app/es/projects)

</div>

> Este repositorio es una **vitrina**: muestra qué hace la herramienta y qué produce. El código fuente es privado.

## Qué resuelve

Los cursos de ingeniería piden a la vez software, informes con normas (APA 7, IEEE o formatos institucionales) y
presentaciones. El flujo habitual copia en cada curso scripts de compilación, plantillas y carátulas, llena la
carpeta de archivos temporales de LaTeX que OneDrive intenta sincronizar y sobrescribe el PDF en cada compilación.

**m-docflow** es un motor externo: cada curso guarda solo la redacción, el código y las diapositivas; la
compilación ocurre en una caché aislada y cada entrega sale versionada como `TIPO-SIGLAS-AAAA-MM-DD-HHMMSS.pdf`.

## Funciones

| Área | Qué hace |
|---|---|
| Un ejecutable | Binario nativo en Rust con el motor TeX dentro: no hace falta TeX Live, MiKTeX, latexmk, Node, Python ni Docker |
| Informes | Formatos institucionales y normas de citación (APA 7, IEEE), bibliografía sin biber externo, índices de figuras y tablas |
| Presentaciones | Markdown al estilo Marp convertido a LaTeX Beamer con temas institucionales, columnas e imágenes |
| Auditoría | Revisa el `.log`: errores, cajas desbordadas, citas sin resolver, fuentes sustituidas y pendientes; el modo final rechaza la entrega si algo falla |
| Flujo rápido | `build --rapido` y `watch`: recompila al guardar en uno o dos segundos |
| Versionado | Historial de cada PDF generado, sin archivos basura en la carpeta del curso |

```text
m-docflow build            # informe completo
m-docflow slides           # presentación
m-docflow tex main.tex     # .tex propio con el motor integrado
m-docflow watch --open     # recompila al guardar
m-docflow doctor           # diagnóstico del entorno
```

## Arquitectura

Tubería, piezas y modos: [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md). Decisiones: [docs/decisiones/](docs/decisiones/).

## Ejemplos producidos con m-docflow

Informe técnico de 97 páginas con formato institucional (auditoría final: 0 errores, 0 cajas desbordadas):

| Índice | Inicio de capítulo | Tablas y figuras | Capturas y formatos |
|---|---|---|---|
| ![Índice](img/informe-p10.jpg) | ![Inicio de capítulo](img/informe-p28.jpg) | ![Tabla y figuras](img/informe-p44.jpg) | ![Tabla de formatos](img/informe-p54.jpg) |

Presentación en Beamer generada desde Markdown:

| | |
|---|---|
| ![Diapositiva con capturas en columnas](img/diapositiva-3.jpg) | ![Diapositiva con tabla y capturas](img/diapositiva-5.jpg) |
| ![Diapositiva de capacidades del dispositivo](img/diapositiva-6.jpg) | ![Diapositiva de internacionalización](img/diapositiva-7.jpg) |

## Estado

Experimental. La versión nativa en Rust reproduce la salida de la versión anterior en los 933 casos de su arnés
de conformidad y se usa para entregas reales.

## Autor

Marlon Torres Espinoza ([mrln-trrs](https://github.com/mrln-trrs)). El código fuente está disponible a pedido.

© 2026 Marlon Torres Espinoza. Todos los derechos reservados.
