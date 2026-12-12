---
title: Errores de Trilium y GitBook
description: Registro de errores 15 a 18 con su solución
published: true
date: 2026-12-13T00:00:00.000Z
tags: 
editor: markdown
dateCreated: 2026-12-13T00:00:00.000Z
---

# Errores de Trilium y GitBook

| Nº | Síntoma | Causa | Solución |
|---|---|---|---|
| 15 | Trilium abre las notas sin pedir contraseña | No se crea contraseña en la primera ejecución | Poner la contraseña en *Opciones → Contraseña* |
| 16 | `nslookup` da *Non-existent domain* para trilium | Aún no existía el registro A | Crear el registro A y comprobar con `nslookup … 8.8.8.8` |
| 17 | App de GitBook instalada en el repositorio equivocado y con *All repositories* | Valor por defecto del instalador | Elegir *Only select repositories* y solo `lkyjovska/pi1-gitbook` |
| 18 | «gitbook-docs.yaml does not exist on this branch» | Git Sync del sitio exige ese archivo | Crearlo en la raíz, hacer commit y push |
