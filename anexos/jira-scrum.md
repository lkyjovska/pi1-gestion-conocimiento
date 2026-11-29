---
title: Anexo A: Scrum y Jira
description: 
published: true
date: 2026-11-29T19:32:59.398Z
tags: 
editor: markdown
dateCreated: 2026-11-29T19:32:59.398Z
---

# 📎 Anexo A: Scrum y Jira

Simulación de gestión ágil del proyecto PI-1 usando **Scrum** y un tablero estilo **Jira**.

> Enlaces: [Guía oficial de Scrum](https://scrumguides.org) · [Jira Software](https://www.atlassian.com/software/jira) · [Tutorial de Scrum de Atlassian](https://www.atlassian.com/agile/scrum)
{.is-info}

## 🏉 ¿Qué es Scrum?

**Scrum** es un marco de trabajo ágil: el proyecto se divide en ciclos cortos (**sprints**) y en cada uno se entrega una parte funcional.

| Elemento | Qué es |
|---|---|
| **Product Owner** | Decide qué se hace y en qué orden |
| **Scrum Master** | Ayuda al equipo a seguir el método |
| **Equipo de desarrollo** | Hace el trabajo |
| **Product Backlog** | Lista ordenada de todo lo pendiente |
| **Sprint Backlog** | Tareas elegidas para el sprint actual |
| **Incremento** | Resultado utilizable al final del sprint |

## 🔄 Ciclo de un sprint

```mermaid
graph LR
    A[Product Backlog] --> B[Planificación del sprint]
    B --> C[Sprint de 1 semana]
    C --> D[Revisión del sprint]
    D --> E[Retrospectiva]
    E --> A
```

| Evento | Objetivo |
|---|---|
| Planificación | Elegir qué entra en el sprint |
| Reunión diaria | Qué hice, qué haré, qué me bloquea |
| Revisión | Mostrar lo conseguido |
| Retrospectiva | Qué mejorar en el siguiente sprint |

## 🧰 Simulación en Jira

Se plantea el proyecto como si se gestionara en **Jira** (proyecto tipo *Scrum*), con tres columnas: **Por hacer → En curso → Hecho**.

### Épicas

| Clave | Épica |
|---|---|
| PI-E1 | Comparativa de herramientas |
| PI-E2 | Despliegue de BookStack y Wiki.js |
| PI-E3 | Documentación y entrega |

### Historias de usuario (Product Backlog)

| Clave | Historia | Épica | Puntos | Estado |
|---|---|---|:-:|:-:|
| PI-1 | Como equipo, quiero comparar 7 herramientas para elegir las mejores | E1 | 3 | ✅ Hecho |
| PI-2 | Como equipo, quiero un servidor con Docker y proxy HTTPS | E2 | 5 | ✅ Hecho |
| PI-3 | Como equipo, quiero BookStack desplegado y accesible | E2 | 5 | ✅ Hecho |
| PI-4 | Como equipo, quiero Wiki.js desplegado y accesible | E2 | 5 | ✅ Hecho |
| PI-5 | Como equipo, quiero sincronizar Wiki.js con GitHub | E2 | 3 | ✅ Hecho |
| PI-6 | Como equipo, quiero un registro de errores y decisiones | E3 | 2 | ✅ Hecho |
| PI-7 | Como equipo, quiero publicar la documentación con MkDocs | E3 | 3 | 🔄 En curso |
| PI-8 | Como equipo, quiero el informe final en Word y PDF | E3 | 3 | ⏳ Por hacer |

### Tablero del sprint

| ⏳ Por hacer | 🔄 En curso | ✅ Hecho |
|---|---|---|
| PI-8 Informe final | PI-7 Publicar con MkDocs | PI-1, PI-2, PI-3, PI-4, PI-5, PI-6 |

## 📅 Planificación de sprints

| Sprint | Objetivo | Historias |
|---|---|---|
| Sprint 1 | Infraestructura y comparativa | PI-1, PI-2 |
| Sprint 2 | Herramientas desplegadas | PI-3, PI-4, PI-5 |
| Sprint 3 | Documentación y entrega | PI-6, PI-7, PI-8 |

## 🔁 Retrospectiva (ejemplo)

| 👍 Qué fue bien | 👎 Qué mejorar | 💡 Acciones |
|---|---|---|
| Docker acelera los despliegues | Se perdió tiempo con permisos de claves | Comprobar permisos antes de arrancar |
| Registrar errores ayudó a no repetirlos | El DNS se configuró tarde | Hacer el DNS el primer paso |

> Jira no se ha desplegado: se **simula** con tablas para mostrar cómo se organizaría el trabajo con Scrum.
{.is-warning}
Your content here