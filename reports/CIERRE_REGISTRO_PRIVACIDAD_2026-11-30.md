# Cierre local de registro, privacidad e integración

**Fecha:** 30 de noviembre de 2026  
**Estado:** LawWare v2.1 — **validado en desarrollo local, con observaciones**; sin aprobación de producción.

## Resultado

Se habilitó el autorregistro académico únicamente en el entorno `integrado` de desarrollo. El formulario no recibe un rol ni tiene una operación de alta administrativa. El backend acepta la identidad solo después de validar el access token Auth0 y utiliza el `sub` verificado como clave de vínculo; no intenta vincular por correo. Una cuenta nueva queda `ACTIVO` mediante la función PostgreSQL propuesta 09, con el rol de menor privilegio disponible, limitado exactamente a `ACADEMIC_READ` y `ACADEMIC_PROGRESS`. La cuenta activa existente toma una ruta idempotente que conserva rol y avances.

El flujo utiliza un secreto aleatorio de prerregistro en cookie `HttpOnly`, `SameSite=Lax`, no `localStorage`; PostgreSQL conserva el hash del token y la presentación apunta a la versión exacta. Si el aviso requiere decisiones consentibles, el backend exige una decisión explícita por cada finalidad y sella la evidencia. Rechazar una finalidad opcional no bloquea el acceso académico. Si no hay finalidades consentibles, no se crea un evento de consentimiento vacío o ficticio.

Las cuentas administrativas continúan fuera del formulario público. Sus operaciones requieren capacidades comprobadas en el backend y su alta permanece bajo el procedimiento controlado existente; el rol académico no sirve para activar cuentas ni administrar el sistema. No se implementó invitación administrativa pública.

## Privacidad y datos legales

`/registro` presenta la versión `SIMPLIFICADO 0-lab` y un enlace visible a `/privacidad`, que presenta `INTEGRAL 0-lab`. El contenido de ambas versiones está marcado como sintético y enumera los campos legales pendientes. La versión simplificada copia las clasificaciones de finalidad sintéticas que ya existían en el aviso integral del laboratorio; no se inventaron finalidades ni se alteraron decisiones históricas. La presentación registra qué aviso y versión se mostraron y cuándo; no se confunde con lectura ni aceptación.

Siguen pendientes el texto integral aprobado, identidad y domicilio del responsable, contacto de privacidad, proveedores, transferencias, plazos de conservación y validación institucional de las finalidades/base aplicable. Por tanto, `0-lab` debe retirarse y sustituirse por versiones aprobadas antes de cualquier uso real. Producción no tiene habilitado el autorregistro ni la consulta de este aviso.

## Ciclo y estados

```mermaid
flowchart TD
  A[Visitante] --> B[Presenta versión simplificada]
  B --> C{¿Hay finalidades consentibles?}
  C -->|Sí| D[Decide explícitamente cada una]
  C -->|No| E[No fabricar evento de decisión]
  D --> F[Auth0 verifica identidad]
  E --> F
  F --> G[Backend resuelve por sub verificado]
  G --> H[Función PostgreSQL vincula evidencia]
  H --> I[Activa con rol académico mínimo]
  I --> J[Dashboard académico]
  K[Alta administrativa controlada] --> L[Aprobación con permiso suficiente]
```

```mermaid
stateDiagram-v2
  [*] --> PENDIENTE_REGISTRO: prerregistro vinculado
  PENDIENTE_REGISTRO --> ACTIVO: autorregistro académico con evidencia vigente
  ACTIVO --> BLOQUEADO
  ACTIVO --> INACTIVO
  INACTIVO --> ANONIMIZADO
  PENDIENTE_REGISTRO --> ACTIVO: aprobación administrativa para altas controladas
```

La activación pública solo puede alcanzar el rol académico exacto; la UI no ofrece selector. Las transiciones administrativas no se conceden al usuario.

## Base integrada y SQL

Se usó la base ya existente `lawware_admin_lab_b1069194a4ee` en PostgreSQL 17.11; no se creó otro laboratorio. Antes de aplicar cambios se conservó el dump `_local/backups/lawware-admin-lab-before-open-registration-20261130.dump`, cuyo SHA-256 verificado fue `CC129A115C0F0762286DB856A7F2B94A3E3D74FBCC6302ADE2D5B125349273DA`.

La propuesta backend `LawWare-backend/docs/proposals/09_registro_academico_abierto_PROPUESTA.sql` añadió únicamente la función `lawware.fn_completar_registro_academico(uuid,uuid,text)` y el aviso sintético `SIMPLIFICADO 0-lab`. La función es `SECURITY DEFINER`, propiedad de `lawware_migrador`; solo `lawware_privacy_service` tiene `EXECUTE`, y se comprobó que `lawware_app` no lo tiene. No se modificó el SQL canónico, la candidata 03, tablas, roles ni asignaciones existentes.

Conteos agregados consultados después de la prueba revertida: 28 usuarios, 9 módulos, 30 lecciones/versiones, 2 avances, 8 dilemas y 2 avisos. El archivo SQL de integración termina en `ROLLBACK`; la prueba confirmó que sus filas transitorias no se guardan.

## Evidencia y pruebas

