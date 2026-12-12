---
title: GitBook con Git Sync
description: Documentación publicada desde GitHub con GitBook
published: true
date: 2026-12-13T00:00:00.000Z
tags: 
editor: markdown
dateCreated: 2026-12-13T00:00:00.000Z
---

# GitBook con Git Sync

**GitBook** es un servicio en la nube que publica documentación Markdown. **Git Sync** lo sincroniza con GitHub en los dos sentidos. Solo su visor (GitBook Open) es de código abierto.

- Sitio publicado: <https://lenka-pi-1.gitbook.io/lenka-pi-1-docs/>
- Repositorio: <https://github.com/lkyjovska/pi1-gitbook>

## Flujo

```mermaid
graph LR
A[PC] --> B[GitHub pi1-gitbook]
B --> C[GitBook]
C --> D[Web publicada]
```

## 1. Repositorio por terminal (PC con Windows)

```
gh auth status
gh repo create pi1-gitbook --public
git clone https://github.com/lkyjovska/pi1-gitbook.git
git add .
git commit -m "Contenido inicial de GitBook"
git push
```

Archivos: `README.md`, `SUMMARY.md` (índice) y las páginas del sitio.

## 2. Cuenta y sitio

Inicio de sesión con GitHub, organización «Lenka PI-1» y sitio de documentación. La prueba de 14 días del plan de pago no hace falta: al acabar vuelve al plan gratuito.

## 3. Git Sync

1. En el sitio, Git Sync → *Set up* → GitHub.
2. Instalar la aplicación de GitBook en GitHub con **Only select repositories** y solo `lkyjovska/pi1-gitbook`.
3. Elegir repositorio, rama `main` y carpeta raíz.
4. Crear `gitbook-docs.yaml` en la raíz del repositorio y subirlo:

```yaml
$schema: https://api.gitbook.com/gitbook-docs.yaml
site:
  title: Lenka PI-1 Docs
  structure:
    - type: space
      key: docs
      title: Proyecto PI-1
      path: docs
      default: true
      content:
        directory: ./
        language: es
```

5. Primera sincronización de GitHub hacia GitBook (*Import and replace*).
6. Publicar el sitio con audiencia pública.

## Ventajas y límites

| Ventajas | Límites |
|---|---|
| Sin servidor que mantener | Los datos están en un tercero |
| Git Sync en los dos sentidos | Dominio propio y más usuarios, de pago |
| Publicación inmediata | Solo el visor es de código abierto |
