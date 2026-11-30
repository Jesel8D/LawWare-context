# Informe de centralización e integración de LawWare rumbo al MVP

**Fecha:** 30 de noviembre de 2026
**Alcance:** inspección local de los cuatro repositorios, reanudación del clúster existente, verificación de configuración/estado integrado, pruebas automatizadas y una corrección puntual de reproducibilidad E2E.
**Estado declarado:** *LawWare v2.1 — validado en desarrollo local, con observaciones*. Esto no constituye aprobación de producción.

## Resumen ejecutivo

LawWare sí tiene una arquitectura integrada prevista: Next.js autentica la sesión con Auth0, el BFF llama a Express, Express valida el access token y accede a PostgreSQL mediante pools con identidades técnicas separadas. En el modo `integrado`, esas identidades deben apuntar a **una misma base local**, `lawware_admin_lab_b1069194a4ee`. Tener varios pools no significa tener varias bases.

La sensación de fragmentación es real en el flujo de trabajo: se conservaron laboratorios de etapas anteriores, hay un selector con varios modos, algunas propuestas SQL solo existen en Backend y hay informes que describen estados distintos en momentos distintos. Los laboratorios no se consolidaron todos ni deben borrarse para terminar la aplicación; la ruta recomendada es designar una sola base de desarrollo integrada, mantener las demás como evidencia histórica de solo lectura y reducir el uso normal a un único arranque `integrado`.

Al comenzar, el clúster estaba detenido. Para avanzar con el informe se inició **el clúster existente**, sin migrar, crear ni borrar bases. PostgreSQL 17.11 confirmó que las cuatro bases documentadas existen. Backend y frontend se iniciaron en `integrado` y siguen disponibles localmente. La base integrada fue consultada únicamente con agregados de solo lectura.

El último estado comunicado para la nueva identidad de registro es `PENDIENTE_REGISTRO`; dashboard responde sin autorización porque el backend exige `ACTIVO`. Un informe anterior registra otra cuenta sintética que sí completó el recorrido académico. Son resultados de cuentas/pruebas diferentes y deben conservarse como tales.

## Arquitectura que existe en el código

```mermaid
flowchart LR
  B[Navegador] --> N[Next.js + sesión Auth0 en servidor]
  N -->|BFF y access token| E[Express + validación JWT]
  E -->|AUTH / APP / PROGRESS / PRIVACY / EDITOR / USER ADMIN\nlogins técnicos separados| DB[(Una base PostgreSQL en modo integrado)]
  DB --> R[Funciones, vistas, permisos y RLS]
  E --> N
```

El navegador no debe conectarse a PostgreSQL. El `sub` validado de Auth0 se busca exactamente en `lawware.usuario.auth0_id`; el correo no se usa como mecanismo de vínculo. La guarda de cuenta activa rechaza las cuentas no vinculadas o en `PENDIENTE_REGISTRO`. La autorización académica debe provenir de capacidades efectivas del modelo, no de controles del cliente.

### Variables reconocidas por la configuración

Solo se inventarían nombres; **este informe no revela valores**.

- Backend: `NODE_ENV`, `HOST`, `PORT`, `CORS_ORIGINS`, `AUTH0_ISSUER_BASE_URL`, `AUTH0_AUDIENCE`, `AUTH0_CLIENT_ID`, `AUTH_DATABASE_URL`, `APP_DATABASE_URL`, `PROGRESS_DATABASE_URL`, `PRIVACY_DATABASE_URL`, `EDITOR_DATABASE_URL`, `USER_ADMIN_DATABASE_URL`, `LAWWARE_PRIVACY_LAB`, `LAWWARE_OPEN_ACADEMIC_REGISTRATION`, `LAWWARE_ADMIN_LAB`, `LAWWARE_DILEMMA_LAB`.
- Frontend/BFF: `APP_BASE_URL`, `AUTH0_DOMAIN`, `AUTH0_CLIENT_ID`, `AUTH0_CLIENT_SECRET`, `AUTH0_SECRET`, `AUTH0_AUDIENCE`, `LAWWARE_BACKEND_URL`, `LAWWARE_LAB_ENV`, `LAWWARE_PRIVACY_LAB`, `LAWWARE_OPEN_ACADEMIC_REGISTRATION`, `LAWWARE_DEMO`, `NODE_ENV`.
- `NEXT_DIST_DIR` y `PLAYWRIGHT_CHROME_PATH` son variables auxiliares de build/pruebas, no configuración de producto.

