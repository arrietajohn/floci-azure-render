# Floci-Azure en Render (Backend + Consola Web Open-Source)

Repositorio mínimo para desplegar **[Floci-AZ](https://github.com/floci-io/floci-az)** (emulador open-source de Microsoft Azure, licencia MIT, basado en Quarkus Native) y su consola web **[Floci UI](https://github.com/floci-io/floci-ui)** en el plan gratuito de Render.

## Archivos incluidos

- **`Dockerfile`**: empaqueta `floci/floci-az:latest` en modo memoria (`FLOCI_AZ_STORAGE_MODE=memory`), desactivando los servicios que requieren `/var/run/docker.sock` en Render (`ui`, `functions`, `search.engine`) y manteniendo activos los servicios HTTP/REST in-process (Blob, Queue, Table, Cosmos DB NoSQL, Key Vault, App Configuration, ARM, Event Grid, Service Bus/Event Hubs HTTP, Entra ID, entre otros).
- **`render-start.sh`**: conecta las variables dinámicas de Render (`$PORT` y `$RENDER_EXTERNAL_HOSTNAME`) con `QUARKUS_HTTP_PORT`, `FLOCI_AZ_PORT`, `FLOCI_AZ_BASE_URL` y `FLOCI_AZ_HOSTNAME` antes de invocar el entrypoint oficial.
- **`Dockerfile.ui`**: empaqueta `floci/floci-ui:latest` preconfigurado para Azure (`FLOCI_CLOUD=azure`), listo para desplegarse en un segundo workspace de Render apuntando a `FLOCI_AZURE_ENDPOINT` y `FLOCI_INFO_URL`.

## Endpoints de verificación

- Backend Emulador:
  - `/_floci/health` (salud del servicio)
  - `/_floci/info` (manifiesto del emulador y servicios activos)
  - `/ready` (estado de disponibilidad)
- Consola Web (`Dockerfile.ui`):
  - `/api/health` (salud del servidor de la consola)
