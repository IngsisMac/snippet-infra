# snippet-infra

Repositorio de infraestructura, configuración de Docker Compose y Reverse Proxy NGINX para **Snippet Playground (TP2)**.

## Topología del Stack

```mermaid
graph TD
    Client[Cliente / Navegador] -->|Puerto 80/443| Gateway[NGINX Gateway]

    subgraph EdgeNet ["edge-net (L7 Gateway + Servicios Expuestos)"]
        Gateway -->|"/"| UI[snippet-ui:80]
        Gateway -->|/api/snippets| SnippetSvc[snippet-service:8080]
        Gateway -->|/api/permissions /api/users| PermSvc[snippet-permission-service:8081]
    end

    subgraph InternalNet ["internal-net (Servicio a Servicio + Egress Auth0/NR)"]
        SnippetSvc -->|/internal| PermSvc
        SnippetSvc -->|/runner| RunnerSvc[snippet-runner-service:8082]
        SnippetSvc -->|/v1/asset| AssetSvc[snippet-asset-service:8083]
    end

    subgraph RedisNet ["redis-net (internal: true)"]
        SnippetSvc -.-> Redis[(Redis 7)]
        PermSvc -.-> Redis
        RunnerSvc -.-> Redis
    end

    subgraph SnippetsDBNet ["snippets-db-net (internal: true)"]
        SnippetSvc --> SnippetsDB[(PostgreSQL: snippets_db)]
    end

    subgraph PermDBNet ["permissions-db-net (internal: true)"]
        PermSvc --> PermDB[(PostgreSQL: permissions_db)]
    end

    subgraph AssetNet ["asset-storage-net (internal: true)"]
        AssetSvc --> Azurite[(Azurite / Azure Blob)]
    end
```

## Servicios Orquestados

1. **`snippets-db`**: PostgreSQL 16 para metadata de snippets, estados y test cases (`snippets_db`).
2. **`permissions-db`**: PostgreSQL 16 para ownership, compartir y configuraciones de reglas de linteo/formateo (`permissions_db`).
3. **`redis`**: Redis 7 para colas y streams de eventos de reprocesamiento asincrónico.
4. **`snippet-service`**: Microservicio Spring Boot de metadata y test cases.
5. **`snippet-permission-service`**: Microservicio Spring Boot de usuarios (directorio para compartir), ownership y reglas.
6. **`snippet-runner-service`**: Microservicio aislado con el motor de PrintScript (sin puertos expuestos al host). Exige JWT en todas sus rutas: solo lo alcanza `snippet-service` con el token M2M, así que el stack necesita `AUTH0_M2M_ENABLED=true` para crear o ejecutar snippets.
7. **`snippet-asset-service`**: servicio provisto por la cátedra (fork en `IngsisMac/snippet-asset-service`; la implementación propia anterior quedó en la rama `custom-local`). Guarda el contenido crudo de cada snippet en Azurite (`AZURE_HOST`).
8. **`gateway`**: NGINX Reverse Proxy. Rutea solo `/api/snippets`, `/api/permissions`, `/api/users` y la UI; responde `403` a `/runner`, `/internal` y `/v1/asset`, que son rutas de servicio a servicio.

## Requisitos Previos

- Docker Engine (versión 24+) y Docker Compose (`docker compose` v2).
- Java 21 & Gradle (para compilar los microservicios backend Spring Boot).

## Configuración pública del login de la UI

En `ui-config/dev.json` y `ui-config/prod.json` defino el dominio de Auth0, el client ID de la SPA y la audiencia de la API. Inicialicé ambos archivos con la configuración pública que tenía el Dockerfile. Antes del primer deploy compruebo que coincidan con la SPA registrada para cada ambiente. Compose monta el archivo de Dev. El deploy modular monta el del ambiente como Docker config y usa el hash del archivo para actualizarlo cuando cambia. Al usar el manifiesto anterior `docker-stack.yml` a mano, selecciono el ambiente con `UI_AUTH_ENV` y doy un nombre nuevo a `UI_AUTH_CONFIG_ID` cuando cambia el contenido.

## Secrets de los stacks de Swarm

Antes del primer deploy modular de cada ambiente, cargo los cinco secrets con un contexto Docker conectado al manager correspondiente. Uso los valores de ese ambiente. Para PostgreSQL uso la contraseña del rol existente si el volumen ya está inicializado.

| Nombre en Swarm | Contenido |
|---|---|
| `postgres_password` | Contraseña de PostgreSQL, sin salto de línea final |
| `auth0_m2m_client_id` | Identificador del cliente M2M, sin salto de línea final |
| `auth0_m2m_client_secret` | Secreto del cliente M2M, sin salto de línea final |
| `newrelic_yml` | Archivo YAML del agente Java con `common.license_key` |
| `newrelic_infra_yml` | Archivo YAML del agente de infraestructura con `license_key` en la raíz |

