---
title: Anexo B: Guía de MKDocs
description: 
published: true
date: 2026-11-29T19:34:49.133Z
tags: 
editor: markdown
dateCreated: 2026-11-29T19:34:49.133Z
---

# 📎 Anexo B: Guía de MkDocs

**MkDocs** convierte archivos Markdown en un **sitio web estático** de documentación. Se combina muy bien con GitHub: el código y la documentación viven en el mismo repositorio.

> Enlaces: [mkdocs.org](https://www.mkdocs.org) · [Tema Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) · [GitHub Pages](https://pages.github.com)
{.is-info}

## 🧩 Cómo funciona

```mermaid
graph LR
    A[Archivos .md en docs/] --> B[mkdocs build]
    B --> C[Sitio web HTML]
    C --> D[GitHub Pages]
```

## 📁 Estructura del proyecto

```text
mi-proyecto/
├── mkdocs.yml        (configuración)
└── docs/
    ├── index.md      (página de inicio)
    ├── arquitectura.md
    ├── despliegue.md
    └── manual.md
```

## 📝 Pasos

### 1. Instalar

```bash
pip install mkdocs mkdocs-material
```

### 2. Crear el proyecto

```bash
mkdocs new mi-proyecto
cd mi-proyecto
```

### 3. Configurar `mkdocs.yml`

```yaml
site_name: Mi proyecto
theme:
  name: material
nav:
  - Inicio: index.md
  - Arquitectura: arquitectura.md
  - Despliegue: despliegue.md
  - Manual de usuario: manual.md
```

### 4. Previsualizar en local

```bash
mkdocs serve
```

Abrir `http://127.0.0.1:8000` en el navegador.

### 5. Generar el sitio

```bash
mkdocs build
```

### 6. Publicar en GitHub Pages

```bash
mkdocs gh-deploy
```

> Este comando crea una rama `gh-pages` con el sitio y lo publica automáticamente.
{.is-success}

## 🔁 Diagramas Mermaid

Con el tema **Material** se activan añadiendo en `mkdocs.yml`:

```yaml
markdown_extensions:
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
```

## ⚖️ MkDocs frente a Wiki.js

| Aspecto | MkDocs | Wiki.js |
|---|---|---|
| Edición | En el equipo, con un editor de texto | En el navegador |
| Colaboración | Mediante Git y *pull requests* | Usuarios y permisos |
| Resultado | Sitio estático muy rápido | Aplicación web dinámica |
| Servidor | Solo hosting estático | Contenedor y base de datos |

> Ambas herramientas se complementan: Wiki.js para el trabajo diario del equipo y MkDocs para publicar documentación formal desde el repositorio.
{.is-info}
Your content here