| Área | Resultado observado |
|---|---|
| Backend: typecheck, lint, build | Aprobados, exit 0 |
| Backend: unitarias | 8 archivos aprobados, 40 pruebas aprobadas; 2 archivos/20 pruebas omitidos. Las suites PostgreSQL piden varios `LAWWARE_TEST_*` hacia una base aislada y se omitieron para no crear otro laboratorio. |
| Backend: smoke | Aprobado: `/health` 200 y `/api/v1/auth/me` sin token 401. |
| PostgreSQL: propuesta 09 | Aplicación transaccional exitosa; función propiedad del migrador; permiso de ejecución limitado verificado. |
| PostgreSQL: prueba propuesta 09 | Aprobada y revertida: rechazo opcional, rol mínimo, reintento idempotente y caso sin finalidades consentibles sin evento falso. |
| Protección de alta | Prueba HTTP local: sesión preparada 200; intento público de enviar `role: ADMIN` rechazado 400; vinculación directa sin token Auth0 rechazada 401. |
| Navegador integrado, sin iniciar sesión | `/privacidad` y `/registro` respondieron 200; el aviso integral `0-lab` se mostró con advertencia de texto sintético/no aprobado; la página de registro quedó preparada. Solo se consultaron rutas GET, sin crear una presentación. |
| Frontend: typecheck, lint, build | Aprobados, exit 0. |
| Frontend: unitarias | 13 archivos y 31 pruebas aprobadas. |
| Frontend: Playwright | 10 pruebas aprobadas y 1 omitida. Se activaron las vistas de administración/dilemas con BFF simulado; la prueba `privacy-lab` persistente no corrió. Chrome instalado se seleccionó mediante `PLAYWRIGHT_CHROME_PATH`. |
| Frontend: integración y guard de producción | Aprobados: frontend→backend `/health` 200, Auth sin token 401, identidad sin Auth0 503; demo en build de producción 404. |
| Auth0 real | La disponibilidad integrada fue comprobada en el servidor, junto con `SIMPLIFICADO 0-lab`, `INTEGRAL 0-lab` y cookie BFF preparada. La prueba de **identidad Auth0 nueva usando el nuevo autorregistro automático está pendiente de confirmación manual**. |
| Catálogo, lecciones, progreso y dilemas | Se conservan conteos y recorrido manual previamente confirmado por el usuario. El progreso histórico no se copió desde otros laboratorios. |

El primer intento de Playwright usó el Chromium administrado, que no estaba instalado. Con Chrome ya presente, E2E pasó. Otro intento extendido apuntó por error a `localhost:3000` cuando Playwright estaba en `3210`; la ejecución corregida pasó 10/10 aplicables. La prueba de Privacy que requiere backend persistente sigue omitida. El usuario confirmó previamente desde navegador el flujo Auth0 académico, dilemas, logout y recuperación tras recarga; eso es evidencia de recorridos anteriores, no evidencia del nuevo alta automática.

El escaneo de secretos no encontró claves, tokens o credenciales de producción en los archivos controlados por Git. `.env` del backend y `.env.local` del frontend están ignorados; los únicos `.env*` rastreados son los ejemplos sin secretos. Las conexiones de los scripts de compatibilidad son plantillas locales construidas a partir de variables de entorno.

## Cambios locales

Backend: `src/config/env.ts`, `src/app.ts`, `src/modules/privacy/infrastructure/preregistration.ts`, `scripts/start-local-lab.ps1`, `AGENTS.md`, `README.md`, `docs/audit/REGISTRO_INTEGRADO_LAB.md`, `docs/development/GUIA_REGISTRO_INTEGRADO_LAB.md`, propuesta SQL 09 y `tests/integration/09_preregistro_abierto_rollback.sql`.

Frontend: `/registro`, `/privacidad`, `/privacidad/aviso`, el flujo de alta, consulta de avisos y pruebas unitarias.

Context: este informe.

No se hicieron commits, push, merges ni despliegues. `LawWare-database` no se modificó.

## Pendientes que impiden declarar cierre completo

1. Terminar y registrar la prueba Auth0 real con una identidad sintética nueva, incluyendo `ACTIVO`, dashboard y una recarga del avance. No compartir sub, correo ni tokens en evidencias.
2. Repetir una prueba de cuenta activa anterior y avance conservado después de cambiar de aviso, con consultas agregadas/no personales.
3. Obtener y aprobar el texto legal definitivo y decidir las finalidades; reemplazar ambas versiones `0-lab` con el flujo de versionado acordado.
4. Aprobar institucionalmente el autorregistro y la política del rol académico provisional. `ACADEMIC_READ`, `ACADEMIC_PROGRESS` y `ACADEMICO_PRUEBA` no se elevan a catálogo institucional por esta prueba.
5. Mantener como auditoría separada la revisión especializada de `app.user_id`, garantías RLS bajo reutilización de conexiones y auditoría externa.
6. Resolver la semántica temporal del aviso frente al trigger canónico antes de publicar texto real.
7. Verificar cualquier alta administrativa nueva con invitación o procedimiento controlado y aprobación; el flujo de invitaciones no está implementado.

**Conclusión:** el código y la función local permiten el autorregistro académico con evidencia y privilegio mínimo. La integración no está cerrada para entrega legal/producción mientras la prueba Auth0 nueva y las aprobaciones de texto/política continúen pendientes.
