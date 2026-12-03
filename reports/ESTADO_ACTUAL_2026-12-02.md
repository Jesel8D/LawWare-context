# Estado técnico actual de LawWare — 2 de diciembre de 2026

## Alcance

Revisión de las ramas de trabajo de frontend, backend, database y context. Distingue código presente, pruebas ejecutadas y requisitos institucionales/de operación. Ninguna comprobación local constituye autorización legal ni aprobación de producción.

## Funciones disponibles en laboratorio

- **Registro e inicio de sesión:** Better Auth con correo y contraseña, prerregistro ligado a presentación y decisiones del aviso, aceptación firmada de aviso/términos, cookies de sesión HTTP-only y cuenta pendiente de activación. El registro abierto se limita a desarrollo local con las banderas de Privacy habilitadas. Se probó un alta sintética extremo a extremo contra Next.js, Express y PostgreSQL local; se confirmó la cuenta, evidencia legal y sesión.
- **Aprendizaje:** catálogo de módulos y lecciones, avance propio y persistencia de estados mediante la API académica.
- **Evaluaciones:** consulta de evaluaciones publicadas, respuesta, revisión y edición previa al envío, confirmación explícita y calificación transaccional. Requiere `GRADING_DATABASE_URL` y contenido publicado.
- **Dilemas:** lista, inicio/recuperación de sesión, lectura del nodo actual y persistencia idempotente de decisiones. Administración de borradores/publicación disponible bajo capacidades de laboratorio. El editor aún acepta grafos simples y no cambia versiones publicadas.
- **Administración:** lectura y activación de cuentas elegibles, roles, módulos, lecciones y borradores de dilema mediante capacidades verificadas en backend. Sigue sujeta a configuración de pools, privilegios y política institucional.
- **Landing y demostraciones:** la landing y las rutas originales se conservan. `/demo/*` es contenido sintético y no concede sesión, roles ni persistencia.

## Verificaciones ejecutadas en esta revisión

| Área | Resultado |
|---|---|
| Frontend: TypeScript | Aprobado. |
| Frontend: ESLint | Aprobado. |
| Frontend: pruebas unitarias | 36 aprobadas. |
| Frontend: build de producción | Aprobado; genera 24 rutas. |
| Frontend: Playwright | 11 pruebas mostraron aprobación y 2 quedaron omitidas. La ejecución no entregó cierre limpio del proceso Playwright, por lo que no se marca la suite completa como aprobada. |
| Accesibilidad automatizada | axe-core pasó en siete rutas/estados (landing, acceso, registro con servicio no disponible, privacidad, términos y dos vistas demo) con reglas WCAG 2.0/2.1/2.2 A/AA seleccionadas. |
| Teclado y reflujo | Pasó navegación inicial por teclado y vista móvil en tres rutas; reflujo sin desplazamiento horizontal al 200 % en siete rutas. |
| Backend: TypeScript, ESLint y compilación | Aprobados. |
| Backend: prueba de humo | Aprobada: `/health` devuelve 200 y autenticación no configurada permanece cerrada con `503 AUTH_NOT_CONFIGURED`. |
| Backend: pruebas unitarias | 41 aprobadas; 23 omitidas por dependencias de integración, PostgreSQL o configuración adicional. |
| Registro e inicio locales | Alta sintética y aceptación legal persistidas; cierre e inicio de sesión repetido correctos. Un alta directa sin aceptación recibe HTTP 403. No se usaron datos personales. La cuenta de prueba queda pendiente de activación académica. |

Las comprobaciones automáticas de accesibilidad no sustituyen revisión manual con lectores de pantalla, contraste en todos los estados y componentes, ni validación con estudiantes. El sitio no contiene actualmente audio ni video educativo; por ello no hay recursos multimedia a los que aplicar subtítulos/transcripciones.

## Bloqueos antes de incorporar personas

1. Sustituir el aviso `0-lab` y los términos de ejemplo por textos aprobados por las áreas institucionales responsables. No se debe inventar contenido legal ni activar recolección con el texto sintético.
2. Definir el proveedor y configurar envío de correo para verificación de dirección y recuperación de contraseña. Hoy el email no se verifica y no existe recuperación.
3. Aprobar la política de activación, roles iniciales, suspensión y soporte. El mecanismo técnico de activación no decide por sí mismo a quién otorgar permisos.
4. Revisar y aprobar la migración candidata v2.2, pools técnicos y privilegios. No está integrada en el esquema canónico ni desplegada en una base persistente autorizada; las bases existentes requieren evaluación/migración separada.
5. Preparar entorno persistente con TLS, secretos gestionados, backups y una restauración comprobada, monitoreo y respuesta a incidentes.
6. Completar pruebas de integración en un staging autorizado: rechazo sin consentimiento, reintentos, correo verificado, recuperación, activación, roles, aislamiento, privacidad y acceso académico.
7. Revisar manualmente accesibilidad WCAG en las pantallas reales con datos/contenidos aprobados y cerrar los casos E2E omitidos y el apagado limpio de Playwright.
8. Obtener revisión legal y de seguridad independiente y desplegar frontend/backend solo después de las aprobaciones y configuración anteriores. Render/Vercel no están configurados en esta revisión.

## No se debe interpretar como terminado

La cuenta de prueba existe solo en el laboratorio local y el aviso es sintético. La autenticación, las verticales y los permisos están implementados como integración candidata de desarrollo; el proyecto aún no está listo para servicio público o personas reales. Las políticas de retención, revocación, auditoría externa, exposición/aislamiento de `app.user_id`, restore y compatibilidad del proveedor de producción siguen abiertas.
