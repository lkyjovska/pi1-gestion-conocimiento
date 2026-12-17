---
title: Gestión del conocimiento en el aula: PI1
description: Comparativa de herramientas, despliegue de BookStack y Wiki.js, y guías de apoyo
published: true
date: 2026-12-17T20:31:55.932Z
tags: 
editor: markdown
dateCreated: 2026-11-29T19:06:06.397Z
---

# 📚 Gestión del conocimiento en el aula

Libro de registro del proyecto **PI-1**: qué herramientas existen para documentar, cuáles hemos elegido y cómo las hemos desplegado en un servidor propio.

> Todo lo que ves aquí está alojado en un servidor propio (VPS) con Docker, sin depender de servicios de terceros para guardar los datos.
{.is-info}

---

## 🎯 Objetivo

Comparar herramientas de gestión del conocimiento, desplegar **dos de ellas** en autoalojado (**BookStack** y **Wiki.js**) y usar esta wiki como **libro de registro** del proyecto: decisiones, errores y reparto de tareas.

## 🗺️ Arquitectura de un vistazo

```mermaid
graph LR
    U[Usuario] -->|HTTPS| P[Nginx Proxy Manager]
    P --> B[BookStack]
    P --> W[Wiki.js]
    B --> M[MariaDB]
    W --> D[PostgreSQL]
    W -->|SSH| G[GitHub]
```


## 🧰 Qué hay en esta wiki

| Sección | Contenido |
|---|---|
| ⚖️ [Comparativa de herramientas](/en/comparativa) | Matriz de 7 herramientas con puntuación |
| 🚀 [Despliegue de BookStack](/en/despliegue/bookstack) | Manual paso a paso con Docker |
| 🚀 [Despliegue de Wiki.js](/en/despliegue/wikijs) | Manual paso a paso con Docker |
| 🧭 [Decisiones (ADR)](/en/decisiones/adr) | Por qué elegimos cada cosa |
| 🐞 [Registro de errores](/en/errores/despliegue) | Problemas encontrados y cómo se resolvieron |
| 📎 [Anexo A: Scrum y Jira](/en/anexos/jira-scrum) | Simulación de gestión ágil |
| 📎 [Anexo B: Guía de MkDocs](/en/anexos/mkdocs) | Documentación como código |
| 📎 [Anexo C: Subir a GitHub](/en/anexos/github) | Guía de Git y GitHub |

## ✅ Criterios de comparación

- 🔒 **Privacidad y propiedad de los datos**
- 👥 **Colaboración** entre varios usuarios
- ✍️ **Markdown y plugins**
- 🐳 **Facilidad de despliegue**

> **Conclusión:** elegimos **BookStack** (organización en libros, muy fácil para empezar) y **Wiki.js** (Markdown nativo, Mermaid y sincronización con Git).
{.is-success}

## ⚠️ Nota de uso

> Esta wiki es un entorno de prácticas. No se almacenan contraseñas ni datos personales en las páginas.
{.is-warning}
Your content here