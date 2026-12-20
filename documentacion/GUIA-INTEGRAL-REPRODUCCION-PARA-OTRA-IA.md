# EntradasYa Hackers: guía integral para reproducir el proyecto con otra IA

Fecha de elaboración: **18 de diciembre de 2026**. Actualización de respaldo y retiro: **20 de diciembre de 2026**. Documento de transferencia basado en el código y los scripts de esta carpeta, los contratos de API y las evidencias de las implementaciones local, Docker y Azure. Esta revisión documental no vuelve a ejecutar la aplicación ni a consultar Azure.

## 1. Cómo entregar este documento a otra IA

Copiar este mensaje junto con el documento y proporcionar acceso al repositorio:

> Lee esta guía completa y el código antes de modificar nada. Tu objetivo es reproducir EntradasYa: una web React/TypeScript y siete servicios Node.js/Express/TypeScript, seis bases PostgreSQL, Nginx, Mailpit, ocho imágenes de aplicación optimizadas, pipelines de seguridad y despliegue en AKS. Conserva el contrato OpenAPI, las reglas de concurrencia e idempotencia, los nombres de los componentes y los datos existentes. Primero identifica si se trata de una instalación nueva o de recuperar una existente. Comprueba las herramientas y el estado real del entorno. Usa los scripts del repositorio y Docker CLI, sin introducir Compose ni otros servicios por iniciativa propia. Genera secretos nuevos únicamente para instalaciones nuevas; no copies secretos ni autorizaciones de otra cuenta. Verifica cada etapa y entrega evidencia real, distinguiendo resultados actuales de históricos. Si algo no está disponible, identifica el bloqueo sin inventar resultados ni desactivar controles para conseguir un estado verde. Configura recursos facturables y permisos cloud solo dentro del alcance autorizado por el propietario actual. Una reconstrucción desde cero debe respetar las interfaces y criterios de aceptación de esta guía. Azure fue retirado: prioriza la reproducción local y no crees recursos cloud sin una nueva autorización expresa del propietario.

### Tres objetivos distintos

| Objetivo | Material necesario | Resultado esperado |
| --- | --- | --- |
| Instalar una copia nueva | Repositorio completo, herramientas y secretos nuevos | Mismo comportamiento con bases y datos demo nuevos |
| Recuperar una instalación | Repositorio, backups de bases/archivos y sus secretos originales | Conservar usuarios, compras, entradas e ingresos |
| Recuperar exactamente artefactos antiguos | Commit, lockfile y archivos de imágenes o digests todavía disponibles | Mismos artefactos históricos, sin reconstruirlos arbitrariamente |

Este documento permite explicar y reconstruir el comportamiento. Para una copia fiel del código, interfaz, SQL, fotografías y binarios, hay que obtener los archivos del repositorio. Una descripción no permite recuperar por sí sola fotografías, secretos o bases privadas que no se hayan proporcionado. Dos compilaciones pueden producir digests distintos por cambios en paquetes y metadatos de construcción.

## 2. Repositorios, versiones y precedencia de fuentes