La validación de `src/config/env.ts` exige que, en modo integrado, las URL de los pools habilitados usen loopback, puerto 55439, el mismo nombre de base `lawware_admin_lab_<sufijo>` y nombres de usuario distintos. La configuración integrada conocida fija el sufijo `b1069194a4ee`. No hay una única variable `DATABASE_URL` para la aplicación: hay varias URL para separar privilegios por servicio.

## Bases y recursos: inventario conocido

Los nombres siguientes aparecen en scripts e informes locales. Su mención documental **no prueba que hoy existan**, porque el servidor está detenido y no fue consultado.

| Base referenciada | Uso documentado | Tratamiento propuesto |
|---|---|---|
| `lawware_admin_lab_b1069194a4ee` | Integración local: académico + privacidad + administración + dilemas | Base principal de desarrollo si al reabrir se verifica integridad y contenido |
| `lawware_admin_lab_df947f855786` | Laboratorio administrativo anterior | Histórico; no usar en el flujo normal ni eliminar |
| `lawware_dev_synthetic_592521a650e0` | Laboratorio académico original con cuentas/avances sintéticos | Histórico; conservar separado y no volver a copiar identidades/avances |
| `lawware_backend_test_72606d5cff36` | Laboratorio de registro/privacy anterior | Histórico; conservar evidencia, no usar como integración principal |
| `lawware_backend_test_<sufijo aleatorio>` | Pruebas automatizadas aisladas | Efímeras, solo las crea el script de pruebas; no son base de la aplicación |

Los informes de consolidación consignan que el catálogo de 8 módulos/29 lecciones se copió a la integrada, sin cuentas ni avances del origen. Esa verificación debe volver a confirmarse de solo lectura al recuperar PostgreSQL; no se repite la transferencia.

Los candidatos SQL 03, 05, 06, 07 y 08 se describen como aplicados en laboratorio integrado, no incorporados al baseline canónico. El candidato 09 de registro abierto vive en Backend y su activación/uso debe tratarse como propuesta de laboratorio, no como migración aprobada. `LawWare-database` permanece como autoridad del esquema canónico v2.1.

## Estado observado ahora

