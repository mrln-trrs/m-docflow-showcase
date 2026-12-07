---
id: DBMUzhaE1TCMZaVOvDvG
title: m-docflow — reports and slides with TeX in a single executable
excerpt: A Rust tool with a built-in TeX engine that compiles academic reports and Beamer slides, audits and versions them, with no TeX Live, Node or Docker.
status: draft
name: m-docflow
summary: Academic reports and slides compiled, audited and versioned by a single Rust executable.
projectStatus: active
stack: [Rust, Tectonic, XeTeX, Beamer, biblatex]
repoUrl: https://github.com/mrln-trrs/m-docflow-showcase
demoUrl: https://mte-portafolio.vercel.app/en/projects/m-docflow/showcase
sections: [architecture]
---

Engineering courses ask for software, formal reports and presentations at the same time. **m-docflow** separates
content from tooling: the course keeps only what is written, and a Rust executable with the TeX engine inside
builds, compiles, audits and versions every deliverable.

- **One executable:** no TeX Live, MiKTeX, latexmk, Node, Python or Docker.
- **Reports and slides:** institutional formats, APA 7 or IEEE, and Beamer slides from Markdown.
- **Audit:** final mode rejects deliverables with errors, overfull text, unresolved citations or pending marks.
- **Fast loop:** recompiles on save in one or two seconds.

The source code is private: the [project page](https://mrln-trrs.github.io/m-docflow-showcase/) shows real output and
the [GitHub showcase](https://github.com/mrln-trrs/m-docflow-showcase), the architecture and decisions.
