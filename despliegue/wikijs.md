---
title: Despliegue de Wiki.js
description: 
published: true
date: 2026-11-29T19:19:21.278Z
tags: 
editor: markdown
dateCreated: 2026-11-29T19:17:14.766Z
---

# 🚀 Despliegue de Wiki.js

Wiki.js es una wiki moderna con **Markdown nativo**, diagramas **Mermaid** y **sincronización con Git**.

> Enlaces: [Web oficial](https://js.wiki) · [Documentación](https://docs.requarks.io) · [GitHub](https://github.com/requarks/wiki) · [Módulo de almacenamiento Git](https://docs.requarks.io/storage/git)
{.is-info}

## 🧩 Componentes

```mermaid
graph LR
    U[Usuario] -->|HTTPS| P[Nginx Proxy Manager]
    P --> W[Contenedor Wiki.js]
    W --> D[Contenedor PostgreSQL]
    W -->|SSH| G[Repositorio GitHub]
```

| Contenedor | Imagen | Función |
|---|---|---|
| wikijs | `ghcr.io/requarks/wiki:2` | Aplicación web |
| wikijs-db | `postgres:15-alpine` | Base de datos |

## ✅ Requisitos previos

- Servidor con **Docker** y **Docker Compose**.
- **Nginx Proxy Manager** con la red externa `proxy`.
- Subdominio con registro **A** apuntando al servidor.
- Para Git: un repositorio en GitHub y una **clave de despliegue** (deploy key).

## 📝 Pasos

### 1. Registro DNS

Crear el registro **A** (`wiki`) y comprobar que resuelve:

```bash
nslookup wiki.conocimiento-lab.es 8.8.8.8
```

### 2. Archivo docker-compose.yml

```yaml
services:
  wikijs:
    image: ghcr.io/requarks/wiki:2
    container_name: wikijs
    environment:
      - DB_TYPE=postgres
      - DB_HOST=wikijs-db
      - DB_PORT=5432
      - DB_USER=wikijs
      - DB_PASS=CAMBIAR_CLAVE
      - DB_NAME=wiki
    depends_on:
      - wikijs-db
    volumes:
      - /ruta/a/clave_despliegue:/etc/wiki/deploy.key:ro
    restart: unless-stopped
    networks:
      - proxy
      - wikijs-internal

  wikijs-db:
    image: postgres:15-alpine
    container_name: wikijs-db
    environment:
      - POSTGRES_DB=wiki
      - POSTGRES_USER=wikijs
      - POSTGRES_PASSWORD=CAMBIAR_CLAVE
    volumes:
      - wikijs_db:/var/lib/postgresql/data
    restart: unless-stopped
    networks:
      - wikijs-internal

volumes:
  wikijs_db:

networks:
  proxy:
    external: true
  wikijs-internal:
```

> Cambiar `CAMBIAR_CLAVE` **antes del primer arranque**: la base de datos se inicializa con esa contraseña y luego no basta con editar el archivo.
{.is-warning}

### 3. Arrancar

```bash
docker compose up -d
docker compose ps
```

### 4. Publicar con HTTPS

En Nginx Proxy Manager, **Add Proxy Host**:

| Campo | Valor |
|---|---|
| Domain Names | `wiki.conocimiento-lab.es` |
| Scheme | `http` |
| Forward Hostname | `wikijs` |
| Forward Port | `3000` |
| Websockets Support | Activado |
| SSL | Request a new certificate + Force SSL |

### 5. Instalación inicial

Al abrir la URL aparece el asistente: se indica el **correo y contraseña del administrador** y la URL del sitio. Conviene usar un correo neutro, no personal.

## 🔄 Sincronizar con GitHub

1. Crear el repositorio en GitHub.
2. Generar una clave SSH dedicada:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/wikijs_deploy -N "" -C "wikijs-deploy"
```

3. En GitHub: *Settings → Deploy keys → Add deploy key*, pegar la clave **pública** y marcar **Allow write access**.
4. Dar la clave privada al usuario del contenedor y limitar permisos:

```bash
sudo chown 1000:1000 ~/.ssh/wikijs_deploy
chmod 600 ~/.ssh/wikijs_deploy
```

5. En Wiki.js: *Administración → Almacenamiento → Git*:

| Campo | Valor |
|---|---|
| Authentication Type | `ssh` |
| Repository URI | `git@github.com:USUARIO/REPOSITORIO.git` |
| Branch | `main` |
| SSH Private Key Mode | `path` |
| SSH Private Key Path | `/etc/wiki/deploy.key` |
| Default Author Name / Email | datos neutros |
| Sync Direction | Bi-directional |

6. Pulsar **Aplicar** y, en *Acciones*, **Add Untracked Changes** y después **Force Sync**.

> No usar *Import Everything* ni *Purge* con páginas ya creadas: pueden borrar o sobrescribir contenido.
{.is-danger}

## 🧪 Comprobación

- [x] La URL abre con candado.
- [x] Se puede crear una página con un diagrama Mermaid.
- [x] Tras sincronizar, los archivos `.md` aparecen en el repositorio de GitHub.

> Errores encontrados durante el despliegue: [registro de errores](/en/errores/despliegue).
{.is-success}
Your content here