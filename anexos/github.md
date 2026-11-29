---
title: Anexo C: Guía de Github
description: 
published: true
date: 2026-11-29T19:24:41.731Z
tags: 
editor: markdown
dateCreated: 2026-11-29T19:24:38.847Z
---

# 📎 Anexo C: Guía de GitHub

**Git** guarda el historial de cambios de un proyecto y **GitHub** lo aloja en la nube para compartirlo y colaborar.

> Enlaces: [git-scm.com](https://git-scm.com) · [Documentación de GitHub](https://docs.github.com) · [GitHub CLI](https://cli.github.com) · [GitHub Student Developer Pack](https://education.github.com/pack)
{.is-info}

## 🧩 Flujo de trabajo

```mermaid
graph LR
    A[Carpeta de trabajo] -->|git add| B[Zona de preparación]
    B -->|git commit| C[Repositorio local]
    C -->|git push| D[GitHub]
    D -->|git pull| A
```

## ✅ Requisitos

- Cuenta en [github.com](https://github.com).
- Git instalado en el equipo.
- Autenticación: HTTPS con token, **clave SSH** o GitHub CLI.

## 📝 Pasos

### 1. Configurar Git (solo la primera vez)

```bash
git config --global user.name "Nombre"
git config --global user.email "correo@ejemplo.com"
```

> Usar un correo que no te importe que sea público, porque aparece en los commits.
{.is-warning}

### 2. Crear el repositorio en GitHub

*New repository* → nombre → visibilidad **Public** o **Private** → *Create repository*.

### 3. Inicializar y subir el proyecto

```bash
cd mi-proyecto
git init
git add .
git commit -m "Primer commit"
git branch -M main
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
git push -u origin main
```

### 4. Día a día

```bash
git status
git add .
git commit -m "Describe el cambio"
git push
```

## 🔑 Autenticación con clave SSH

```bash
ssh-keygen -t ed25519 -C "comentario"
```

Añadir el contenido del archivo `.pub` en *GitHub → Settings → SSH and GPG keys*. Para comprobarlo:

```bash
ssh -T git@github.com
```

## 🗝️ Deploy keys (claves de despliegue)

Una **deploy key** da acceso a **un solo repositorio**. Es lo que usa Wiki.js para sincronizarse: se añade en *Settings → Deploy keys* del repositorio, marcando *Allow write access*.

## 🌿 Buenas prácticas

| Práctica | Motivo |
|---|---|
| Commits pequeños y con mensaje claro | Historial legible |
| Un `README.md` en cada repositorio | Explica qué es el proyecto |
| Un archivo `.gitignore` | Evita subir claves y archivos temporales |
| Nunca subir contraseñas ni claves | Quedan en el historial para siempre |

## 🎓 GitHub Student Pack

El **GitHub Student Developer Pack** ofrece herramientas gratuitas a estudiantes (descuentos y créditos en servicios de desarrollo y nube).

1. Entrar en [education.github.com/pack](https://education.github.com/pack).
2. Pulsar *Get student benefits* e iniciar sesión.
3. Verificar la condición de estudiante con el correo del centro o un documento acreditativo.
4. Esperar la aprobación y revisar los beneficios disponibles.

> La disponibilidad y los descuentos concretos del Pack cambian con el tiempo: conviene consultarlos en la web oficial.
{.is-warning}

## 🧪 Comprobación

- [x] El repositorio aparece en GitHub con los archivos subidos.
- [x] Los commits muestran el autor esperado.
- [x] No hay claves ni contraseñas en el historial.
Your content here