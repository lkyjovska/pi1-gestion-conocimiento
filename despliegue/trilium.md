---
title: Despliegue de Trilium
description: Trilium Notes en Docker tras Nginx Proxy Manager, con HTTPS
published: true
date: 2026-12-13T00:00:00.000Z
tags: 
editor: markdown
dateCreated: 2026-12-13T00:00:00.000Z
---

# Despliegue de Trilium

**Trilium Notes** (TriliumNext) es una aplicación de notas jerárquicas para uso personal. Se despliega en un solo contenedor con base de datos integrada.

Dirección: <https://trilium.conocimiento-lab.es>

## Arquitectura

```mermaid
graph LR
A[Navegador] --> B[Nginx Proxy Manager]
B --> C[Contenedor trilium]
C --> D[Volumen trilium_data]
```

## 1. DNS

En Nominalia: registro **A** `trilium` hacia `51.83.240.37` (TTL 1 h). Comprobación desde el PC:

```
nslookup trilium.conocimiento-lab.es 8.8.8.8
```

## 2. Stack de Docker (en sauron)

```
mkdir -p ~/stacks/trilium && cd ~/stacks/trilium
docker network ls | grep proxy
nano docker-compose.yml
docker compose up -d
docker logs trilium
```

El archivo `docker-compose.yml` está en la carpeta `compose/` del repositorio (`trilium-docker-compose.yml`):

- `image`: imagen oficial de TriliumNext.
- `volumes`: el volumen `trilium_data` guarda la base de datos.
- `networks`: red externa `proxy`, sin puertos publicados en el servidor.
- `restart: unless-stopped`: arranca solo tras reiniciar.

## 3. Nginx Proxy Manager

| Campo | Valor |
|---|---|
| Domain Names | trilium.conocimiento-lab.es |
| Forward Hostname / Port | trilium / 8080 |
| Block Common Exploits | Activado |
| Websockets Support | Activado |
| SSL | Certificado nuevo de Let's Encrypt, Force SSL, HTTP/2 |

## 4. Primer acceso

Se elige *Nueva base de conocimientos* y base vacía. **Trilium abre sin pedir contraseña:** hay que crearla enseguida en *Opciones → Contraseña*.

## 5. Contenido

Se importa un `.zip` de Markdown con clic derecho sobre una nota → *Importar a la nota…*. Los bloques Mermaid se dibujan con vista previa.

## Ventajas y límites

| Ventajas | Límites |
|---|---|
| Un contenedor, sin base de datos externa | Un único usuario, sin permisos por nota |
| Árbol de notas, colores y enlaces | No sincroniza con Git |
| Importa Markdown y Mermaid | Sin contraseña inicial |
