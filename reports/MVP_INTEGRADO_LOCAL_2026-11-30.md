# Auditoría de cierre del MVP integrado local — 30 de noviembre de 2026

## Alcance y resultado

Verificación local de `LawWare-backend` (`feat/backend-foundation-auth`), `LawWare-frontend` (`feat/frontend-foundation-onboarding`), `LawWare-database` (`main`) y `LawWare-context` (`main`). No se creó ni eliminó una base de datos. No se modificó el SQL canónico, no se otorgaron permisos, y no se ejecutaron commits, push, merges ni despliegues. El estado de producto sigue siendo **LawWare v2.1 — validado en desarrollo local, con observaciones**.

Al inicio de esta revisión los cuatro repositorios estaban limpios. Los cambios documentales de esta revisión dejan backend, frontend y context con cambios locales sin stage; database permanece limpio. No se creó ningún commit.

## Integridad de la consolidación académica

En PostgreSQL local 17.11 se compararon de solo lectura los registros de origen con sus IDs determinísticos mapeados en la base integrada. Resultado: los **8 módulos, 29 lecciones y 29 versiones** coinciden en campos y contenido. La base integrada contiene además el módulo/versión académicos sintéticos preexistentes, por eso sus totales actuales son 9 módulos, 30 lecciones y 30 versiones. No se copiaron cuentas, identidades Auth0, evidencias, decisiones ni avances del origen. El script de transferencia mantiene el origen de solo lectura, incorpora contenido en transacción y verifica antes/después que las tablas protegidas del destino no cambien.

Conteos agregados observados durante esta revisión: origen 2 usuarios y 2 avances; destino 27 usuarios, 1 avance y 2 decisiones de dilema. Estos conteos no revelan ni identifican a las personas sintéticas. No se imprimieron identificadores personales.

## Privacy y Administración simultáneos

- `GET /health`: HTTP 200.
- `GET /api/v1/privacy/lab/readiness`: `DISPONIBLE`.
- `GET /api/lab-registration`: `PREPARADO`.
- `GET /registro`: HTTP 200.
- La configuración `integrado` activa en desarrollo Privacy, Administración y dilemas sobre la base local existente. Esto acredita disponibilidad de laboratorio, no autorización institucional ni producción.

## Verificaciones ejecutadas en esta revisión

| Repositorio | Comprobación | Resultado |
|---|---|---|
| Backend | `npm run typecheck` | Aprobado, exit 0 |
| Backend | `npm run lint` | Aprobado, exit 0 |
| Backend | `npm test` | 8 archivos aprobados, 2 omitidos; 39 pruebas aprobadas, 20 omitidas. Las suites PostgreSQL requieren URLs de roles hacia una base `lawware_backend_test_<id>` desechable; se mantuvieron omitidas por la instrucción de no crear otra base. La comprobación de candidata también requiere habilitación explícita. |
| Backend | `npm run build` | Aprobado, exit 0 |
| Backend | `npm run test:smoke` | Aprobado: servidor local, `/health` 200 y `/api/v1/auth/me` sin token 401 |
| Frontend | `npm run typecheck` | Aprobado, exit 0 |
| Frontend | `npm run lint` | Aprobado, exit 0 |
| Frontend | `npm test` | Aprobado: 13 archivos, 30 pruebas |
| Frontend | `next build --webpack` en copia temporal aislada | Aprobado: 19 páginas generadas; avisos del SDK Auth0 por dependencia dinámica |
| Frontend | `npm run test:integration` en copia aislada | Aprobado: frontend→backend health 200, backend sin token 401 e identidad sin Auth0 503 |
| Frontend | `npm run test:production` | Aprobado: modo demo devuelve 404 en build de producción |
| Frontend | Playwright, Chrome instalado, BFF de demostración | 10 aprobadas, 1 omitida; incluye administración y apertura/decisión/recuperación de dilemas |