| Componente | Resultado de inspección actual | Qué significa |
|---|---|---|
| Directorio `_local/temporary/pg-local` | Presente | Los archivos del clúster están en el árbol local; no prueba que las bases estén sanas |
| PostgreSQL 17 en 55439 | Iniciado desde el clúster existente; versión exacta 17.11 | `data_directory` coincide con `_local/temporary/pg-local` |
| TCP `127.0.0.1:55439` | Conexión correcta | Se confirmaron las cuatro bases conservadas y la integrada |
| Base integrada | 9 módulos publicados, 30 lecciones activas y 30 versiones publicadas | Conteos agregados; no se alteró el catálogo |
| Cotejo del catálogo origen → integrada | 8 módulos/29 versiones origen contra 9 módulos/30 destino; 0 elementos faltantes y 0 diferencias en los campos/contenidos cotejados | Comparación de solo lectura; huella del conjunto origen `fc221483d3be1d0c1f65de77995a4e6dab476ca95b97cabd96cde2605c504751` |
| Cuentas integradas | 6 `ACTIVO`, 23 `PENDIENTE_REGISTRO`; 7 con identidad Auth0 vinculada | La consulta no mostró IDs, correos ni `sub` |
| Registro/Privacy | `0-lab` histórico; `1.1` borrador. 3 presentaciones y 3 eventos para Integral 0-lab; 1 y 1 para Simplificado 0-lab. Las dos versiones 1.1 no tienen presentaciones/eventos | Evidencia histórica preservada; alta pública sigue pausada por ausencia de aviso vigente aprobado |
| Avance y dilemas | 2 avances `COMPLETADA`; 2 decisiones de dilema | Conteos agregados del laboratorio integrado |
| Backend | `GET /health` devuelve 200 y etiqueta `integrado` | Servicio activo en puerto 3001 |
| Frontend | `/registro` devuelve 200 | Servicio activo en puerto 3000 |
| Endpoint de cuenta sin sesión | 401 `UNAUTHENTICATED` | La ruta protegida no permite consulta anónima |
| Privacy readiness | 404 | Esperado: no hay aviso simplificado/integral vigente disponible; no reactivar registros con 0-lab |
| Base/rol académico mínimo | Existe exactamente 1 rol activo con permisos `ACADEMIC_READ` y `ACADEMIC_PROGRESS` | No se concedieron roles ni permisos durante esta inspección |
| Identidad nueva reportada como pendiente | El agregado muestra 1 cuenta Auth0 vinculada aún pendiente y 1 presentación sin vínculo | Los conteos concuerdan con el bloqueo comunicado; no se correlacionaron filas individuales ni se cambió estado |
| Log `_local/temporary/postgres.log` | Termina con apagado limpio fechado 16-11-2026; no es log de actividad actual | Evidencia histórica, no estado del día de este informe |
| Auth0 real | No se hizo petición de login en esta sesión | No se vuelve a declarar probado el alta/callback de la identidad pendiente |
| Dashboard de esa identidad | Sigue pendiente de validación manual con la sesión del usuario | El guard de Backend requiere `ACTIVO`; falta capturar el error del POST de vinculación para hallar por qué no avanzó |

No se concluye pérdida de datos. Los cuatro nombres de base existen y el catálogo integrado permanece legible. La sesión de PostgreSQL está ahora activa para poder continuar la validación; no se ha detenido porque los servidores de desarrollo están conectados.

## Pruebas ejecutadas al reanudar la integración

| Área | Resultado |
|---|---|
| Backend typecheck | PASS |
| Backend lint | PASS |
| Backend unitarias | PASS: 9 archivos, 41 pruebas. 2 archivos/20 pruebas omitidas porque requieren bases y roles de test desechables, que no se crearon |
| Backend build | PASS |
| Backend smoke | PASS: proceso HTTP, `/health` 200, Auth sin token 401 |
| Frontend typecheck | PASS |
| Frontend lint | PASS |
| Frontend unitarias | PASS: 14 archivos, 34 pruebas |
| Frontend build aislado | PASS: Next.js compiló y generó 19 páginas/rutas; el directorio fue `.next-central-mvp-20261130` para preservar el servidor de desarrollo |
| Frontend guard de producción | PASS: modo demo devuelve 404 en producción |
| Frontend integración HTTP | PASS: frontend → backend health 200, Auth sin token 401, identity sin Auth0 503 |
| Playwright con BFF simulado | PASS: 10 aprobadas, 1 omitida. Se cubrieron catálogo, registro visual, administración, usuarios, dilemas, errores y accesibilidad; no es prueba de Auth0 ni persistencia real |
| Playwright Privacy persistente | OMITIDA: requiere un backend/base con fixture y aviso `0-lab` vigente; el integrado conserva `0-lab` histórico y no se sembró ni alteró la base integrada |
| Auth0 real y alta de la identidad pendiente | NO EJECUTADA en esta comprobación; necesita la sesión del usuario |

La primera ejecución de Playwright extendida tuvo dos fallos porque las pruebas de administración usaban por defecto `127.0.0.1:3000` en vez del puerto aislado `3210`. Se corrigieron los fallbacks en `LawWare-frontend/tests/e2e/admin-workspace.spec.ts` y `users-dilemmas.spec.ts`; la repetición sin override pasó 10 pruebas y omitió solo Privacy. También se simplificó el estado de alta pausada: explica que falta aprobar el aviso y enlaza el acceso para cuentas existentes, sin llamar sintéticos a los datos en esa pantalla. Su prueba unitaria valida el enlace. Next.js también añadió entradas temporales a `tsconfig.json`; el archivo estaba limpio antes y se restauró tras confirmar que solo eran rutas generadas. Los avisos `NO_COLOR`/`FORCE_COLOR` y de `scroll-behavior` no detuvieron pruebas.

