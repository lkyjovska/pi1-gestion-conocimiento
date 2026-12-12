---
title: ADR-006 y ADR-007
description: Decisiones sobre Trilium y GitBook
published: true
date: 2026-12-13T00:00:00.000Z
tags: 
editor: markdown
dateCreated: 2026-12-13T00:00:00.000Z
---

# Decisiones: Trilium y GitBook

| Id | Decisión | Motivo |
|---|---|---|
| ADR-006 | Trilium en un contenedor único tras el proxy, con contraseña desde el primer acceso | No necesita base de datos externa; al ser de un solo usuario, la contraseña es la única barrera |
| ADR-007 | GitBook con Git Sync sobre un repositorio propio y app de GitHub limitada a ese repositorio | Mínimo privilegio: si la app se compromete, solo ve un repositorio |