La integración inicial se intentó en el árbol fuente y no pudo iniciar un segundo Next porque el servidor real ya usaba el lock `.next`. El primer build de la copia temporal falló porque Turbopack no resuelve `node_modules` a través de la junction de Windows. El primer Playwright terminó con error porque faltaba el Chromium administrado por Playwright. Un intento posterior con el servidor temporal en Turbopack produjo errores de manifiesto y se interrumpió; se repitió con Webpack. La integración y build en copia temporal y Playwright con Chrome instalado aprobaron sin detener los servidores reales. Playwright deja omitida la prueba `privacy-lab`, que exige backend/base de datos preparados; no se creó una base adicional para ejecutarla. No quedó una ejecución automática en curso.

Las advertencias observadas fueron imports dinámicos del paquete `@auth0/nextjs-auth0`, mensajes `NO_COLOR`/`FORCE_COLOR` de Node y la recomendación de Next de añadir `data-scroll-behavior="smooth"`. No causaron fallo funcional. Los artefactos de la ejecución aislada quedaron debajo de `_local/temporary/` y no forman parte de Git.

## Dilemas y Auth0 real

El caso abre mediante un enlace a `/dilemas/{id}`; la suite de navegador comprobó inicio de sesión de caso simulado, selección de alternativa, envío de decisión y recuperación de reflexión al recargar. Por separado, el usuario ya informó que con Auth0 real eligió una alternativa y recuperó su reflexión tras recargar. No se presenta la prueba Playwright como persistencia real.

El recorrido real anterior de estudiantes y editor se conserva como evidencia manual del usuario: Auth0, administración académica/dilemas, decisión de dilema y recuperación tras recargar fueron confirmados; también se observó la denegación 403 de un usuario sin permiso de progreso. Durante esta revisión, una nueva identidad de desarrollo completó el registro: PostgreSQL mostró la cuenta sintética vinculada, su evidencia sellada y, tras autorización expresa para la activación mínima, el estado `ACTIVO` con el rol `ACADEMICO_PRUEBA`, exactamente `ACADEMIC_READ` y `ACADEMIC_PROGRESS`. El usuario confirmó desde el navegador que el dashboard mostró el catálogo sin acciones administrativas, completó una lección y la vio completada tras recargar. PostgreSQL confirmó 1 avance `COMPLETADA` para la cuenta. No se consultó ni expuso el subject. El servidor no registró ni mostró tokens para esta revisión.

La activación de laboratorio sigue bajo control de un operador autorizado; asigna únicamente el rol sintético académico de prueba definido por la propuesta local 06. La identidad autenticada por Auth0 no obtiene acceso automáticamente. El usuario autorizó una activación de laboratorio y PostgreSQL confirma solo los dos permisos académicos descritos, sin permisos administrativos.

## Pendientes y límites

- Propuestas SQL 03, 06, 07 y 08 aún no aprobadas ni incorporadas al repositorio canónico.
- El aviso de privacidad es sintético y no constituye texto legal.
- La política institucional de activación y permisos iniciales sigue pendiente.
- La prueba integrada real está completa para la identidad sintética de desarrollo. Permanecen los límites y riesgos de laboratorio enumerados a continuación.
- El caso de aviso sin finalidades consentibles y la diferencia entre filtrado temporal y trigger canónico siguen pendientes de decisión.
- Persisten observaciones conocidas sobre `app.user_id`, garantías RLS bajo reutilización del pool, auditoría externa y el modelo de roles/permisos. Las pruebas actuales no bastan para declarar controles de producción aprobados.
- No hubo pruebas contra Render/Vercel, despliegues ni cambios remotos.

## Estado Git al cierre

Los cambios documentales de esta auditoría están sin stage y sin commit:

- `LawWare-backend`: README, guía del laboratorio integrado y reporte de resultados locales modificados.
- `LawWare-frontend`: README modificado.
- `LawWare-context`: README y este reporte modificados.
- `LawWare-database`: limpio, sin cambios.