Para diagnosticar el registro pendiente sin filtrar mensajes/valores de PostgreSQL, el middleware de Backend ahora registra únicamente SQLSTATE de errores internos con formato válido; la respuesta pública sigue siendo `INTERNAL_ERROR` con request ID. `tests/unit/error-handler.test.ts` comprueba que el detalle no aparece ni en logs ni en HTTP. Typecheck, lint, build y pruebas Backend se repitieron tras este cambio: 41 aprobadas y 20 omitidas.

## Estado Git inspeccionado

Sin cambios de staging realizados. La salida local mostró:

| Repositorio | Rama | Estado observado |
|---|---|---|
| Backend | `feat/backend-foundation-auth` | Modificaciones locales; propuesta/rollback de registro abierto y logger SQLSTATE de bajo detalle con prueba unitaria |
| Frontend | `feat/frontend-foundation-onboarding` | Modificaciones locales, archivos nuevos de Privacy/registro, dos fallbacks E2E corregidos y mensaje/enlace del alta pausada simplificado |
| Database | `main` | Limpio |
| Context | `main` | README modificado y reportes locales sin seguimiento |

El informe es nuevo y no tiene commit. Las correcciones de esta continuación son los dos fallbacks de origen E2E, el mensaje de registro pausado y el registro sanitizado de SQLSTATE con su prueba. No se modificó SQL, no se creó staging y no se hizo ningún cambio remoto.

## Desacoples y riesgos de integración

1. **Selector multi-laboratorio:** permite `academico`, `registro`, `administracion`, `usuarios-dilemas` e `integrado`. Es útil históricamente, pero facilita iniciar frontend y backend con modos diferentes. El modo integrado debe ser la opción habitual única.
2. **Estado documental variable en el tiempo:** los informes contienen resultados acumulados y algunos no reflejan el último intento de registro. Se necesita un registro central con fecha, entorno, cuenta sintética anonimizada, comando, resultado y evidencia enlazada; un resultado manual previo no prueba el estado actual.
3. **Registro/aviso:** `0-lab` quedó histórico y las versiones 1.1 están en borrador; falta aviso legal aprobado. El registro nuevo está pausado si no hay aviso vigente. No reactivar ni inventar finalidades para completar el flujo.
4. **Vinculación/activación:** la última identidad Auth0 queda `PENDIENTE_REGISTRO`, por eso el guard de cuenta responde 403. Debe capturarse el código HTTP y `error` del POST de vinculación y corregirse la transacción. No cambiar manualmente estado o rol para esconder el problema.
5. **Propuestas SQL:** varias candidatas aportan operaciones necesarias para la aplicación, pero no existe aún una decisión de cuáles pasan a migraciones canónicas, con revisión, pruebas y secuencia versionada.
6. **Riesgos técnicos conocidos:** limitación de `app.user_id`, garantías de RLS ante reutilización del pool, auditoría externa, permisos/grants y cobertura pendiente. No declarar esos controles aprobados sin pruebas suficientes.
7. **Producción:** no se han aprobado los textos legales ni la política institucional de alta/activación. Los valores de despliegue y proveedores Auth0/Render/Vercel/PostgreSQL deben verificarse por separado antes de cualquier publicación o despliegue.

## Plan único para avanzar hacia la aplicación terminada

### Fase 1 — Reanudar y establecer una fuente de verdad local

