---
title: Decisiones de arquitectura (ADR)
description: 
published: true
date: 2026-11-29T19:22:43.833Z
tags: 
editor: markdown
dateCreated: 2026-11-29T19:20:50.990Z
---


 # 🧭 Decisiones de arquitectura (ADR)

Un **ADR** (*Architecture Decision Record*) es una ficha corta que deja por escrito **qué se decidió, por qué y qué alternativas había**.

> Formato de cada ficha: **contexto → decisión → alternativas → consecuencias**.
{.is-info}

## 📋 Índice

| ADR | Decisión | Estado |
|:-:|---|:-:|
| 001 | Elegir BookStack y Wiki.js como herramientas autoalojadas | ✅ Aceptada |
| 002 | Usar un dominio neutro para el proyecto | ✅ Aceptada |
| 003 | Sincronizar con GitHub mediante clave de despliegue SSH | ✅ Aceptada |
| 004 | Desplegar con Docker Compose detrás de Nginx Proxy Manager | ✅ Aceptada |
| 005 | Una segunda instancia de Wiki.js para este proyecto | ✅ Aceptada |

---

## ADR-001: BookStack y Wiki.js

- **Contexto:** hay que desplegar al menos dos herramientas de conocimiento autoalojadas.
- **Decisión:** BookStack y Wiki.js.
- **Alternativas:** Obsidian, Joplin, Trilium (personales); Notion y Confluence (nube).
- **Motivos:**
  - Los datos quedan en nuestro servidor.
  - Ambas admiten varios usuarios con permisos.
  - Se instalan con Docker en pocos minutos.
  - Son complementarias: BookStack por su orden en libros; Wiki.js por Markdown, Mermaid y Git.
- **Consecuencias:** hay que mantener los servidores y hacer copias de seguridad.

## ADR-002: Dominio neutro

- **Contexto:** las páginas son públicas y no deben mostrar datos personales.
- **Decisión:** registrar un dominio genérico (`conocimiento-lab.es`) y usarlo para todas las herramientas.
- **Alternativas:** usar el dominio personal ya existente.
- **Consecuencias:** se necesitan registros DNS nuevos y certificados propios, pero se protege la privacidad.

## ADR-003: GitHub con clave de despliegue SSH

- **Contexto:** Wiki.js necesita escribir en un repositorio sin exponer la cuenta personal.
- **Decisión:** una **deploy key** SSH dedicada a un solo repositorio, montada en el contenedor en modo solo lectura.
- **Alternativas:** token personal con acceso a toda la cuenta; usuario y contraseña.
- **Motivos:** la clave solo da acceso a **un repositorio** y se puede revocar sin afectar al resto.
- **Consecuencias:** hay que ajustar propietario y permisos de la clave (uid 1000, modo 600).

## ADR-004: Docker Compose y Nginx Proxy Manager

- **Contexto:** varios servicios deben compartir un servidor con HTTPS.
- **Decisión:** cada servicio en su propio `docker-compose.yml` y un único proxy inverso con certificados Let's Encrypt.
- **Alternativas:** instalación directa en el sistema; un proxy por servicio.
- **Consecuencias:** despliegues reproducibles y aislados; el proxy es un punto único que hay que cuidar.

```mermaid
graph TD
    I[Internet] --> N[Nginx Proxy Manager]
    N --> A[BookStack]
    N --> B[Wiki.js]
    N --> C[Otros servicios]
```

## ADR-005: Segunda instancia de Wiki.js

- **Contexto:** Wiki.js solo permite **un destino Git por instancia** y este proyecto debe tener su propio repositorio público.
- **Decisión:** desplegar otra instancia independiente, con su base de datos y su repositorio.
- **Alternativas:** mezclar ambos proyectos en una sola wiki.
- **Consecuencias:** un contenedor más, pero separación total de contenido y de repositorios.

> Las decisiones se revisan si cambian los requisitos. Cada cambio se añade como un ADR nuevo, sin borrar los anteriores.
{.is-success}r content here