- Repositorio del equipo: <https://github.com/masterkof2021/proyecto-entradas-ya-hackers>.
- Origen funcional: <https://github.com/borysinho/cao-entradas-ya-v1>.
- Carpeta de trabajo: `<CARPETA_DEL_PROYECTO>`; adaptar la ruta al equipo receptor.
- Integración del despliegue: [PR #2](https://github.com/masterkof2021/proyecto-entradas-ya-hackers/pull/2), fusionado en `main` mediante el commit `b31df1c5d9a6a0d117b4596c10e761d91d23874c`.
- Revisión con despliegue cloud aprobado: `9e059a9b41d732084eb0229319793878b7b55ffd`. El merge y los cambios documentales posteriores no equivalen a haber desplegado otra revisión.
- [Pipeline cloud aprobado](https://github.com/masterkof2021/proyecto-entradas-ya-hackers/actions/runs/50275157815).

Para recuperar esta base concreta:

```bash
git clone https://github.com/masterkof2021/proyecto-entradas-ya-hackers.git
cd proyecto-entradas-ya-hackers
git checkout b31df1c5d9a6a0d117b4596c10e761d91d23874c
npm ci
```

Ese checkout queda en detached HEAD; crear una rama de trabajo antes de editar. Para trabajar sobre la evolución posterior, usar `main` y registrar el SHA realmente obtenido. No asumir que la ruta Windows, las herramientas privadas o los recursos Azure existen en otro equipo.

Precedencia para resolver diferencias: instrucciones actuales del propietario, código/contrato/lockfile del commit elegido, evidencias fechadas y luego documentos históricos. Los documentos antiguos de requisitos excluían Docker y Kubernetes porque describían la primera etapa; esas exclusiones no representan el alcance final. Las guías de diciembre anteriores al despliegue también conservan versiones y estados históricos.

### Estado operativo actualizado tras el respaldo y retiro

El **20 de diciembre de 2026**, por autorización del propietario, se respaldaron y verificaron los datos en su PC y se eliminó la infraestructura de EntradasYa en Azure. Se confirmó la ausencia de AKS, ACR, identidad del proyecto, discos, IP y balanceador, así como de los grupos dedicados. Los recursos ajenos al proyecto se conservaron.

El respaldo privado, fuera de Git, contiene código/historia, siete dumps PostgreSQL restaurados de prueba, una portada, cuatro PDF, diez imágenes OCI, Secrets efectivos e instrucciones de restauración. Consultar LEEME-RESTAURACION.md, BACKUP-VERIFICADO.json y RETIRO-AZURE.json dentro de esa carpeta. No compartir sus claves ni subir el respaldo a GitHub.

`AZURE_DEPLOY_ENABLED=false`, `ENABLE_TENABLE=false` y `ENABLE_CYBERLENS=false` permanecen configurados. Los estados Running/Stopped y la URL de los informes del despliegue anterior son históricos. El clúster ya no existe: session.ps1 start no lo recrea. Para volver a usar Azure hace falta autorización de gastos, aprovisionar infraestructura nueva y restaurar datos/configuración. Puede aparecer facturación retrasada de consumos anteriores al retiro.

El [informe público del respaldo y retiro](RESPALDO-Y-RETIRO-DE-AZURE.md) contiene solo el resumen de verificaciones. La sección 22 explica cómo recuperar la instalación a partir de los archivos privados, que no forman parte de GitHub.

## 3. Propósito funcional y alcance académico

EntradasYa es una aplicación de venta de entradas con pagos simulados y correo capturado en Mailpit. Permite publicar eventos con sectores y cupos, comprar entradas, descargar PDF con QR y registrar un único ingreso por entrada.

| Actor | Funciones |
| --- | --- |
| Visitante | Ver cartelera y eventos publicados; registrarse |
| Cliente | Comprar, consultar sus órdenes y descargar sus propias entradas |
| Organizador | Crear/editar sus eventos, subir portadas, administrar sectores, publicar/cancelar y consultar ventas |
| Portero | Seleccionar evento, leer QR por cámara o introducir código y consultar admisiones |

Ampliaciones solicitadas: pipelines, escaneos de seguridad, imágenes optimizadas y Kubernetes en Azure. No se requieren RabbitMQ, Redis, MinIO, S3, una pasarela de pago real ni correo externo para reproducir esta implementación.

Contexto de clase ya resumido en el repositorio:

- [Screencast](https://app.screencast.com/DqDHOm2bEeFsS?conversation=66RZvuHomajMItiw9k4Vio), objetivos alrededor de 28:13–29:40: adaptar los servicios propios, Deployments y Services, clúster cloud y presentación grabada del equipo. Véase [resumen de objetivos](../docs/objetivos-clase-screencast.md).
- [Google Drive](https://drive.google.com/file/d/14NuRkunD_Z4MmruMKdy3HSwYw9l1sWGr/view), 22:00–2:31:00: Pods, controladores, recursos, sondas, Services y despliegue. Véase [contexto de Drive](../docs/contexto-clase-drive.md).
- Drive se revisó mediante faster-whisper `small`, CPU int8, español, audio mono de 16 kHz. Screencast dispone de resumen de transcripción automática. Esas transcripciones no son una verificación manual completa del video ni una fuente para copiar comandos sin contrastarlos.
- La entrega académica incluye integrantes y enlace del video, realizada por el líder. Confirmar el plazo vigente en la plataforma; no reutilizar automáticamente fechas históricas.

## 4. Arquitectura y tecnologías

```mermaid
flowchart LR
  B[Navegador React] --> W[Nginx / web]
  W --> A[auth]
  W --> E[events]
  W --> O[orders]
  W --> T[tickets]
  W --> C[checkin]
  O --> E
  O --> P[payments]
  O --> T
  O --> N[notifications]
  C --> T
  N --> M[Mailpit SMTP]
  A --> DB[(PostgreSQL: seis bases)]
  E --> DB
  O --> DB
  P --> DB
  T --> DB
  C --> DB
```

Hay **ocho componentes de aplicación**: una web y siete backends. PostgreSQL y Mailpit son dos apoyos adicionales. En Docker normalmente son diez contenedores. En AKS hay nueve Deployments —web, siete backends y Mailpit— y un StatefulSet PostgreSQL; con dos réplicas web se verificaron once Pods de aplicación.

| Servicio | Puerto interno | Persistencia | Responsabilidad y dependencias |
| --- | ---: | --- | --- |
| web | 8080; TLS AKS 8443 | Sin base | React estático y proxy Nginx a las APIs públicas |
| auth | 3001 | `auth_db` | Registro, login, JWT y roles |
| events | 3002 | `events_db` y portadas | Eventos, sectores, reservas, disponibilidad y Sharp |
| orders | 3003 | `orders_db` | Orquestación HTTP hacia events, payments, tickets y notifications |
| payments | 3004 | `payments_db` | Pago determinista por orden |
| tickets | 3005 | `tickets_db` y PDF | Emisión, códigos opacos, PDF/QR y lookup interno |
| notifications | 3006 | Sin base propia | SMTP hacia Mailpit |
| checkin | 3007 | `checkin_db` | Lookup en tickets, ingreso único y contador |
| postgres | 5432 | Seis bases | Una instancia, usuarios separados por servicio |
| mailpit | 1025 SMTP; 8025 UI/API | Depende del entorno | Captura de correos ficticios |

Base tecnológica del código: Node.js >=24, TypeScript estricto, módulos ESM, Express 5, React 19, PostgreSQL, Nginx, `pg`, `jsonwebtoken`, Ajv, YAML, Sharp, PDFKit, QRCode, jsQR y Nodemailer. Esbuild construye la web y los bundles backend. `package-lock.json` fija las dependencias npm; instalar con `npm ci`. No reemplazar el lockfile por versiones supuestas.

No hay comunicación directa entre bases de servicios desde la lógica de negocio. El aprovisionador/seed puede consultar el ID del organizador como tarea administrativa; no debe convertirse en acceso cruzado permanente desde events.

## 5. Mapa del repositorio

```text
package.json / package-lock.json / tsconfig.json / .nvmrc
services/
  auth/ events/ orders/ payments/ tickets/ notifications/ checkin/
    index.ts, README.md, .env.example, Dockerfile
    *.sql en los seis servicios persistentes
  events/images.ts
shared/
  api.ts          contrato, validación, identidad, errores y logs
  contracts.ts    tipos compartidos
  config.ts       lectura de entorno
  db.ts           conexiones y transacciones
  http.ts         llamadas internas y validación de respuesta
  smtp.ts         integración SMTP
  editorial-events.ts  nueve eventos demo y atribuciones
web/
  src/            React, estilos y cliente HTTP
  public/         portadas demo y recursos públicos
  Dockerfile, nginx.docker.conf, nginx.production.conf
docker/
  build-backend.mjs, runtime-entry.mjs, healthcheck.mjs
  minimal-rootfs.sh, http-health.c, seed-events.mjs
  Dockerfile.postgres.azure, Dockerfile.mailpit.azure
scripts/
  service.ts, local.ts, start-local.ts, nginx.ts, build-web.ts
  setup-wsl.sh, presentacion-wsl.sh, seed-events.ts
  docker-local.mjs, docker-names.mjs, verify-docker.mjs
  benchmark-docker.mjs, report-optimization.mjs, scan-docker-local.mjs
  verify-base.ts, verify-web.ts
  security/       escáneres, proveedores opcionales y verificadores
  azure/          preflight, identidad, manifiestos, TLS, despliegue y sesiones
.github/workflows/  seguridad y workflows reutilizables
security/grype.yaml  excepciones limitadas documentadas
docs/openapi.yaml    contrato utilizado por código y builds
docs/                diseño, operación, contexto e informes
k8s/README.md        explicación del generador de manifiestos
documentacion/       documentos de transferencia y presentación
INICIAR.cmd / DETENER.cmd
INICIAR-DOCKER.cmd / DETENER-DOCKER.cmd
```

No eliminar `docs/openapi.yaml`: el runtime de desarrollo lo consume y el build genera validadores a partir de él. `web/dist` y `.build` son salidas regenerables. `.local`, `node_modules`, entornos privados y datos no son material que deba publicarse.

## 6. Modelo de datos y migraciones

Cada servicio persistente utiliza `<servicio>_db` y el rol `<servicio>_app`, sin privilegios de superusuario, creación de bases o creación de roles. Revocar `CONNECT` de `PUBLIC` sobre las bases de aplicación y conceder únicamente el acceso requerido. La instancia administrativa se usa para aprovisionar, no como conexión de todos los servicios.

| Base | Tablas y campos esenciales | Invariantes |
| --- | --- | --- |
| auth | `users`: id, name, email, password_digest, role | Email único y normalizado a minúsculas; digest hexadecimal MD5 de 32 caracteres; roles válidos |
| events | `events`: organizador, nombre, fecha, lugar, imagen, descripción, estado; `sectors`: evento, nombre, precio, capacidad; `reservations`: order_id, evento, sector, cantidad, snapshot JSONB, released | Reserva única por orden; precio/capacidad positivos; cantidad 1–6; relación compuesta sector/evento |
| orders | `orders`: cliente, clave/hash de idempotencia, evento/sector/cantidad, snapshot, organizador, monto, estados y failure_code | Único `(customer_id,idempotency_key)`; conservar progreso y precio reservado |
| payments | `payments`: order_id, monto, moneda, hash de solicitud, fecha, estado | Una transacción por orden; BOB; approved/declined |
| tickets | `ticket_batches`: orden, cliente, evento, request JSONB y ready; `tickets`: id, orden, ordinal, code | Código único; único `(order_id,ordinal)`; no exponer lote incompleto |
| checkin | `admissions`: ticket_id, event_id, gatekeeper_id, admitted_at | ticket_id es clave primaria: un solo ingreso |

Las claves entre servicios son identificadores opacos y snapshots; no son foreign keys entre bases. Dentro de una base sí se conservan relaciones y restricciones SQL. IDs públicos: UUID; fechas: ISO 8601 con zona; montos: enteros en unidades menores de **BOB**, nunca cálculos monetarios con floats.

Ejemplo: `unitPriceMinor=7500` representa **Bs 75,00**. Un sector de capacidad seis debe aceptar como máximo seis entradas reservadas activas, aunque se reciban solicitudes concurrentes.

Aplicar los SQL reales en orden, incluidos `auth/002-user-invariants.sql` y `events/002-reservation-sector.sql`. El historial se almacena en `schema_migrations`; el runtime de contenedores usa una transacción y un advisory lock para evitar migraciones simultáneas. No sustituir migraciones por recrear las tablas de una instalación existente.

## 7. Reglas de negocio que deben preservarse

### Eventos y reservas

- Estados: `draft`, `published`, `cancelled`. Publicar exige al menos un sector. Cancelar es terminal, retira de cartelera y bloquea nuevas reservas.
- Editar únicamente como organizador propietario. No reducir capacidad por debajo de las reservas activas.
- Disponibilidad = capacidad menos reservas no liberadas, incluidas las correspondientes a compras pagadas.
- Reservar y liberar con transacciones y bloqueos. Misma orden/mismos datos devuelve la reserva original; distintos datos producen conflicto. Liberar una reserva es idempotente y no devuelve el cupo dos veces.
- El snapshot conserva evento, sector, fecha, lugar, organizador y precio. Las ediciones posteriores del catálogo no deben cambiar el monto ni el PDF de compras ya efectuadas.

### Compra, pago y reintentos

1. El cliente envía `POST /api/orders`, JWT y `Idempotency-Key` UUID con evento, sector, cantidad, correo destinatario y cuatro dígitos ficticios de pago.
2. Orders persiste `pending` y un hash del cuerpo. La clave es única por cliente; reutilizarla con otro cuerpo produce `409 IDEMPOTENCY_CONFLICT`.
3. Un advisory lock por orden permite que un solo ejecutor avance. Los demás intentos observan el avance guardado.
4. Se reserva en events. La falta de cupo o un evento no disponible produce rechazo de negocio, no una compra pagada.
5. Payments devuelve el resultado original por orden. `0000` rechaza; `1234` sirve para aprobar. No se usa una tarjeta real.
6. Ante rechazo definitivo, liberar cupo y guardar `rejected`. Ante aprobación, guardar `paid` antes de emitir entradas.
7. Tickets emite exactamente una entrada por unidad. Guardar cada PDF mediante temporal y rename; conservar códigos e IDs al reintentar. Publicar el lote solo cuando esté listo completo.
8. Orders registra la emisión y después intenta notificar. Marcar correo `unknown` antes del envío; `sent` o `failed` cuando se conoce el resultado. Un timeout indeterminado no debe generar correos duplicados mediante reintento ciego.

Estados independientes:

| Campo | Valores |
| --- | --- |
| status | pending, paid, rejected, cancelled |
| ticketStatus | not_started, pending, ready |
| notificationStatus | not_started, unknown, sent, failed |

Una caída técnica no equivale a pago rechazado. Conservar el último paso confirmado; repetir el POST original con la misma clave y cuerpo puede reanudarlo. GET de una orden consulta, no ejecuta pasos. Una compra pagada conserva entradas aunque falle el correo. La v1 no incluye expiración automática de reservas pendientes ni reembolsos.

### PDF, imágenes e ingreso

- Tickets genera códigos aleatorios opacos; el QR contiene ese código, no credenciales ni información de tarjeta. PDFKit dibuja datos del evento y QRCode genera su imagen.
- Solo el cliente titular lista/descarga sus entradas. Checkin consulta el código por endpoint interno autenticado.
- Checkin compara el evento elegido y realiza una inserción protegida por clave única. Bajo concurrencia, solo un intento puede aceptar el mismo ticket.
- Rechazos de negocio: `INVALID_CODE`, `WRONG_EVENT`, `ALREADY_USED`; este último incluye la hora del primer ingreso. El contador se calcula sobre admisiones guardadas.
- El upload acepta JPEG, PNG y WebP de hasta 5 MiB, limita decodificación a 24 millones de píxeles y rechaza múltiples páginas. Sharp rota, limita a 1920×1920 sin agrandar y codifica WebP a calidad 88. El nombre se deriva del hash y la escritura evita duplicados.
- La cancelación posterior de un evento no elimina las compras ni invalida automáticamente entradas ya emitidas para checkin.

## 8. Contrato de API

Fuente exacta de cuerpos, esquemas y respuestas: [OpenAPI](../docs/openapi.yaml), [convenciones](../docs/api.md) y [tipos](../shared/contracts.ts). Ajv valida entradas y las respuestas internas relevantes; no basta con implementar rutas de igual nombre con formatos distintos.

| Método y ruta pública | Acceso / función |
| --- | --- |
| POST `/api/auth/register` | Registro de cliente; responde 201 |
| POST `/api/auth/login` | Devuelve token y user |
| GET `/api/events` | Cartelera; `{items:[...]}` |
| GET `/api/events/{eventId}` | Detalle publicado |
| GET `/api/events/mine` | Eventos propios del organizador |
| POST `/api/events` | Crear evento; 201 |
| PUT `/api/events/{eventId}` | Editar evento propio |
| PUT `/api/events/{eventId}/status` | Publicar/cancelar |
| POST `/api/events/{eventId}/sectors` | Crear sector; 201 |
| PUT `/api/events/{eventId}/sectors/{sectorId}` | Editar sector |
| POST `/api/events/images` | Upload JSON `{content:base64}`; 201 `{imagePath}` |
| GET `/api/events/images/{imageId}` | Imagen pública WebP |
| POST `/api/orders` | Comprar/reanudar; JWT cliente e Idempotency-Key |
| GET `/api/orders` | Órdenes del cliente; items |
| GET `/api/orders/{orderId}` | Estado guardado de su orden |
| GET `/api/orders/sales/{eventId}` | Ventas e ingresos del organizador |
| GET `/api/tickets` | Entradas del titular; items |
| GET `/api/tickets/{ticketId}/pdf` | Descarga autenticada application/pdf |
| POST `/api/checkins` | Portero; cuerpo eventId y code |
| GET `/api/checkins/{eventId}/count` | Contador del portero |

| Método y ruta interna | Consumidor permitido |
| --- | --- |
| PUT `/internal/events/reservations/{orderId}` | Orders reserva cupo |
| DELETE `/internal/events/reservations/{orderId}` | Orders libera cupo |
| PUT `/internal/payments/{orderId}` | Orders procesa pago |
| PUT `/internal/tickets/orders/{orderId}` | Orders emite lote |
| POST `/internal/tickets/lookup` | Checkin identifica código |
| POST `/internal/notifications/orders/{orderId}` | Orders envía confirmación |

Cada backend ofrece `GET /health` en su puerto. Nginx ofrece su salud web y no publica las rutas internas ni las APIs privadas de payments/notifications.

Ejemplo de compra, sin incluir un JWT real:

```http
POST /api/orders
Authorization: Bearer <JWT_DEL_CLIENTE>
Idempotency-Key: <UUID_NUEVO_PARA_ESTE_INTENTO>
Content-Type: application/json

{"eventId":"<UUID>","sectorId":"<UUID>","quantity":1,"recipientEmail":"cliente@example.test","paymentCode":"1234"}
```

La compra lista devuelve 200; en progreso, 202. Errores JSON: `{code,message}` y en rechazos de compra puede incluirse `orderId`. Principales estados: 400 entrada inválida, 401 sin sesión válida, 403 acceso insuficiente, 404 inexistente/privado, 409 conflicto, **422 PAYMENT_DECLINED**, 503 dependencia no disponible. Consultar luego la orden rechazada devuelve su representación con `status=rejected`. Payments internamente devuelve HTTP 200 para el resultado de negocio `declined`; no confundir ambos niveles.

Checkin responde HTTP 200 tanto para ingreso aceptado como para rechazo de negocio; usar `allowed` y `reason`, no solo el código HTTP. Una indisponibilidad técnica de tickets produce 503, no un ingreso aceptado ni una admisión persistida.

## 9. Frontend e identidad

React se organiza en `main.tsx`, `browse.tsx`, `account.tsx`, `organizer.tsx`, `gate.tsx`, `ui.tsx`, `api.ts` y `purchase.ts`. La selección de vista utiliza la ruta del navegador. Rutas principales: `/`, `/ingresar`, `/registro`, `/eventos/{id}`, `/mis-compras`, `/mis-compras/{id}`, `/mis-entradas`, `/organizar`, `/organizar/nuevo`, `/organizar/{id}` y `/ingreso`.

La cartelera tiene portada destacada/carrusel, búsqueda, categorías, tarjetas de eventos e imágenes demo. Usa estilos de `web/src/style.css` y tipografías Inter e Instrument Serif incluidas mediante paquetes. Conservar `web/public`, los nueve eventos de `shared/editorial-events.ts` y las atribuciones/licencias de sus fotografías. Los nombres de artistas y fechas de los ejemplos no significan ventas reales.

La sesión se guarda en `localStorage` como `entradasya.session`; se controla expiración y cambio entre pestañas. Los intentos de compra se conservan en `sessionStorage` por usuario/evento para reusar su clave y cuerpo. No generar una nueva clave automáticamente ante una respuesta indeterminada.

El JWT es HS256 de una hora, con `sub` y `role`. La UI oculta vistas por rol, pero el backend debe volver a comprobar rol, propiedad, firma y expiración. Auth conserva MD5 por el requisito académico heredado: **no es un esquema apto para contraseñas productivas**. Una evolución productiva exige migración deliberada y pruebas, no un cambio silencioso que invalide las cuentas existentes.

El portero puede usar jsQR con cámara o pegar/escribir el código. La cámara requiere permiso del usuario y un contexto seguro del navegador; mantener la alternativa manual. La política de permisos permite cámara del propio origen.

### Cuentas y recorrido de demostración

Estas cuentas son ficticias, creadas por el seed de auth; no son credenciales privadas del propietario:

| Rol | Correo | Contraseña demo |
| --- | --- | --- |
| Organizador | organizador@example.test | demo-entradasya |
| Portero | portero@example.test | demo-entradasya |
| Cliente | Registrarlo desde la web | Elegida para esa prueba |

Recorrido manual: abrir cartelera, registrar cliente, comprar una o dos unidades con `1234`, comprobar Mis compras/Mis entradas y descargar PDF; abrir Mailpit para confirmar el correo; entrar como portero y usar dos veces el código del mismo PDF; entrar como organizador para mostrar sectores, cupos y ventas. Repetir una compra con `0000` para demostrar rechazo y liberación de cupo. Mantener las cuentas conocidas únicamente en entornos demo autorizados; no presentarlas como configuración productiva segura.

## 10. Configuración y secretos

Variables comunes: `HOST`, `PORT`, `LOG_LEVEL`; `DATABASE_URL` solo en los seis servicios persistentes. Usar `.env.example` como esquema, no como credenciales finales.

| Variables | Uso |
| --- | --- |
| JWT_SECRET | Compartido por auth, events, orders, tickets y checkin |
| EVENTS_ORDERS_TOKEN | Orders → events |
| PAYMENTS_ORDERS_TOKEN | Orders → payments |
| TICKETS_ORDERS_TOKEN | Orders → tickets/emisión |
| NOTIFICATIONS_ORDERS_TOKEN | Orders → notifications |
| TICKETS_CHECKIN_TOKEN | Checkin → tickets/lookup; distinto del de emisión |
| EVENTS_URL, PAYMENTS_URL, TICKETS_URL, NOTIFICATIONS_URL | URLs internas usadas por orders; checkin usa TICKETS_URL |
| HTTP_TIMEOUT_MS | Timeout de dependencias HTTP; referencia actual 3000 ms |
| EVENTS_IMAGES_DIR | `/data/images` en contenedores |
| TICKETS_PDF_DIR | `/data/pdf` en contenedores |
| SMTP_HOST, SMTP_PORT, SMTP_FROM | Mailpit, 1025 y remitente ficticio |
| SMTP_TIMEOUT_MS | Referencia actual 2000 ms |
| WEB_BASE_URL | Origen público correcto para el enlace del correo |

En Docker se usan nombres DNS como `http://events:3002` y `postgres:5432`. En procesos locales se usan puertos loopback. En AKS se usan los nombres de Service del namespace. `localhost` dentro de un contenedor no es otro contenedor ni la máquina Windows.

Generadores privados: WSL/local usa el directorio de datos elegido; Docker usa `.local/docker/secrets.json` y `.env` derivados; AKS usa `.local/azure/runtime-secret.json` y el Secret `entradasya-runtime`. Los scripts generan secretos aleatorios y deben reutilizarlos con los volúmenes existentes. `scripts/azure/secrets.mjs` rechaza sobrescribir su archivo privado.

No incluir en esta transferencia claves reales, JWT, códigos QR activos, kubeconfig, claves TLS, secretos de proveedores, bases o contenido privado de `.local`. Recuperar una instalación exige transferir esos materiales por un canal seguro y separado, cuando el propietario lo autorice. La cuenta de otra IA no hereda el acceso a Azure/GitHub de esta instalación.

## 11. Reproducción local recomendada: Docker Desktop

Prerrequisitos: Git, Node.js >=24 y Docker Desktop activo en modo Linux. Ejecutar los comandos desde la raíz del repositorio. `npm ci` prepara las herramientas npm de desarrollo/verificación; las construcciones Docker instalan también sus dependencias en sus etapas de build.

```powershell
node --version
docker info
npm ci
node scripts/docker-local.mjs build
node scripts/docker-local.mjs start
node scripts/docker-local.mjs status
```

Abrir `http://localhost:18080` y Mailpit `http://localhost:18025`. En Windows, `INICIAR-DOCKER.cmd` construye las imágenes faltantes, inicia y abre la web; `DETENER-DOCKER.cmd` detiene conservando datos. Para detener desde terminal:

```powershell
node scripts/docker-local.mjs stop
```

El lanzador prepara red y apoyos, configura seis bases/usuarios, inicia backends, aplica migraciones/seed según el perfil y carga nueve eventos. `start` construye solo imágenes faltantes: después de modificar código, ejecutar `build` o `build <servicio>` antes de `start`. No esperar que usar una etiqueta existente reconstruya automáticamente su contenido.

Nombres de compatibilidad:

| Recurso | Nombre |
| --- | --- |
| Imágenes propias | `eya-win-web:local`, `eya-win-auth:local`, y equivalente para los otros seis backends |
| Contenedores | `eya-win-web`, `eya-win-auth`, etc.; apoyos `eya-win-postgres`, `eya-win-mailpit` |
| Red bridge | `entradasya-hackers` |
| Volúmenes | `entradasya-hackers-postgres`, `entradasya-hackers-images`, `entradasya-hackers-pdf`, `entradasya-hackers-mailpit` |
| Web | Host loopback 18080 → contenedor 8080 |
| Backends de diagnóstico | Host loopback 13001–13007 → 3001–3007 |
| Mailpit UI | Host loopback 18025 → 8025 |

PostgreSQL y SMTP no tienen un puerto host publicado por el lanzador normal. Los apoyos del perfil Docker local son `postgres:16-bookworm` y `axllent/mailpit:v1.33.1`, según `scripts/docker-names.mjs`; **son distintos de los apoyos endurecidos del pipeline Azure**. No conectar una versión mayor diferente de PostgreSQL al mismo volumen.

No ejecutar `docker system prune --volumes`, borrar los volúmenes del proyecto o cambiar sus nombres como solución de arranque. El script comprueba etiquetas de propiedad antes de actuar sobre contenedores existentes. Para migraciones de nombres revisar `scripts/migrate-docker-names.mjs` y la guía Docker antes de aplicarlas.

## 12. Alternativa local: Ubuntu/WSL sin Docker

El proyecto también conserva una instalación por procesos en Linux. En Windows, los lanzadores `INICIAR.cmd` y `DETENER.cmd` usan la distribución **Ubuntu-24.04**, no Docker.

En Ubuntu/WSL, dentro del clon:

```bash
bash scripts/setup-wsl.sh
bash scripts/presentacion-wsl.sh start
```

El instalador requiere permisos para instalar PostgreSQL, Nginx y utilidades; prepara Node.js, Mailpit, dependencias, bases, migraciones y eventos. Revisar el script antes de usarlo en una máquina administrada. Si las dependencias de sistema ya existen, dispone de `ENTRADASYA_SKIP_APT=1`.

Web normalmente en `http://localhost:8080`, alternativa 8088 si está ocupado; Mailpit en `http://localhost:8025`. Seguir la URL efectiva impresa. Datos en `$HOME/.local/share/proyecto-entradas-ya-hackers` del usuario Ubuntu cuando el código está en Windows; las bases no se guardan en NTFS. Las dependencias pueden estar allí con un enlace Linux `node_modules` desde el código.

```bash
bash scripts/presentacion-wsl.sh stop
bash scripts/presentacion-wsl.sh seed
bash scripts/presentacion-wsl.sh check
bash scripts/presentacion-wsl.sh browser
```

La prueba browser necesita Chromium y `pdftotext`. En Linux genérico, con herramientas instaladas, existen `npm run start:local` y `npm run stop:local`; variables útiles: `ENTRADASYA_LOCAL_DIR`, `ENTRADASYA_PG_PORT`, `PG_BIN`, `MAILPIT_BIN`, `NGINX_BIN`, `WEB_PORT`, `WEB_BASE_URL`. El supervisor utiliza `/proc` y `flock`: no asumir que funciona nativamente en PowerShell.

Los perfiles WSL, Docker y AKS mantienen datos y secretos independientes. No mezclar el `node_modules` de Windows con binarios nativos de Linux; reinstalar mediante el gestor del entorno correspondiente. Véanse [presentación local](../docs/presentacion-local.md) y [desarrollo local](../docs/desarrollo-local.md).

## 13. Imágenes optimizadas

Hay un Dockerfile por componente de aplicación. **El contexto de construcción es la raíz**, por ejemplo:

```bash
docker build -f services/auth/Dockerfile -t eya-win-auth:local .
docker build -f web/Dockerfile -t eya-win-web:local .
```

No construir desde la carpeta del servicio: se necesitan `shared`, lockfile, herramientas y OpenAPI. Los ocho Dockerfiles usan etapas de construcción y un runtime final `scratch`, sin shell, npm ni compiladores.

Implementación actual leída:

- Build Node `24.20.0-alpine3.23`, fijado por digest en los Dockerfiles.
- Etapa de archivos runtime Alpine 3.24 fijada por digest; Node runtime `24.24.0-r0`, bibliotecas seleccionadas y certificados.
- Web usa Nginx `1.30.9-r0`, módulo headers-more y un healthcheck C estático. Usuario final `101:101`; backends `1000:1000`.
- `docker/build-backend.mjs` compila validadores Ajv standalone y empaqueta código/dependencias por servicio. Conservar los archivos requeridos por Sharp, PDFKit y QRCode.
- `docker/minimal-rootfs.sh` copia ejecutables y bibliotecas necesarias mediante ldd, certificados, usuarios mínimos y metadatos de los paquetes realmente incluidos. Esos metadatos permiten escanear CVE aun sin apk/shell en runtime.
- El entrypoint backend ejecuta Node directamente. Para `exec`, usar comandos disponibles como `node`; `sh`, `bash`, `curl` o `npm` no deben darse por existentes dentro de estas imágenes.
- Docker impone readonly rootfs, sin capabilities, no-new-privileges, tmpfs, límites de memoria/CPU/PIDs y volúmenes solo donde se necesita escritura.

Actualizar versiones exige comprobar su disponibilidad, compatibilidad, bibliotecas nativas, escaneos y funcionamiento. No copiar indefinidamente versiones de este texto si el registro o los parches cambiaron.

Las mediciones históricas documentaron capas comprimidas de 7,2–37,9 MB y arranques de 244–708 ms con imágenes locales y dependencias disponibles. No son una promesa de las versiones actuales ni el tiempo total del despliegue AKS. Repetir `scripts/benchmark-docker.mjs` y consultar [informe de optimización](../docs/optimizacion-docker.md), [mediciones](../docs/mediciones-optimizacion.json) y `scripts/report-optimization.mjs` antes de publicar números nuevos.

## 14. Pipelines y seguridad

Workflow principal: `.github/workflows/security.yml`. Se ejecuta para push a `main`, pull requests y ejecución manual. Los PR no despliegan en Azure ni reciben las credenciales cloud por esa etapa.

Secuencia: npm ci → tipos/build web/pruebas → escaneos de fuente → ocho construcciones y verificación de runtime → escaneos de imágenes → artefactos `image.tar` aprobados → publicación ACR/despliegue cuando está habilitado → SHA/HTTPS/cabeceras → gate final.

| Herramienta | Alcance |
| --- | --- |
| Hadolint | Ocho Dockerfiles y dos apoyos Azure |
| Gitleaks | Secretos en historial/contenido; salida redactada |
| TruffleHog | Secretos sin contactar proveedores para verificar credenciales halladas |
| Semgrep | Auditoría de código |
| OSV-Scanner | Dependencias del lockfile |
| Checkov | Dockerfiles y manifiestos Kubernetes |
| Trivy | CVE en archivos de imágenes; también apoyos Azure |
| Grype | CVE de las ocho imágenes propias |
| Dockle | Configuración de las ocho imágenes propias |

Versiones de escáneres fijadas en `scripts/security/scan.mjs`: Hadolint 2.16.1, Gitleaks 8.30.1, Semgrep 1.189.0, Checkov 3.4.14, OSV 2.7.1, TruffleHog 3.100.1, Trivy 0.77.0, Grype 0.122.1 y Dockle 0.4.15. Trivy bloquea hallazgos de vulnerabilidades, Grype usa umbral `negligible`, Dockle y Hadolint bloquean desde warning, conforme al código de esta base.

**Tenable y CyberLens son opcionales** por decisión posterior del propietario. Variables `ENABLE_TENABLE=false` y `ENABLE_CYBERLENS=false` los desactivan. No exigir cuentas pagadas para reproducir el camino abierto ni afirmar que esos proveedores ejecutaron cuando están desactivados. Si se habilitan, su configuración real, errores y hallazgos forman parte del bloqueo. No sustituirlos por resultados simulados.

Las excepciones de Grype están limitadas por CVE, paquete, versión y namespace en `security/grype.yaml`, con justificación en [remediación](../docs/grype-remediacion.md). Revisar si siguen coincidiendo: un cambio de versión puede dejarlas inactivas. No excluir sqlite-libs, Ada o una severidad completa por comodidad.

Kubernetes conserva excepciones específicas `CKV_K8S_35` para secretKeyRef en entorno de la aplicación existente y `CKV_K8S_40` para UID 70 de PostgreSQL. La última evidencia aprobada tuvo 1411 checks, cero fallos, 15 excepciones y cero errores de parseo. Una ejecución nueva debe generar sus propios resultados.

Las verificaciones públicas comprueban seis rutas, incluidos recursos estáticos, API, archivo de revisión y dos 404. Exigen HSTS, X-Frame-Options DENY, CSP frame-ancestors none, nosniff, Referrer-Policy, Permissions-Policy, no-store y ausencia de Server. `scripts/security/network.mjs` reintenta transporte de forma limitada con TLS y rechazo de redirecciones; no acepta una revisión, estado HTTP o cabecera incorrectos.

## 15. Azure y Kubernetes: diseño reproducible

La aplicación se despliega en el namespace `entradasya`. Fuente declarativa: `scripts/azure/manifests.mjs`, no copias manuales divergentes de YAML. Requiere un archivo `IMAGES_FILE` con diez referencias **por digest** para `web`, `auth`, `events`, `orders`, `payments`, `tickets`, `notifications`, `checkin`, `postgres` y `mailpit`, además de `PUBLIC_URL` HTTPS.

```json
{
  "web": "<registro>.azurecr.io/entradasya/web@sha256:<64_caracteres_hex>",
  "auth": "<registro>.azurecr.io/entradasya/auth@sha256:<64_caracteres_hex>"
}
```

Ese ejemplo es parcial: el generador rechaza un archivo sin las diez entradas válidas. No introducir etiquetas latest, IDs inventados ni sustituir el digest después del escaneo.

Archivos generados en `.local/azure/rendered`:

| Archivo | Contenido |
| --- | --- |
| namespace.json | Namespace y Pod Security; bootstrap del operador |
| foundation.json | ServiceAccount, ConfigMaps, Services, PVC, PostgreSQL y NetworkPolicies |
| migrations.json | Seis Jobs de migración |
| application.json | Web, siete backends y Mailpit |
| seed.json | Job auth demo únicamente al solicitarlo |
| resources/*.yaml | Recursos individuales para escaneo |

La web usa LoadBalancer 443 → 8443 con nombre DNS regional Azure y Secret `web-tls`. Backends, PostgreSQL y Mailpit son ClusterIP. Las comunicaciones apuntan a nombres de Service y sus selectores deben coincidir con labels de Pods. Los Jobs de migración usan labels separados para no recibir tráfico de la API.

Web tiene dos réplicas; los otros componentes empiezan con una. Events y tickets usan estrategia Recreate por sus PVC ReadWriteOnce. PostgreSQL es un StatefulSet de una instancia. No escalar los servicios con archivos locales sin diseñar almacenamiento compartido u objetos. No hay HPA habilitado automáticamente.

Almacenamiento: PostgreSQL 8 GiB, imágenes 2 GiB y PDF 2 GiB, StorageClass `managed-csi` StandardSSD_LRS. Mailpit en AKS usa emptyDir: su bandeja no es un backup duradero y puede reiniciarse al cambiar de Pod. Esto difiere de su volumen persistente en Docker local.

Seguridad: namespace restricted, runAsNonRoot, readonly rootfs, capabilities DROP ALL, seccomp RuntimeDefault, sin escalamiento de privilegios y sin token de ServiceAccount montado. UID web 10101, otros runtimes de aplicación 10000 y PostgreSQL 70, con fsGroup para volúmenes. Policies de denegación por defecto, DNS y comunicaciones internas permitidas explícitamente. Startup/readiness comprueban salud; liveness TCP evita reinicios por fallos transitorios de una dependencia.

### Recursos de referencia de esta cuenta

| Recurso | Valor histórico de esta instalación |
| --- | --- |
| Región | spaincentral |
| Grupo | rg-entradasya-dev |
| AKS | aks-entradasya-dev, versión observada 1.36.6 |
| Nodo | Un Standard_D4s_v4, 4 vCPU y 16 GiB, tier Free de control plane |
| ACR Basic | eya207ae2e2spain |
| Identidad CI | entradasya-github |
| URL | https://entradasya-207ae2e2-dev.spaincentral.cloudapp.azure.com |

Los nombres de ACR/DNS son globales o están ocupados por esta instalación. Para otra cuenta elegir nombres nuevos y adaptar scripts que contienen valores fijos, especialmente `session.ps1`, `validate-cluster.mjs` y las validaciones del hook ACME regional.

### Preflight y permisos

Antes de crear recursos: autenticar la cuenta correcta, seleccionar suscripción, revisar saldo/límite de gasto, políticas de regiones, cuotas de vCPU totales y de familia, SKU y versión soportados, capacidad real y costos. No resolver cuota convirtiendo a pago o deshabilitando el límite de gasto sin autorización.

`scripts/azure/validate-cluster.mjs` genera una plantilla ARM para validar sin crear el clúster. `scripts/azure/provision.sh` sí crea recursos facturables; por defecto solicita dos nodos. Un nodo exige `AKS_NODE_COUNT=1`, `AKS_VALIDATED_SINGLE_NODE_LAB=true` y validación real previa de esa configuración. La validación de esta cuenta no garantiza la disponibilidad de otra cuenta o fecha.

Variables del aprovisionador: `AZURE_SUBSCRIPTION_ID`, `AZURE_LOCATION`, `AZURE_RESOURCE_GROUP`, `AKS_NAME`, `ACR_NAME`, `AKS_VM_SIZE`, `AKS_KUBERNETES_VERSION` y, si procede, `AKS_NODE_COUNT`.

Identidad GitHub OIDC limitada al repositorio autorizado y environment `security-staging`, con issuer `https://token.actions.githubusercontent.com` y audience `api://AzureADTokenExchange`. El script consulta IDs inmutables del propietario/repositorio mediante gh. Si se clona a otro repositorio, adaptar la variable repo y el subject: el script contiene el repositorio del equipo como valor fijo.

Roles del laboratorio: operador con RBAC Cluster Admin solo sobre este AKS; kubelet AcrPull solo en el ACR; identidad CI Cluster User sobre el AKS, RBAC Writer **solo** en su scope `/namespaces/entradasya` y AcrPush solo en el ACR. No conceder Contributor de suscripción o Cluster Admin a CI para evitar corregir un error de autenticación. El operador crea namespace y Secrets porque CI no administra recursos de clúster globales.

La publicación usa intercambio de token AAD por token de datos ACR, evitando requerir Reader sobre la suscripción o enumerar registros mediante `az acr login`.

### Configuración GitHub

| Nivel | Claves |
| --- | --- |
| Secret del environment security-staging | AZURE_CLIENT_ID, AZURE_TENANT_ID, AZURE_SUBSCRIPTION_ID |
| Variables del environment | AZURE_RESOURCE_GROUP, AKS_NAME, ACR_NAME, SECURITY_TARGET_URL, AZURE_DNS_LABEL, AKS_READONLY_STAGING |
| Variables de repositorio | AZURE_DEPLOY_ENABLED, AZURE_PUBLISH_ONLY, ENABLE_TENABLE, ENABLE_CYBERLENS |

Para demo funcional usar `AKS_READONLY_STAGING=false`. El valor true impide mutaciones HTTP y no sirve para demostrar registro, compra o checkin. `AZURE_PUBLISH_ONLY=true` publica imágenes para bootstrap TLS; no equivale a despliegue/HTTPS aprobados.

En la integración reciente se dejó `AZURE_DEPLOY_ENABLED=false`. Para desplegar después: encender primero AKS, confirmar secretos y TLS, habilitarla expresamente y ejecutar el workflow de seguridad de la rama elegida. CI no tiene permisos para iniciar el clúster. Con Azure deshabilitado, los escaneos de código e imágenes permanecen activos, pero no se debe afirmar un despliegue cloud de esa ejecución.

## 16. Primer despliegue cloud: orden de operaciones

1. Obtener código, Node/npm, Docker para construcciones locales si se usan, Azure CLI, gh, kubectl compatible con el servidor y kubelogin. Usar Bash/WSL/Cloud Shell para los `.sh`. No usar un cliente kubectl con varios minors de diferencia; para el clúster 1.36 usar cliente 1.36.
2. Completar preflight y obtener autorización para crear recursos/asignar los alcances concretos. Aprovisionar un único entorno dedicado y configurar OIDC y GitHub.
3. Publicar las imágenes del run aprobado con `AZURE_PUBLISH_ONLY=true`. Descargar `images.json` del artefacto `azure-deployment-evidence`; el pipeline construye y escanea los apoyos Azure antes de publicar sus digests.
4. Generar manifiestos con ese archivo y URL HTTPS. Aplicar `namespace.json` como operador. Ejecutar `node scripts/azure/secrets.mjs` solo para instalación nueva y aplicar `.local/azure/runtime-secret.json` sin mostrar su contenido.
5. Preparar TLS mediante el bootstrap siguiente. No desplegar una aplicación funcional por HTTP como sustituto de HTTPS.
6. Crear/actualizar `web-tls`; comprobar que ambos Secrets existen. Cambiar `AZURE_PUBLISH_ONLY=false`; mantener Azure habilitado y el clúster encendido durante el pipeline.
7. Ejecutar el pipeline completo. Debe aplicar foundation, esperar PostgreSQL, ejecutar seis migraciones, guardar sus estados, limpiar Jobs y servidor temporal, aplicar Deployments, esperar rollouts, reiniciar web por ConfigMap subPath y verificar SHA/HTTPS/cabeceras.
8. Sembrar cuentas demo solo si se solicita, probar funcionalidad y conservar informes. El pipeline normal no crea por defecto las cuentas demo ni nueve eventos de catálogo.
9. Verificar recuperación de Pods y persistencia, preparar la entrega y detener AKS al finalizar la sesión cuando corresponda al uso autorizado.

Generación local orientativa, usando valores reales del entorno propio:

```powershell
$env:IMAGES_FILE='.local/azure/images.json'
$env:PUBLIC_URL='https://<nombre>.spaincentral.cloudapp.azure.com'
$env:AZURE_DNS_LABEL='<nombre>'
$env:READONLY_STAGING='false'
node scripts/azure/manifests.mjs
```

No ejecutar despliegue con placeholders. Con permisos y contexto ya verificados, el operador aplica el namespace y Secret runtime. `deploy.sh` además exige `AKS_CONTEXT` igual al contexto activo y `PUBLIC_URL`.

### Certificado sin dominio comprado

Se utiliza un nombre Azure `*.spaincentral.cloudapp.azure.com` y Let's Encrypt. El certificado de referencia vence el **18/03/2027**; no copiar su clave privada a otra cuenta ni afirmar que otro nombre ya tiene certificado. En otra región adaptar las restricciones de `scripts/azure/acme-hook.py`.

`acme-bootstrap.mjs` genera un Deployment temporal con la imagen web aprobada y un Service HTTP para HTTP-01. Solo sirve el challenge y salud; otras rutas devuelven 404. El hook publica el token en ConfigMap y comprueba que sea accesible antes de solicitar validación. Se requiere autorización del propietario actual para registrar cuenta y aceptar las condiciones de Let's Encrypt.

En la instalación Windows se usaron Certbot 5.12.1 y requests en `.local/azure/certbot`. El wrapper importa desde esa carpeta. Para prepararla en otro equipo, instalar esas dependencias de forma compatible; no asumir que se clonan con Git.

```powershell
python -m pip install --target .local/azure/certbot "certbot==5.12.1" requests
node scripts/azure/acme-bootstrap.mjs
kubectl apply -f .local/azure/acme-bootstrap.yaml
# Esperar la IP y comprobar resolución DNS del nombre propio.
$env:AZURE_PUBLIC_HOST='<nombre>.spaincentral.cloudapp.azure.com'
# Establecer esta variable únicamente tras el consentimiento del propietario.
$env:LETSENCRYPT_TOS_ACCEPTED='true'
python scripts/azure/certificate.py
kubectl -n entradasya create secret tls web-tls --cert=.local/azure/certificates/config/live/entradasya/fullchain.pem --key=.local/azure/certificates/config/live/entradasya/privkey.pem --dry-run=client -o json | kubectl apply --server-side -f -
```

El hook requiere kubectl y kubelogin accesibles y kubeconfig del operador correcto. No usar `--insecure`, certificados falsos ni desactivar validación TLS. Tras la emisión aplicar el despliegue HTTPS; retirar los ConfigMaps y NetworkPolicy temporales si siguen presentes. La renovación manual repite el bootstrap durante una sesión y puede interrumpir brevemente la web. No hay renovación automática con AKS apagado.

### Datos demo en AKS

Para generar el Job auth: `SEED_DEMO_AUTH=true`, regenerar con el mismo IMAGES_FILE, aplicar `seed.json`, esperar `job/seed-auth` completo y eliminar solo ese Job. Alternativamente el operador puede ejecutar `deploy.sh` con esa variable, entendiendo que vuelve a aplicar migraciones/despliegue. No regenerar secretos para crear usuarios demo.

Para los nueve eventos, obtener el UUID real del organizador y ejecutar `docker/seed-events.mjs` en el contenedor events mediante Node, con `SEED_ORGANIZER_ID` y `WEB_BASE_URL` correctos. El script es repetible y conserva IDs. En scratch no usar un shell o el comando env como si estuvieran instalados; puede asignarse `process.env` desde `node --input-type=module -e` antes de importar el seed. Ese UUID no debe inventarse ni recuperarse de una instalación ajena.

## 17. Operación por sesiones, costos y estado

**Después del retiro del 20/12/2026, estos comandos solo sirven si primero se vuelve a aprovisionar el entorno; el AKS anterior ya no existe.**

En esta máquina se dispone del script específico del laboratorio:

```powershell
./scripts/azure/session.ps1 status
./scripts/azure/session.ps1 start
# Desarrollar, desplegar o presentar; esperar que los servicios estén listos.
./scripts/azure/session.ps1 stop
```

En una copia nueva, instalar primero Azure CLI y kubelogin. El script espera `.local/azure/bin/kubelogin.exe` y prepara `.local/azure/kubeconfig`; esos archivos privados/binarios no vienen del repositorio. Ajustar nombres y rutas para otra plataforma. Confirmar `az account show` y contexto kubectl antes de actuar.

El estado actual se obtiene con:

```bash
az aks show -g rg-entradasya-dev -n aks-entradasya-dev --query '{power:powerState.code,provisioning:provisioningState,currentVersion:currentKubernetesVersion}' -o json
```

Referencia de precios consultada durante el preflight del 18/12/2026: nodo 0,214 USD/h de cómputo, ACR Basic 0,1666 USD/día y dos IPv4 Standard de 0,005 USD/h cada una, además de discos, balanceador y tráfico. Hay también disco de sistema Premium LRS de 32 GiB. **No son una cotización total ni precios garantizados para otra fecha/región**. Ver [preflight](../docs/preflight-cuenta-azure.md) y consultar precios actuales al planificar gastos nuevos.

Detener AKS desasigna cómputo; no elimina los cargos auxiliares ni los datos. La web no está disponible durante la parada. No se habilita autoscaling de nodos ni disponibilidad permanente por esta guía. La elección del propietario fue encenderlo solo durante sesiones de trabajo y conservar el límite de gasto educativo.

## 18. Verificación y criterios de aceptación

Comprobaciones de código que no requieren levantar Azure:

```bash
npm ci
npm run typecheck
npm run build:web
node --test scripts/security/security.test.mjs scripts/security/tenable-config.test.mjs scripts/security/network.test.mjs
node --test scripts/azure/manifests.test.mjs
```

Pruebas locales de integración: `npm run verify:base`; interfaz completa: `npm run verify:web`, con PostgreSQL, Mailpit, Chromium y utilidades necesarios. Usan entornos temporales, no deben apuntar accidentalmente a las bases de la presentación. Revisar [aceptación](../docs/aceptacion.md).

`scripts/verify-docker.mjs` existe como verificador histórico, pero en el código leído aún exige los nombres de usuario `node`/`nginx`, mientras los Dockerfiles actuales declaran `1000:1000` y `101:101`. Antes de usarlo como criterio definitivo, revisar y adaptar esa aserción preservando la comprobación de no root. No declarar que un fallo de ese script prueba por sí solo una falla funcional, ni eliminar sus controles para hacerlo pasar.

Prueba cloud: `scripts/azure/smoke-cloud.py`. Necesita requests y pypdf; el script busca dependencias en `.local/azure/certbot` y `.local/azure/test-tools`. La instalación verificada usó pypdf 7.4.1. Para preparar esa parte:

```powershell
python -m pip install --target .local/azure/test-tools "pypdf==7.4.1"
$env:PUBLIC_URL='https://<nombre>.spaincentral.cloudapp.azure.com'
$env:VERIFY_PERSISTENCE='true'
python scripts/azure/smoke-cloud.py
```

La opción de persistencia **reinicia** los Deployments tickets, events y auth: usarla en el laboratorio durante una sesión autorizada, no sobre usuarios productivos. Crear antes las cuentas demo y preparar kubectl en PATH. La prueba guarda `.local/azure/smoke-cloud.json`; genera clientes, eventos, órdenes, entradas y correo ficticios.

| Prueba | Resultado que debe observarse |
| --- | --- |
| Salud | 200 con dependencias requeridas disponibles; 503 cuando falta una obligatoria |
| Roles/propiedad | Otro cliente no puede descargar una entrada ajena; organizador no modifica eventos de otro |
| Portada | Upload autenticado, WebP recuperable y persistencia tras recrear Pod |
| Compra aprobada | paid, ticketStatus ready; tantas entradas como unidades |
| Repetición idéntica | Misma orden sin volver a cobrar, reservar o emitir |
| Misma clave/otro cuerpo | 409 IDEMPOTENCY_CONFLICT |
| Cupos y concurrencia | Sin sobreventa ni liberación doble |
| Pago 0000 | 422 PAYMENT_DECLINED público, orden rejected, sin entrada y cupo liberado |
| Correo | Confirmación capturada en Mailpit y asociada a esa orden |
| PDF | application/pdf válido, datos del snapshot y QR/código |
| Primer ingreso | allowed true y contador uno |
| Segundo ingreso | allowed false, ALREADY_USED y hora original |
| Otro evento/código falso | WRONG_EVENT o INVALID_CODE, sin incrementar contador |
| Reinicios | Misma portada/PDF por SHA-256, usuario, evento y admisión conservados |
| Cloud | Workloads con los diez digests aprobados, Pods listos, PVC Bound y revisión pública exacta |
| Pipeline | Gate exitoso con informes reales y sin omitir controles requeridos |

Para revisar correo AKS: `kubectl -n entradasya port-forward service/mailpit 18025:8025` y abrir localhost:18025; cerrar el túnel al terminar. No exponer 8025 mediante un LoadBalancer para facilitar una demostración.

Resultados históricos, no sustitutos de pruebas nuevas: pipeline cloud aprobado, seis migraciones completas, once Pods listos, diez workloads con digests comprobados, compra/correo/PDF/checkin/persistencia aprobados y PDF final de 5131 bytes. Los cuatro eventos de prueba se cancelaron conservando su historial y quedó una cartelera de nueve eventos demo. Fuentes: [informe](../docs/informe-despliegue-azure.md) y [evidencia estructurada](../docs/evidencias-despliegue-azure.json).

## 19. Recuperación y diagnóstico

| Síntoma | Comprobación y resolución |
| --- | --- |
| Docker no responde | Activar Docker Desktop Linux y comprobar docker info antes de culpar al código |
| Puerto ocupado | Revisar quién escucha; usar puerto configurable y WEB_BASE_URL coherente |
| Backend no inicia | Revisar variables, migraciones, permisos de directorio y dependencia; no regenerar secretos a ciegas |
| sh/curl no encontrado dentro del contenedor | Runtime scratch intencional; usar Node/binario existente o herramientas del operador |
| Verificador Docker falla por usuario | Revisar aserción histórica frente a UID numérico actual |
| SQL o credenciales fallan tras recuperar volumen | Restaurar el secreto original y la versión mayor PostgreSQL compatible |
| ImagePullBackOff en AKS | Digest, nombre del registro, AcrPull del kubelet y propagación de roles |
| Forbidden de GitHub | Revisar OIDC subject/IDs/environment y scopes exactos; no ampliar a Contributor |
| Pending / Too many pods | Revisar capacidad y Pods/Jobs terminados; conservar evidencia y limpiar solo los Jobs propios concluidos |
| PVC Pending | Revisar StorageClass, WaitForFirstConsumer, cuota y eventos; no borrar el PVC como primera solución |
| Error TLS o fetch tras rollout | Confirmar DNS, certificado completo, endpoints y reconciliación del LB; usar reintentos limitados sin insecure |
| 405 al comprar | Comprobar si está habilitado el modo de staging solo lectura |
| Orden pagada sin correo | Revisar notificationStatus, SMTP y Mailpit; no volver a cobrar ni duplicar entradas |
| Pérdida de correo tras recrear Mailpit AKS | Es emptyDir; no confundirlo con un fallo de persistencia de compras |
| SHA público distinto | Detener la validación/despliegue promocionado y comprobar imágenes, ConfigMap y revisión esperada |

Comandos de inspección: `kubectl -n entradasya get pods,deploy,sts,svc,pvc,jobs`, `describe pod`, `get events --sort-by=.lastTimestamp`, `logs deployment/<servicio>` y, mientras exista, `logs job/migrate-<servicio>`. No imprimir Secrets ni logs con tokens/contraseñas/códigos QR activos.

Para una recuperación real respaldar las seis bases, directorios de imágenes/PDF y secretos coherentes; en Docker también el volumen Mailpit si se necesita su bandeja. Registrar versiones, digests y fecha. Probar la restauración en un entorno separado. No asumir que copiar un directorio PostgreSQL en caliente produce un backup consistente ni que un PVC es por sí solo una política de copias.

Rollback: conservar el images.json previo y reponer imágenes solo después de comprobar compatibilidad de migraciones. Cambiar imágenes no revierte SQL automáticamente. No borrar grupo Azure, PVC, bases o volúmenes para repetir una demo sobre datos existentes.

## 20. Si otra IA debe reconstruirlo desde cero

Orden de implementación recomendado cuando no se dispone del código:

1. Crear el monorepo ESM con Node >=24, TypeScript estricto, React y lockfile; definir los tipos y OpenAPI completos antes de programar las rutas.
2. Implementar configuración, errores/logs, JWT/roles, validación Ajv, acceso PostgreSQL/transacciones, HTTP interno con tokens/timeouts y SMTP.
3. Crear las seis bases y las migraciones con restricciones descritas; probar aislamiento y concurrencia.
4. Construir auth y seeds; events/sectores/reservas/upload; payments idempotente; tickets/PDF/lotes; notifications; orders como orquestador recuperable; checkin con unicidad.
5. Implementar interfaz de roles, catálogo, compra persistida por intento, historial, PDF, administración y cámara/entrada manual. Probar todas las rutas mediante Nginx.
6. Preparar el perfil local y después los ocho Dockerfiles; medir, optimizar y verificar bibliotecas nativas y ausencia de herramientas innecesarias.
7. Incorporar escáneres, pruebas negativas y gate; publicar únicamente artefactos que aprobaron. Mantener proveedores externos opcionales según decisiones del propietario.
8. Generar Kubernetes con Services/labels, secretos, probes, límites, policies, persistencia y migraciones. Probar primero donde no se comprometan datos existentes.
9. Validar cuenta/costos y desplegar en AKS con OIDC limitado, TLS real y evidencias; ensayar compra e ingreso, recuperación y apagado por sesiones.
10. Entregar código, instrucciones, matriz de pruebas, informes y material de presentación. Las fotografías originales y su apariencia exacta requieren los assets y licencias; usar sustitutos autorizados y declararlos si no se proporcionan.

No considerar finalizada la reconstrucción porque npm build termine o porque un Pod esté Running. Deben pasar el flujo de negocio, autorización, consistencia, persistencia, escaneos y revisión exacta de la versión servida.

## 21. Límites y material que debe acompañar esta guía

El laboratorio no tiene alta disponibilidad de base de datos ni backups/restauración configurados, las instancias con RWO pueden sufrir interrupciones durante actualizaciones y TLS requiere renovación por operador. Antes de producción se necesitan revisión de autenticación/MD5, cuentas demo, almacenamiento de sesión, backups probados, disponibilidad, observabilidad, capacidad y un diseño de pagos/correo reales. Un escaneo sin hallazgos en una fecha no garantiza ausencia futura de vulnerabilidades.

Para transferir el proyecto, acompañar este archivo con `package*.json`, configuración TypeScript, `services`, `shared`, `web` completo, `docker`, `scripts`, `security`, `docs`, `k8s`, workflows, lanzadores y archivos de configuración raíz. La historia Git facilita rastrear correcciones. Excluir node_modules y salidas de build si pueden regenerarse. Datos privados y secretos se transfieren por separado solo cuando se busca recuperar esa instalación y el propietario autoriza el destino.

Documentos de consulta prioritarios: [README](../README.md), [arquitectura](../docs/arquitectura.md), [API](../docs/api.md), [OpenAPI](../docs/openapi.yaml), [aceptación](../docs/aceptacion.md), [Docker](../docs/docker-clase.md), [optimización](../docs/optimizacion-docker.md), [seguridad](../docs/seguridad-pipelines.md), [Azure](../docs/despliegue-azure.md) e [informe real](../docs/informe-despliegue-azure.md). Los resúmenes anteriores siguen siendo contexto histórico; no sobrescribirlos ni trasladar sus estados antiguos como si fueran actuales.

### Entrega mínima exigible a la IA receptora

- Commit y entorno utilizados; diferencias respecto de esta base.
- Comandos exactos de instalación, inicio, parada, migración y verificación.
- Inventario de servicios, imágenes/digests, puertos y persistencia.
- Informes reales de pruebas y escaneos, con fecha, errores y excepciones justificadas.
- Estado cloud consultado, decisiones de costos y permisos aplicados dentro del alcance autorizado.
- Datos/secretos conservados, ubicación de backups y limitaciones pendientes, sin divulgar sus valores.
- Evidencia funcional de compra, correo, PDF, checkin e integridad tras reinicios.
- Material de presentación del equipo y enlace de entrega cuando forme parte del encargo.


## 22. Respaldo verificado y recuperación sin Azure

### Qué quedó conservado y qué se eliminó

El retiro del 20/12/2026 se completó después de verificar una copia privada en el PC del propietario. Se eliminaron AKS, ACR, las identidades del proyecto, sus discos, IP públicas y balanceador. Los grupos dedicados quedaron ausentes y el inventario final no contenía recursos de EntradasYa. Los recursos ajenos se conservaron. Los nombres, URL y estados de los informes del despliegue anterior son referencias históricas.

El respaldo se comprobó después de guardar el comprobante del retiro: **298 archivos**, aproximadamente **363 MB**. Contiene:

| Elemento privado | Comprobación realizada |
| --- | --- |
| Seis bases de aplicación y la base administrativa postgres | Siete dumps custom restaurados en bases temporales; mismos conteos de todas las tablas públicas; bases temporales eliminadas al terminar |
| Una portada y cuatro PDF presentes en los volúmenes | ZIP leído completo y SHA-256 por archivo comparado con la exportación |
| Diez imágenes de software desplegadas | Manifiestos, configuración y capas OCI verificados por digest; referencias comparadas con los diez workloads |
| Código y documentación | Copia de archivos locales no ignorados e historia local en bundle Git verificado |
| Configuración y credenciales efectivas | Secrets exportados del clúster, certificados y material ACME conservados solo en el respaldo privado |
| Correo | Bandeja de Mailpit vacía al respaldar; su emptyDir no era un archivo histórico de mensajes |
| Integridad final | Manifiesto SHA-256 y comprobador independiente ejecutado sobre todos los archivos incluidos |

Los números anteriores describen ese respaldo concreto. No indican que una instalación nueva tenga que empezar con cuatro entradas ni que sus pruebas actuales estén aprobadas. No publicar los dumps, ZIP, imágenes privadas de datos, claves, mensajes ni manifiestos privados para demostrar estos resultados.

### Archivos que debe solicitar una IA para recuperar los datos

El propietario conserva fuera del repositorio `LEEME-RESTAURACION.md`, `BACKUP-VERIFICADO.json`, `SHA256SUMS.json`, `verificar-respaldo.py` y `RETIRO-AZURE.json`, además del contenido respaldado. Este documento no publica la ruta personal del PC ni los archivos privados. La IA debe confirmar con el propietario el destino autorizado antes de acceder o transferirlos.

`BACKUP-VERIFICADO.json` registra la fecha real de verificación. El nombre de la carpeta corresponde al inicio del proceso y puede tener otra fecha. Para comprobar la copia completa, ejecutar su `verificar-respaldo.py` localmente; detener la recuperación si falta un archivo o cambia su hash. Los informes privados deben permanecer privados incluso si se crea un issue o PR para describir la recuperación.

### Recuperación recomendada por etapas

1. Preparar una carpeta nueva y verificar el respaldo sin modificarlo. Conservar también una copia segura independiente. El bundle Git contiene historia versionada; `codigo/` incluye además documentos locales que no estaban versionados.
2. Recuperar el código, instalar Node.js y Docker Linux, y preparar PostgreSQL **16**. Los dumps son lógicos: no se necesita copiar discos físicos ni un directorio de base en caliente. No restaurar sobre una instalación con datos sin un plan específico.
3. Preparar roles y bases vacías con los propietarios de cada servicio. Para el lanzador Docker, generar su archivo privado de configuración a partir de los valores del Secret runtime efectivo del respaldo, conservando las contraseñas y tokens. El lanzador debe generar URLs para su propia red Docker; no reutilizar direcciones cloud como si fueran conexiones locales.
4. Iniciar solo los apoyos con `node scripts/docker-local.mjs support`. Mantener los backends detenidos mientras se restaura. Restaurar cada dump con `pg_restore`, usuario administrativo autorizado y el rol propietario correspondiente. En bases vacías puede usarse `--role=<servicio>_app --no-owner --no-privileges --exit-on-error`. Revisar primero los roles existentes; no ejecutar un SQL de creación de roles sobre una instancia ajena a ciegas.
5. Enviar los dumps mediante entrada **binaria**, por ejemplo con Python y `subprocess`, cuando se usa `docker exec -i` desde Windows. No pasarlos por un pipeline de texto PowerShell que pueda modificar sus bytes.
6. Extraer las portadas y PDF en los volúmenes correspondientes. Escribir con permisos coherentes: UID 1000 en los runtimes Docker locales; AKS utilizaba UID 10000 para esos servicios. Mantener los nombres de los archivos referenciados por la base y comprobar sus hashes. Un ZIP guardado dentro del volumen no sustituye a sus archivos extraídos.
7. Iniciar los servicios y probar usuarios conservados, catálogo, órdenes, PDF e ingresos. Comparar los conteos con el informe SQL privado y los hashes con el manifiesto de archivos. No cargar nuevas compras para ocultar una restauración incompleta.
8. Importar o convertir el layout OCI con herramientas compatibles si se requieren los artefactos archivados. Si se reconstruyen imágenes desde el código, escanearlas y registrar sus nuevos digests; no afirmar que son idénticas a las archivadas.

Las bases temporales usadas al validar los dumps no forman parte de las bases de negocio que deban recrearse. Mailpit vacío no permite recuperar mensajes que ya se hubieran perdido por su almacenamiento efímero.

### Volver a Azure es una operación nueva

`session.ps1 start` no recrea el clúster eliminado. Antes de usar Azure de nuevo se requieren autorización de gastos, revisión actual de cuotas/precios, recursos nuevos, OIDC y secretos de entorno actualizados, restauración de datos y TLS válido para un nombre disponible. Los identificadores anteriores de la identidad administrada ya no proporcionan acceso. El archivo de certificado respaldado tampoco equivale a renovar su vigencia ni garantiza recuperar el nombre DNS anterior.

Mantener `AZURE_DEPLOY_ENABLED=false` hasta completar esa preparación y recibir la autorización correspondiente. La publicación de esta documentación no reactiva Azure. No convertir las referencias históricas de esta guía en un permiso para crear infraestructura facturable.

### Contenido apto para GitHub

Publicar únicamente explicación técnica, comandos con placeholders, inventario agregado y enlaces públicos. Excluir `.local/`, carpetas de respaldo, `*.dump`, SQL de roles privados, ZIP de datos, PDF generados de usuarios, correos, blobs OCI del respaldo, kubeconfig, claves TLS/ACME, JWT y valores de Secrets. Una codificación base64 no hace público un secreto. Las cuentas ficticias del seed ya documentadas en el código son ejemplos de demostración, no credenciales privadas del propietario.
