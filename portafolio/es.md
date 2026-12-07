---
id: DBMUzhaE1TCMZaVOvDvG
title: m-docflow — informes y presentaciones con TeX en un solo ejecutable
excerpt: Herramienta en Rust con el motor TeX integrado que compila informes académicos y presentaciones Beamer, los audita y los versiona, sin instalar TeX Live, Node ni Docker.
status: draft
name: m-docflow
summary: Informes académicos y presentaciones compilados, auditados y versionados por un solo ejecutable en Rust.
projectStatus: active
stack: [Rust, Tectonic, XeTeX, Beamer, biblatex]
repoUrl: https://github.com/mrln-trrs/m-docflow-showcase
demoUrl: https://mte-portafolio.vercel.app/es/projects/m-docflow/showcase
sections: [architecture]
---

Los cursos de ingeniería piden a la vez software, informes con normas y presentaciones. **m-docflow** separa el
contenido de la herramienta: el curso guarda solo lo que se escribe y un ejecutable en Rust, con el motor TeX dentro,
arma, compila, audita y versiona cada entrega.

- **Un ejecutable:** sin TeX Live, MiKTeX, latexmk, Node, Python ni Docker.
- **Informes y presentaciones:** formatos institucionales, APA 7 o IEEE, y diapositivas Beamer desde Markdown.
- **Auditoría:** el modo final rechaza entregas con errores, texto desbordado, citas sin resolver o pendientes.
- **Flujo rápido:** recompila al guardar en uno o dos segundos.

El código es privado: la [página del proyecto](https://mrln-trrs.github.io/m-docflow-showcase/) muestra ejemplos
reales y la [vitrina en GitHub](https://github.com/mrln-trrs/m-docflow-showcase), la arquitectura y las decisiones.
