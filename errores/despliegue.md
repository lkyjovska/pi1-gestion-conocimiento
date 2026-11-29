---
title: Registro de errores del despliegue
description: 
published: true
date: 2026-11-29T19:19:20.043Z
tags: 
editor: markdown
dateCreated: 2026-11-29T19:19:17.462Z
---

# 🐞 Registro de errores del despliegue

Problemas encontrados durante el despliegue de BookStack, Wiki.js y la sincronización con GitHub, con su causa y solución.

> Cada error sigue el formato: **síntoma → causa → solución → cómo evitarlo**.
{.is-info}

## 📊 Resumen

| Nº | Herramienta | Error | Gravedad |
|:-:|---|---|:-:|
| 1 | BookStack | La aplicación no arranca por falta de `APP_KEY` | 🔴 Alta |
| 2 | BookStack | Valores de ejemplo en el archivo `.env` | 🟠 Media |
| 3 | BookStack | No conecta con la base de datos | 🔴 Alta |
| 4 | Nginx Proxy Manager | Error 502 Bad Gateway | 🟠 Media |
| 5 | Let's Encrypt | Falla el certificado si el DNS aún no resuelve | 🟠 Media |
| 6 | Wiki.js | La ruta de la página se crea mal (`homeerrores/...`) | 🟡 Baja |
| 7 | Wiki.js | Texto "# Header" sobrante en las páginas | 🟡 Baja |
| 8 | Git | `origin does not appear to be a git repository` | 🟠 Media |
| 9 | Git | Permiso denegado al leer la clave SSH | 🔴 Alta |
| 10 | GitHub | Clave pública no válida (error 422) | 🟠 Media |
| 11 | Seguridad | El correo personal aparece en los commits | 🟠 Media |

## 🔍 Detalle

### 1. BookStack no arranca: falta APP_KEY

- **Síntoma:** el contenedor se reinicia o la web muestra error 500.
- **Causa:** BookStack exige una clave de aplicación propia y no la genera sola.
- **Solución:** generarla con `docker run --rm --entrypoint /bin/bash lscr.io/linuxserver/bookstack appkey` y ponerla en `APP_KEY`.
- **Evitar:** generar la clave antes del primer arranque.

### 2. Valores de ejemplo en el `.env`

- **Síntoma:** la configuración no se aplica como se espera.
- **Causa:** el archivo traía valores de ejemplo (*placeholders*) que no se habían sustituido.
- **Solución:** revisar el archivo línea a línea y poner los valores reales.

### 3. BookStack no conecta con MariaDB

- **Síntoma:** error de conexión a la base de datos.
- **Causa:** `DB_PASSWORD` de BookStack no coincidía con `MYSQL_PASSWORD` de MariaDB.
- **Solución:** igualar ambas contraseñas y recrear los contenedores.
- **Evitar:** definir la contraseña una sola vez y copiarla.

### 4. Error 502 en Nginx Proxy Manager

- **Síntoma:** al abrir la URL aparece *502 Bad Gateway*.
- **Causa:** nombre de host o puerto de destino incorrectos en el *proxy host*.
- **Solución:** Forward Hostname = nombre del contenedor (`wikijs`), puerto `3000`, y activar *Websockets*.

### 5. Certificado Let's Encrypt falla

- **Síntoma:** NPM no consigue emitir el certificado.
- **Causa:** el subdominio todavía no resolvía en internet.
- **Solución:** esperar a la propagación y comprobar con `nslookup subdominio 8.8.8.8` antes de pedir el certificado.
- **Orden correcto:** DNS → comprobar resolución → proxy host con SSL.

### 6. Ruta de página incorrecta en Wiki.js

- **Síntoma:** la página se crea como `homeerrores/...`.
- **Causa:** el campo *Ruta* viene rellenado con "home" y lo escrito se añade al final.
- **Solución:** seleccionar todo (Ctrl+A) y escribir la ruta completa, o corregirla en *Propiedades de página*.

### 7. Texto "# Header" sobrante

- **Causa:** el editor trae una plantilla inicial.
- **Solución:** Ctrl+A en el editor antes de pegar el contenido.

### 8. Git: "origin does not appear to be a git repository"

- **Causa:** configuración aplicada antes de tener lista la clave, los permisos o el nombre final del repositorio.
- **Solución:** probar SSH desde el contenedor y volver a pulsar **Aplicar**.

### 9. Permiso denegado al leer la clave SSH

- **Síntoma:** Wiki.js no puede leer `/etc/wiki/deploy.key`.
- **Causa:** el archivo pertenecía a un usuario del servidor distinto del usuario del contenedor (uid 1000).
- **Solución:**

```bash
sudo chown 1000:1000 ~/.ssh/wikijs_deploy
chmod 600 ~/.ssh/wikijs_deploy
```

### 10. GitHub rechaza la clave (422)

- **Causa:** se pegó contenido incorrecto del portapapeles en lugar de la clave pública.
- **Solución:** copiar la clave directamente desde el archivo `.pub` o enviarla con la CLI de GitHub.

### 11. Correo personal en los commits

- **Causa:** Wiki.js firma los commits con el *Default Author Email* configurado.
- **Solución:** usar un nombre y correo neutros (por ejemplo `wiki@conocimiento-lab.es`) **antes** de hacer público el repositorio.

> **Lección general:** casi todos los fallos venían de **permisos**, **contraseñas que no coinciden** y **orden de los pasos**. Comprobar eso primero ahorra mucho tiempo.
{.is-success}

> Nunca se publican claves, contraseñas ni `APP_KEY` en el repositorio ni en capturas.
{.is-danger}
Your content here