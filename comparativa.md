---
title: Comparativas de herramientas
description: 
published: true
date: 2026-11-29T19:13:36.712Z
tags: 
editor: markdown
dateCreated: 2026-11-29T19:13:33.997Z
---

# ⚖️ Comparativa de herramientas de gestión del conocimiento

Se comparan **7 herramientas** con cuatro criterios, puntuados de **1 (peor) a 5 (mejor)**.

## 📋 Descripción general

| Herramienta | Modelo | Privacidad y datos | Colaboración | Markdown y plugins | Despliegue |
|---|---|---|---|---|---|
| **Obsidian** | Aplicación local | Archivos en tu equipo | Limitada (sync de pago) | Markdown nativo, +1000 plugins | Instalar y listo |
| **Wiki.js** | Autoalojado (web) | Datos en tu servidor | Usuarios, grupos y permisos | Markdown, Mermaid, Git | Docker + base de datos |
| **Joplin** | Local + sincronización | Datos propios, cifrado opcional | Compartir carpetas | Markdown y plugins | Instalar; servidor opcional |
| **BookStack** | Autoalojado (web) | Datos en tu servidor | Roles y permisos por libro | Markdown y WYSIWYG, pocos plugins | Docker + MariaDB |
| **Notion** | SaaS (nube) | Datos en servidores del proveedor | Excelente, tiempo real | Markdown parcial, integraciones | Sin instalación |
| **Trilium** | Autoalojado o local | Datos propios | Muy limitada | Notas jerárquicas, scripts | Docker o instalador |
| **Confluence** | SaaS o Data Center | Datos en la nube del proveedor | Muy completa | Plugins de pago | Cuenta de pago |

## 🔢 Puntuación

| Herramienta | 🔒 Privacidad | 👥 Colaboración | ✍️ Markdown | 🐳 Despliegue | **Total /20** |
|---|:-:|:-:|:-:|:-:|:-:|
| Obsidian | 5 | 2 | 5 | 5 | **17** |
| **Wiki.js** | 5 | 4 | 5 | 3 | **17** |
| Joplin | 5 | 3 | 4 | 4 | **16** |
| **BookStack** | 5 | 4 | 3 | 4 | **16** |
| Notion | 1 | 5 | 3 | 5 | **14** |
| Trilium | 5 | 2 | 3 | 3 | **13** |
| Confluence | 2 | 5 | 2 | 3 | **12** |

> Obsidian y Joplin puntúan alto, pero son herramientas **personales**: no ofrecen una web con usuarios y permisos para trabajar en equipo sin pagar sincronización.
{.is-info}

## ✅ Elección

Se despliegan **BookStack** y **Wiki.js**:

- Son **autoalojadas**: los datos están en nuestro servidor.
- Permiten **varios usuarios** con roles y permisos.
- Se instalan con **Docker** en pocos minutos.
- Son **complementarias**: BookStack organiza por libros y capítulos; Wiki.js destaca por Markdown, Mermaid y sincronización con Git.

> **Conclusión:** para un proyecto de equipo con control total de los datos, BookStack y Wiki.js son la mejor combinación.
{.is-success}

## ⚠️ Limitaciones

> Notion y Confluence ganan en colaboración en tiempo real, pero los datos quedan en manos de un tercero y requieren cuenta (y pago en el caso de Confluence).
{.is-warning}
Your content here## 🔗 Enlaces oficiales

### Herramientas comparadas

| Herramienta | Web oficial |
|---|---|
| Obsidian | [obsidian.md](https://obsidian.md) |
| Wiki.js | [js.wiki](https://js.wiki) · [Documentación](https://docs.requarks.io) · [Código en GitHub](https://github.com/requarks/wiki) |
| Joplin | [joplinapp.org](https://joplinapp.org) |
| BookStack | [bookstackapp.com](https://www.bookstackapp.com) · [Documentación](https://www.bookstackapp.com/docs/) · [Código en GitHub](https://github.com/BookStackApp/BookStack) |
| Notion | [notion.so](https://www.notion.so) |
| Trilium | [Código en GitHub](https://github.com/TriliumNext/Trilium) |
| Confluence | [atlassian.com/software/confluence](https://www.atlassian.com/software/confluence) |

### Tecnologías usadas en el despliegue

| Tecnología | Enlace |
|---|---|
| Git | [git-scm.com](https://git-scm.com) · [Documentación](https://git-scm.com/doc) |
| GitHub | [github.com](https://github.com) · [Documentación](https://docs.github.com) |
| Docker | [docs.docker.com](https://docs.docker.com) |
| Nginx Proxy Manager | [nginxproxymanager.com](https://nginxproxymanager.com) |
| Let's Encrypt | [letsencrypt.org](https://letsencrypt.org) |
| Mermaid (diagramas) | [mermaid.js.org](https://mermaid.js.org) |
| MkDocs | [mkdocs.org](https://www.mkdocs.org) |
| Markdown | [Guía de sintaxis](https://www.markdownguide.org) |