1. Comprobar el estado del clúster y su directorio con `pg_ctl status`, luego iniciar **el clúster existente** únicamente cuando se vaya a trabajar en él; no crear otra instancia/base.
2. Leer `SHOW server_version`, `SHOW data_directory` y `pg_database` con conexión local de solo lectura. Confirmar que el destino integrado es el esperado y listar las bases conservadas. No mostrar variables de conexión.
3. Inspeccionar conteos y huellas de catálogo, cuentas, progreso, publicaciones, privacidad y evidencias por consultas agregadas. Comparar con los informes de transferencia y preservar respaldos.
4. Arrancar Backend y Frontend ambos en modo `integrado`; comprobar en `/health` y readiness que reporten el mismo entorno y que cada pool use la base esperada con login distinto.
5. Incorporar a este registro central un snapshot fechado del estado observado; declarar cualquier discrepancia con informes históricos.

### Fase 2 — Cerrar el camino crítico de usuario

1. Capturar el error sanitizado del POST de vinculación de la cuenta que sigue pendiente.
2. Corregir la causa en código/propuesta aislada, preservando Auth0 verificado, sesión de prerregistro, idempotencia, transacción y rol mínimo. Sin activación o asignación manual fuera de operación autorizada.
3. Validar con una identidad sintética: alta, aviso vigente aprobado, Auth0, vínculo por `sub`, estado interno, permisos académicos mínimos, dashboard, lección, avance tras recarga y logout.
4. Verificar que privacidad y dilemas no rompan el recorrido académico, y que las cuentas administrativas requieran vía controlada.

### Fase 3 — Consolidar producto y cerrar MVP

1. Decidir y aprobar las candidatas SQL de una en una; mover solo las aprobadas a migraciones versionadas y ejecutarlas en un clon desechable antes de la base integrada.
2. Resolver textos legales y política de activación/permisos. Mantener registro público pausado hasta entonces.
3. Completar pruebas automatizadas de API, PostgreSQL/RLS, integración y E2E, marcando cada caso como `PASS`, `FAIL`, `BLOCKED` o `NOT RUN` y asociando evidencia reproducible.
4. Corregir documentación y contratos; eliminar fixtures demo solo de vistas cubiertas por integración real.
5. Revisar seguridad de producción, secretos/rotación, Auth0, infraestructura PostgreSQL, respaldos/recuperación, observabilidad/auditoría y decisiones de Render/Vercel. La validación local no sustituye esta fase.

## Comprobaciones no destructivas para la próxima sesión

Desde `C:\Users\moren\Documents\LawWare`:

```powershell
& 'C:\Program Files\PostgreSQL\17\bin\pg_ctl.exe' status -D '.\_local\temporary\pg-local'
Test-NetConnection 127.0.0.1 -Port 55439 | Select-Object ComputerName,RemotePort,TcpTestSucceeded
Get-NetTCPConnection -State Listen -ErrorAction SilentlyContinue |
  Where-Object { $_.LocalPort -in 3000,3001,55439 } |
  Select-Object LocalAddress,LocalPort,OwningProcess
```

Si se autoriza iniciar los servicios locales ya previstos, usar el selector existente y el modo integrado:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\LawWare-backend\scripts\start-local-lab.ps1
```

Este comando puede iniciar PostgreSQL y los servidores de desarrollo; **no crea ni elimina bases** según su implementación actual. Antes de usarlo, confirmar que no haya otro proceso ocupando los puertos. Para recuperar el error 403, consultar `/api/lab-registration/account`; para diagnosticar el vínculo, registrar solo estado HTTP y código `error` de la respuesta, nunca cookie, `sub`, token, correo ni URL de conexión.

## Recomendación

**No crear más bases ni reconstruir repositorios.** La configuración ya contiene un destino integrado y un iniciador unificado; el siguiente avance debe ser verificar que el clúster conservado inicia y que el estado agregado de `lawware_admin_lab_b1069194a4ee` coincide con la evidencia, y luego corregir el registro pendiente. Mantener los otros laboratorios intactos como historial hasta completar cotejo/respaldos. La aplicación podrá considerarse MVP local cuando la prueba integrada sea reproducible con una sola configuración y sin excepciones manuales; no estará lista para producción hasta resolver revisión legal, autorización institucional y riesgos de seguridad pendientes.
