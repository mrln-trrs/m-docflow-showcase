# m-docflow · Arquitectura

Documentación de arquitectura sin código fuente.

## Contexto

El autor escribe en su carpeta de curso; m-docflow arma y compila en una caché aparte y devuelve un PDF versionado.

```mermaid
flowchart LR
  A[Autor<br>redacción, datos y diapositivas] -->|m-docflow build / slides / tex| M[m-docflow<br>un solo ejecutable]
  M -->|primera vez: solo los paquetes usados| C[(Caché de paquetes TeX)]
  M --> P[PDF versionado<br>TIPO-SIGLAS-AAAA-MM-DD-HHMMSS.pdf<br>+ HISTORIAL.md]
  M -->|m-docflow cite| X[Crossref]
```

## Tubería de compilación

```mermaid
flowchart TB
  CFG[Configuración<br>m-docflow.toml, preset y estilo] --> GEN
  SRC[Fuentes<br>Markdown, LaTeX, datos CSV/TOML, .bib] --> GEN[Generadores<br>informe · Markdown · diapositivas Beamer]
  GEN --> TEX[main.tex en una caché aislada]
  TEX --> MOT[Motor integrado<br>Tectonic: XeTeX + xdvipdfmx]
  MOT <-->|.bcf → .bbl| BIB[biber reescrito en Rust]
  MOT --> AUD[Auditoría del .log<br>errores, Overfull, citas, fuentes, pendientes]
  AUD -->|modo final: rechaza si algo falla| OUT[PDF versionado e historial]
```

| Pieza | Responsabilidad |
|---|---|
| CLI | Comandos `build`, `slides`, `tex`, `watch`, `lint`, `check`, `refs`, `cite`, `migrar`, `doctor` |
| Configuración y presets | Formatos institucionales y normas (APA 7, IEEE) como datos, no como plantillas copiadas |
| Generadores | Contrato común: reciben el proyecto y emiten LaTeX; uno por tipo de documento |
| Diapositivas | Markdown al estilo Marp → Beamer con temas, columnas e imágenes |
| Motor integrado | Tectonic dentro del binario; descarga los paquetes una vez y luego compila sin red |
| biber en Rust | Lee el `.bcf` y los `.bib` y escribe el `.bbl` que espera biblatex |
| Auditoría | Traduce el `.log` a hallazgos en español y decide si una entrega final pasa |
| Versionado | Nombre con fecha y hora, historial y acceso rápido a la última versión |

## Modos

| Modo | Para qué |
|---|---|
| `build` | Compilación completa con auditoría |
| `--rapido` / `watch` | Una pasada que reutiliza la anterior: 1 a 2 segundos al guardar |
| `--final` | Entrega: falla si hay errores, cajas desbordadas, citas sin resolver o pendientes |

## Calidad

- Arnés de conformidad: la versión en Rust reproduce la salida de la versión anterior en 933 casos.
- Pruebas con `cargo test` sobre referencias congeladas; sin intérpretes (Node, Python ni Perl) en el producto ni en
  las pruebas.

## Decisiones

Registradas en [decisiones/](decisiones/).