Con `docker --context <contexto> secret ls --format '{{.Name}}'` compruebo los nombres. Para cada uno que falta, uso `docker --context <contexto> secret create <nombre> -` y suministro el contenido por entrada estándar desde una fuente protegida. Los manifiestos de `stacks/` declaran estos secrets como externos y los montan en los servicios que los necesitan.

Para rotar un valor creo un secret con nombre versionado, cambio su referencia en todos los servicios que lo consumen y conservo la ruta de montaje. Coordino el cambio con el proveedor de la credencial y retiro el secret anterior después de verificar el despliegue. En PostgreSQL también actualizo la contraseña del rol en las bases ya inicializadas.

## Pasos para Ejecución Local

### 1. Compilar los JARs de los microservicios backend

Los Dockerfiles de los microservicios Spring Boot (`snippet-service`, `snippet-permission-service`, `snippet-runner-service`, `snippet-asset-service`) utilizan imágenes de ejecución livianas (`eclipse-temurin:21-jre-alpine`) que empaquetan el artefacto compilado `build/libs/app.jar`.

Para compilar todos los microservicios con un solo paso:

```bash
./build-all.sh
```

### 2. Configurar Variables de Entorno (obligatorio)

Los backends validan los JWT de Auth0 contra el tenant y la audience configurados, así que
hace falta un `.env` antes de levantar el stack:

```bash
cp .env.example .env
```

Completar `AUTH0_ISSUER_URI` y `AUTH0_AUDIENCE`. Para que `snippet-service` llame a
`permission-service` y `runner-service` con token propio, poner `AUTH0_M2M_ENABLED=true` y las
credenciales de la Application machine-to-machine de Auth0.

### 3. Levantar el Stack Completo

```bash
docker compose up --build
```

> `--build` reconstruye las imágenes, pero **no recompila Kotlin**: cada Dockerfile copia el
> `build/libs/app.jar` que ya existe. Después de tocar código de un servicio hay que volver a
> correr `./build-all.sh` (o `./gradlew bootJar` en ese servicio) antes de `docker compose up
> --build`, o la imagen sale con el jar viejo.

El Gateway NGINX quedará accesible en:
- **Frontend Web**: [http://localhost:8080](http://localhost:8080)
- **API Snippets**: [http://localhost:8080/api/snippets](http://localhost:8080/api/snippets)
- **API Permissions**: [http://localhost:8080/api/permissions](http://localhost:8080/api/permissions)
- **API Users** (directorio para compartir): [http://localhost:8080/api/users](http://localhost:8080/api/users)
- **Gateway Health**: [http://localhost:8080/health](http://localhost:8080/health)

### 4. Detener el Stack

```bash
docker compose down
```

Para reiniciar borrando volúmenes de persistencia:

```bash
docker compose down -v
```

## Cumplimiento de Decisiones de Cátedra (ADRs)

- **D7 (Aislamiento del runner y segmentación de subnets)**: `snippet-runner-service` y `snippet-asset-service` viven únicamente en `internal-net` (y sus redes de datos), sin puertos expuestos al host ni presencia en `edge-net` (el `gateway` ni siquiera tiene ruta L3/L4 hacia ellos, además de rechazar con `403 Forbidden` `/runner`, `/internal` y `/v1/asset`). Todas las bases de datos y colas (`snippets-db`, `permissions-db`, `azurite`, `redis`) están aisladas en subnets dedicadas con `internal: true`.
- **CORS**: se fuerza en el `SecurityFilterChain` de cada microservicio Spring Boot (`SecurityConfig.kt` + `CORS_ALLOWED_ORIGINS`, nunca `*`, `allowCredentials = false` porque el JWT viaja en `Authorization: Bearer`), y NGINX actúa como proxy transparente preservando `Origin` y headers `Access-Control-*`. En producción el navegador opera same-origin detrás de `gateway`.
- **D8 (API interna de permisos)**: los endpoints que aceptan un `userId` explícito (`/internal/permissions`, `/internal/rules`) y el storage de assets (`/v1/asset`) solo se alcanzan desde la red interna; NGINX los bloquea con `403`.
- **Producción Frontend React**: `snippet-ui` utiliza un build de producción multi-stage empaquetado y servido a través de `nginx:1.27-alpine` (el uso de `devServer` o `npm run dev` está prohibido por la cátedra).
- **Streams Asincrónicos**: Los microservicios se conectan a Redis en el puerto `6379` sobre la red interna para procesamiento desacoplado de validación y linting.

