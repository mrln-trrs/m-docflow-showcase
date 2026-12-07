---
id: khE8X1otf4mZEhU60jMT
title: Visión general de la arquitectura
excerpt: Tubería de compilación: configuración, generadores, motor integrado, biber en Rust, auditoría y versionado.
status: draft
order: 1
tags: [arquitectura, rust, latex]
---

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


La arquitectura completa, con diagramas y decisiones, está en la [vitrina en GitHub](https://github.com/mrln-trrs/m-docflow-showcase/blob/main/docs/ARQUITECTURA.md).
