# Cierre de registro y privacidad — estado local

Fecha: 2026-11-30  
Alcance: integración local existente de LawWare v2.1. Sin commits, push, merge, despliegue ni cambios al SQL canónico. En PostgreSQL local solo se cambiaron los estados de las versiones `0-lab` y se añadieron las versiones 1.1 como borrador; no se borraron cuentas, datos, avances ni evidencias.

## Diagnóstico del 403

La ruta `GET /api/vertical/bootstrap` solicita primero `GET /api/v1/auth/me`. Express valida el access token y obtiene el `sub` verificado; después busca una fila exacta de `lawware.usuario.auth0_id` y aplica `requireActiveUser`. La guarda devuelve 403 si no hay fila vinculada o si el estado interno no es `ACTIVO`. El bootstrap se detiene ahí, antes de consultar capacidades o módulos. El endpoint autenticado `GET /api/lab-registration/account` confirmó `NO_VINCULADA` para la sesión reportada, así que el problema concreto es la falta de fila interna, no un permiso académico insuficiente.

El flujo anterior de `/registro` devolvía desde Auth0 a `/registro` pero dejaba `POST /api/v1/privacy/lab/link` detrás de un segundo botón manual. Si se navegaba al dashboard sin ese paso, el `sub` válido de Auth0 aún no resolvía una cuenta interna activa. La integración no vincula por correo. No se registra aquí ningún dato de identidad.

## Cambios del cierre

- El retorno de Auth0 usa `screen_hint=signup` y `/registro?auth0_callback=1`. La página reanuda el prerregistro, solicita la vinculación verificada y comprueba `/api/identity`, `ACTIVO` y `ACADEMIC_READ` + `ACADEMIC_PROGRESS` antes de redirigir al dashboard.
- El flujo mantiene una acción explícita de reintento; los fallos de sesión, caducidad, conflicto y falta de permisos tienen mensajes separados. No se concede un rol desde el cliente.
- La pantalla de registro distingue contenido sintético local de finalidades legales, no preselecciona opciones, oculta controles si no hay finalidades consentibles y muestra confirmación solo después de una respuesta persistida. Quitó el texto técnico «Decisiones guardadas por el backend».
- Se añadió una prueba que confirma que el payload público rechaza `role: ADMIN` antes de invocar servicios.
- E2E y compilaciones usan directorios `.next-*` aislados para no detener la instancia local en el puerto 3000. Git y ESLint excluyen esos artefactos.

## Estado del aviso

Las rutas locales devolvieron HTTP 200 para `INTEGRAL` y `SIMPLIFICADO` antes del cierre del versionado, ambas con versión `0-lab`, entorno `LABORATORIO` y una finalidad asociada. Después se marcaron ambas versiones `HISTORICO` en la base integrada local, conforme a la instrucción. La actualización estuvo dentro de una transacción, afectó exactamente dos filas y conservó contenido, relaciones y evidencias. El respaldo previo se comprobó con SHA-256 `CC129A115C0F0762286DB856A7F2B94A3E3D74FBCC6302ADE2D5B125349273DA`.

El texto de trabajo 1.1 proporcionado se guardó en la misma base como dos versiones `BORRADOR`, sin publicarlas ni habilitar presentaciones. Sus hashes SHA-256 son `37e9ee40179da0af981e9d3967852c9ec619e3ea8016880072da2c00ebb82112` (integral) y `121f99f75d30295156e70b52af925fe17c5681d577753676d85ad5df97b4c031` (simplificado). Se asociaron 10 finalidades basadas en el texto: 9 primarias necesarias sin decisión y 1 opcional con consentimiento separado; los 10 registros de catálogo quedaron inactivos hasta revisión. Las rutas de aviso vigente responden 404 y el inicio de registros nuevos queda pausado. Los prerregistros existentes siguen consultables por cookie, para reanudar una presentación histórica. La identidad de responsables, domicilio, contacto, proveedores, transferencias, conservación y finalidades siguen pendientes de revisión jurídica y operativa. El registro público no está listo para producción.

La verificación posterior encontró 3 presentaciones y 3 eventos de consentimiento asociados al aviso integral histórico, y 1 presentación y 1 evento asociados al simplificado histórico. No se borraron ni reescribieron esas evidencias.

## Validaciones ejecutadas

| Comprobación | Resultado |
|---|---|
| Backend typecheck, lint, unitarias | PASS; 8 archivos, 40 pruebas; 2 archivos y 20 pruebas omitidos por requerir URLs técnicas de bases `lawware_backend_test_*` desechables. No se creó otra base. |
| Backend build y smoke HTTP | PASS; build TypeScript y `/health` 200; endpoint protegido sin token 401. |
| SQL de autorregistro, ejecutado en transacción | PASS; validó rechazo de finalidad opcional, rol académico mínimo, repetición idempotente y ausencia de consentimiento vacío; terminó en `ROLLBACK`. |
| Frontend typecheck, lint, build | PASS. El build aislado compiló y generó páginas. |
| Frontend unitarias | PASS; 14 archivos, 34 pruebas. Incluye rechazo de `role: ADMIN`, reanudación de presentación histórica y pausa sin aviso vigente. |
| Integración HTTP frontend–backend | PASS; `/health` 200, `/auth/me` sin token 401, frontend sin Auth0 503. |
| Playwright | PASS; 10 pruebas con BFF simulado. Una prueba de Privacy persistente quedó omitida para no insertar presentaciones/evidencias nuevas en la base integrada. |
| Versionado del aviso | PASS; `0-lab` quedó `HISTORICO`; 1.1 integral y simplificado están en `BORRADOR`; no hay aviso vigente hasta completar revisión y aprobación. |
| Sesión Auth0 nueva y recorrido académico real | PENDIENTE; requiere terminar el recorrido manual y comprobar estado, permisos, módulo, lección, progreso y logout en el navegador. |

La prueba Playwright de administración/usuarios/dilemas usa un BFF simulado: no cuenta como prueba real de PostgreSQL. Las pruebas PostgreSQL generales requieren una base de pruebas desechable y quedaron omitidas conforme a la restricción de no crear otra base.

## Pendientes de aceptación

1. En la sesión Auth0 de prueba, `GET /api/lab-registration/account` devolvió `NO_VINCULADA`; no hay cuenta interna ni rol para esa identidad.
2. Abrir `/registro` en la misma sesión de incógnito y comprobar si conserva un prerregistro anterior a la desactivación de `0-lab`. Si existe, la página puede reanudar la versión histórica ya presentada y el callback corregido debe vincularla y validar `ACTIVO` más los dos permisos mínimos.
3. Si no existe una presentación anterior, el alta no podrá iniciarse hasta que la versión 1.1 reciba revisión jurídica y aprobación operativa explícita; no se debe activar ni presentar el borrador.
4. Confirmar apertura de módulo/lección, persistencia del avance tras recarga y logout/reingreso.
5. Revisar que una identidad no verificada reciba 401 y que una cuenta bloqueada o pendiente reciba 403. Los guards se mantienen activos.
6. Obtener revisión jurídica y autorización operativa antes de activar cualquiera de las versiones 1.1 y sus finalidades.

No se afirma aprobación legal, institucional ni de producción.
