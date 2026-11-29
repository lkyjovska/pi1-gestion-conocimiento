---
title: Despliegue de BookStack
description: 
published: true
date: 2026-11-29T19:19:21.278Z
tags: 
editor: markdown
dateCreated: 2026-11-29T19:15:28.606Z
---

# 🚀 Despliegue de BookStack

BookStack organiza el conocimiento en **estantes, libros, capítulos y páginas**. Es muy intuitivo para quien empieza.

> Enlaces: [Web oficial](https://www.bookstackapp.com) · [Documentación](https://www.bookstackapp.com/docs/) · [GitHub](https://github.com/BookStackApp/BookStack) · [Imagen Docker (linuxserver)](https://docs.linuxserver.io/images/docker-bookstack/)
{.is-info}

## 🧩 Componentes

```mermaid
graph LR
    U[Usuario] -->|HTTPS| P[Nginx Proxy Manager]
    P --> B[Contenedor BookStack]
    B --> M[Contenedor MariaDB]
```

| Contenedor | Imagen | Función |
|---|---|---|
| bookstack | `linuxserver/bookstack` | Aplicación web |
| bookstack-db | `linuxserver/mariadb` | Base de datos |

## ✅ Requisitos previos

- Servidor con **Docker** y **Docker Compose**.
- **Nginx Proxy Manager** funcionando (red Docker externa `proxy`).
- Un **subdominio** apuntando a la IP del servidor (registro A).

## 📝 Pasos

### 1. Crear el registro DNS

En el panel del dominio, crear un registro **A**: `bookstack` → IP del servidor. Comprobar que resuelve antes de seguir:

```bash
nslookup bookstack.conocimiento-lab.es 8.8.8.8
```

### 2. Generar la clave de la aplicación

BookStack necesita una clave (`APP_KEY`) propia. Se genera con:

```bash
docker run --rm --entrypoint /bin/bash lscr.io/linuxserver/bookstack appkey
```

> La clave es **secreta**: no se publica ni se sube a GitHub.
{.is-warning}

### 3. Archivo docker-compose.yml

Valores sensibles sustituidos por marcadores:

```yaml
services:
  bookstack:
    image: lscr.io/linuxserver/bookstack:latest
    container_name: bookstack
    environment:
      - APP_URL=https://bookstack.conocimiento-lab.es
      - APP_KEY=CAMBIAR_APP_KEY
      - DB_HOST=bookstack-db
      - DB_PORT=3306
      - DB_USERNAME=bookstack
      - DB_PASSWORD=CAMBIAR_CLAVE
      - DB_DATABASE=bookstackapp
    volumes:
      - bookstack_config:/config
    depends_on:
      - bookstack-db
    restart: unless-stopped
    networks:
      - proxy
      - bookstack-internal

  bookstack-db:
    image: lscr.io/linuxserver/mariadb:latest
    container_name: bookstack-db
    environment:
      - MYSQL_ROOT_PASSWORD=CAMBIAR_CLAVE_ROOT
      - MYSQL_DATABASE=bookstackapp
      - MYSQL_USER=bookstack
      - MYSQL_PASSWORD=CAMBIAR_CLAVE
    volumes:
      - bookstack_db:/config
    restart: unless-stopped
    networks:
      - bookstack-internal

volumes:
  bookstack_config:
  bookstack_db:

networks:
  proxy:
    external: true
  bookstack-internal:
```

> La contraseña de `DB_PASSWORD` debe ser **idéntica** a `MYSQL_PASSWORD`; si no, BookStack no conecta con la base de datos.
{.is-warning}

### 4. Arrancar

```bash
docker compose up -d
docker compose ps
```

### 5. Publicar con HTTPS

En Nginx Proxy Manager, **Add Proxy Host**:

| Campo | Valor |
|---|---|
| Domain Names | `bookstack.conocimiento-lab.es` |
| Scheme | `http` |
| Forward Hostname | `bookstack` |
| Forward Port | `80` |
| SSL | Request a new certificate + Force SSL |

### 6. Primer acceso

BookStack crea un usuario inicial por defecto. **Hay que cambiar su correo y contraseña inmediatamente** desde *Ajustes → Usuarios*.

## 🧪 Comprobación

- [x] `https://bookstack.conocimiento-lab.es` abre con candado.
- [x] Se puede iniciar sesión y crear un libro.
- [x] El contenedor se reinicia solo tras reiniciar el servidor.

## 📌 Uso básico

1. Crear un **Estante** (opcional) para agrupar libros.
2. Crear un **Libro** y dentro **Capítulos** y **Páginas**.
3. Al editar una página, elegir el editor Markdown desde el menú del editor.
4. Los diagramas Mermaid se activan añadiendo su script en *Ajustes → Personalización → HTML personalizado de cabecera*.

> Los errores que aparecieron durante este despliegue están en el [registro de errores](/en/errores/despliegue).
{.is-success}
Your content here