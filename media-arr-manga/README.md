# media-arr-manga

Stack para descargar y leer manga. Reutiliza Prowlarr, qBittorrent y `downloads-nfs` del stack `media-arr-books`.

## Componentes

| App | Imagen | Puerto | URL |
| --- | --- | --- | --- |
| Tankarr | `ghcr.io/renzodef/tankarr:latest` | 8787 | `https://tankarr.finalq.xyz` |
| Komga | `gotson/komga:latest` | 25600 | `https://komga.finalq.xyz` |

## Storage

- `manga-nfs` -> NFS `10.1.0.152:/data/exports/media/manga` (biblioteca CBZ, RWX).
- `downloads-nfs` -> PVC existente del stack de libros. Tankarr lo lee en `/downloads` (solo lectura).
- `tankarr-config` y `komga-config` -> `local-path`.
- Tankarr escribe en `/library` y Komga lee la misma carpeta en `/data`.
- qBittorrent guarda los torrents de Tankarr en `/downloads/tankarr`. Tankarr ve esa ruta como `/downloads/tankarr`.

## Prerrequisitos

Crear la carpeta en el servidor NFS:

```bash
mkdir -p /data/exports/media/manga
```

El secret `qbittorrent-credentials` del stack de libros ya se usa aca. Si no existe, consultar `media-arr-books/README.md`.

## Conexiones manuales (una vez)

### 1. qBittorrent

La URL y las credenciales vienen por variables de entorno desde el secret `qbittorrent-credentials`. En Tankarr verificar en **Settings -> Indexers & torrents -> qBittorrent** con **Test**.

- URL: `http://qbittorrent.media.svc.cluster.local:8080`

### 2. Prowlarr

En Prowlarr copiar la API key de **Settings -> General -> Security**.

En Tankarr: **Settings -> Indexers & torrents -> Prowlarr**

- URL: `http://prowlarr.media.svc.cluster.local:9696`
- API Key: la de Prowlarr.
- Activar Prowlarr y guardar.

### 3. Biblioteca de Tankarr

En Tankarr: **Settings -> General -> Root Folder** o el asistente inicial.

- Root folder: `/library`
- Idioma por defecto: `es`. Idiomas de busqueda: `en,es,es-la`.

### 4. Komga

En el primer inicio crear el usuario administrador. Despues crear una biblioteca:

- Tipo: **Manga** (o **Book** si se mezclan formatos).
- Folder: `/data`.

En Komga: **Account -> API keys**, crear una key para Tankarr.

### 5. Tankarr -> Komga

En Tankarr: **Settings -> Reader**

- Reader: **Komga**
- Public URL: `https://komga.finalq.xyz`
- Internal URL: `http://komga.media.svc.cluster.local:25600`
- API Key: la key de Komga.

Con esto Tankarr escanea Komga despues de cada importacion.

### 6. Fuentes

Opcional: en **Settings -> Sources** instalar el motor Suwayomi administrado y configurar un repositorio de extensiones. Usa alrededor de 1.5 GB de memoria cuando esta activo. Tambien se pueden usar solo Prowlarr + qBittorrent.

## Notas

- Tankarr crea un login aleatorio en el primer inicio. Leerlo con:
  ```bash
  kubectl -n media logs deploy/tankarr | grep "created one"
  ```
- Tankarr corre como UID/GID 1000 y Komga corre como UID/GID 1000. Los archivos de `manga-nfs` deben permitir lectura y escritura al GID 1000.
- Todos los pods usan `nodeSelector: media-node=true` y `fsGroup: 1000`.
